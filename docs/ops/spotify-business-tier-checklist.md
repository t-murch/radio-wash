# Spotify Business tier checklist

What RadioWash needs to bring Spotify back on Spotify's Business tier. Written
2026-12-10, from Spotify's [December 8, 2026 update][post] and the documents
it links to. Grouped by area; within a group, order matters where noted.

**Background.** Spotify was removed in `e930d32` (2026-08-07) because
development-tier apps could serve only 5 users. The December update renames
that tier to Personal (still 5 users), renames Extended Quota to Business, and
drops Business's 250K monthly-active-user requirement: "any registered business
can now apply, subject to Know Your Business (KYB) verification." So the user
cap is no longer the blocker. The blockers now are a registered business, the
paid plan, and the work below.

**Key dates.** The new [Developer Terms][terms] and [Developer Policy][policy]
apply to existing developers from **2027-01-07**, and to new sign-ups from the
day they sign up. Spotify gives no review time.

## 1. Business and legal (do first; everything else depends on it)

- [ ] **Register a business, or confirm a sole proprietorship qualifies.**
      The [Business page][business] FAQ says Business is for "Registered
      companies or organizations with a public product." On the
      [forum thread][thread], developers have asked whether US sole
      proprietors and UK sole traders qualify, and Spotify has not answered.
      One of them says the form asks for a registration number. If RadioWash
      is not an LLC or similar today, either form one or get Spotify's answer
      in that thread before you apply.

- [ ] **Name the business in the Terms and Privacy pages.**
      `web/src/app/(legal)/terms/page.tsx` says only "RadioWash is an
      independent service." Name the company that operates RadioWash, and
      keep the name and address the same everywhere: the legal pages, Stripe,
      and the verification form.

- [ ] **Confirm the public product.** radiowash.com has been live since
      2026-08-09 (Apple Music). That should cover "a public product," but the
      Spotify feature itself is unlaunched — see open questions.

- [ ] **Owner account has Spotify Premium.** Personal-tier apps require it,
      and every app starts on Personal while its Business review runs.

## 2. Pricing (decide before building)

- [ ] **Decide whether Spotify features are free.** This is the biggest
      risk. Policy §IV allows selling access to an app that doesn't stream
      music, "provided that you are not selling access (including via means
      of a paywall) to the Spotify Platform, Spotify Content or Spotify
      Service or any feature where the Spotify Platform, Spotify Content or
      Spotify Service is a material component." Auto-Sync sits behind the $5
      Sync Plan (`SubscriptionService.EnforcePlanLimitAsync`). Our reading is
      that charging for Auto-Sync on Spotify playlists breaks this rule;
      Spotify's reviewer makes the final call. Options:
      - Make Spotify features free, and keep the Sync Plan for Apple Music only.
      - Earn from Spotify users with ads or sponsorships, which §IV allows
        for apps that don't stream music.
      - Ask in the [forum thread][thread] before you apply.

## 3. Spotify developer app

- [ ] **Find the old app in the [Developer Dashboard][dashboard] and check
      its tier.** It should now show as Personal ("Apps previously in
      Development Mode are now in the Personal Tier"). Spotify says "Your
      client ID stays the same when you move to Business," so reuse it rather
      than creating a new app.

- [ ] **Keep the App Service's `Spotify__ClientId` / `Spotify__ClientSecret`
      settings.** The [launch checklist](./launch-checklist.md) lists them as
      optional dead-settings cleanup. Don't delete them if this plan goes
      ahead, or rotate the secret in the dashboard and set it again.

- [ ] **Register the production redirect URI(s)** for the connect flow.

## 4. Rebuild the integration

- [ ] **Restore the Spotify code from `e930d32^`.** It deleted
      `SpotifyService`, `SpotifyMusicService`, `SpotifyTokenRefresher`,
      `ISpotifyService`, `Config/SpotifyAuthConfig.cs`, `Models/Spotify/*`,
      the `SpotifyAPI.Web` package, the Spotify appsettings sections, and
      their tests. Register `SpotifyMusicService` under its key in
      `IMusicServiceFactory`. Don't bring back the unkeyed `IMusicService`
      registration: it silently defaulted to Spotify.

- [ ] **Request only the scopes the app needs.** The old
      `AuthController.ScopesForProvider` asked for `user-read-private` and
      `user-read-email`. The policy says "Only request and process the data
      that is needed," and email now comes from RadioWash's own sign-in.
      Request `playlist-read-private`, `playlist-read-collaborative`,
      `playlist-modify-public`, and `playlist-modify-private`.

- [ ] **Handle refresh-token expiry.** Since 2026-07-20 (existing apps),
      Spotify refresh tokens expire 6 months after the user signs in, and
      refreshing does not extend that ([post][refresh]). An expired token
      returns `400 invalid_grant`. Don't retry it: discard the token and mark
      the connection as needing reconnect. Store the sign-in time so the UI
      can warn ahead of expiry. The Apple reconnect prompt in
      `ProviderConnectionStatus.tsx` is the same pattern; reuse it.

- [ ] **Handle 429s by pausing the queue.** Business has no usage cap, only
      rate limits, and Spotify doesn't publish the numbers ([docs][rates]).
      On a 429, wait the seconds in `Retry-After` and retry at most 3–5
      times. Pause the other queued Hangfire sync jobs too, not just the one
      request. `AppleMusicService` already caps and honours `Retry-After`;
      mirror it. Use batch endpoints and large page sizes.

- [ ] **Check ISRC matching.** A [forum user][thread] reports that Spotify's
      docs now mark `external_ids` (which carries the ISRC) as deprecated;
      Spotify hasn't confirmed it. The clean-version search
      (`FindCleanVersionAsync`) doesn't need it, but the dormant copy feature
      matches on ISRC first (`isrc`, `isrc-clean`). Make sure it falls back
      to search when the ISRC is missing.

- [ ] **Keep the `"RadioWash.Spotify.v1"` purpose string** in
      `EncryptionService`. It's a key-derivation input; changing it makes
      every stored token unreadable.

- [ ] **Bring Spotify back into the UI.** The redesign removed it as a
      provider (`docs/design/brief.md` §2). Design the second provider before
      exposing it.

## 5. Policy compliance (what the review checks)

- [ ] **Disconnecting deletes the user's Spotify data within 5 days.**
      Policy §I: "when a user disconnects their Spotify account … you agree
      to delete and no longer request or process any of that user's personal
      data within five (5) days of disconnection." Today
      `DELETE /api/auth/tokens/{provider}` (`AuthController.DisconnectProvider`)
      deletes only the tokens. For Spotify it must also delete or schedule
      deletion of that user's Spotify jobs, `TrackMapping` rows, sync configs,
      and sync history. Add clear disconnect instructions to the privacy page.

- [ ] **Stop keeping Spotify data forever.** Terms: "You may not store
      Spotify Content indefinitely," and you must "promptly delete such
      Spotify Content once those specific needs are met." `TrackMapping`
      keeps track names, artist names, and ISRCs with no expiry. Set a
      retention period for Spotify-sourced rows (for example, delete or strip
      them N days after a job finishes, unless a sync config still needs
      them), and say so in the privacy policy.

- [ ] **Credit Spotify and link back to it.** Policy §II: anything shown
      from Spotify must be credited to Spotify using the Spotify Marks, and
      "Metadata, cover art and Audio Preview Clips must be accompanied by a
      link back to the applicable album, content or playlist on the Spotify
      Service." The Apple redesign dropped link slots on purpose (Apple
      library items have no public URL); Spotify playlist and track rows need
      them back. Follow the branding guidelines for the logo.

- [ ] **Show Spotify's explicit marker; never alter it.** Policy §II says apps
      "must not block, overlay or edit any such classifications." RadioWash
      doesn't edit them: it builds a new playlist from Spotify's own clean
      versions. Show the explicit marker on source tracks.

- [ ] **Don't market Spotify features at children.** Policy §III: "Do not
      build products and services which are targeted to children." The SEO
      keywords include "family-friendly Apple Music" (`web/src/app/page.tsx`,
      `web/src/app/layout.tsx`). That's fine for Apple, but don't add kid-
      or school-focused Spotify copy. Describe the use case as a listener
      choosing clean versions.

- [ ] **Avoid the word "analyze."** Policy §III bans analyzing "the Spotify
      Content or the Spotify Service for any purpose." The README says
      "Analyze playlists for explicit content." In the application and
      product copy, say RadioWash reads Spotify's explicit flag and uses
      Spotify's own clean versions. Don't show derived stats such as
      "% explicit" for Spotify playlists.

- [ ] **Copy feature: the user's own playlists only.** Policy §III allows
      transferring data to another service only for "the metadata of the
      user's own playlists." If the dormant copy feature is revived, block
      followed or collaborative playlists the user doesn't own.

- [x] **Look different from Spotify** — done in the 2026-08 redesign. Policy
      §VI bans an "overall look-and-feel, color scheme … that would cause a
      reasonable user to believe the SDA is a Spotify product." The old theme
      used Spotify's `#1db954` and `#121212`; the warm editorial theme
      replaced them. Don't bring back the old theme with the provider.

- [ ] **Don't email users from Spotify data.** Policy §I. Email comes from
      Supabase sign-in, so this holds as long as Spotify's email scope stays
      off.

## 6. Apply

Order matters.

- [ ] **Test the full flow on the Personal tier** with up to 5 users: connect,
      clean, Auto-Sync, token expiry, 429 handling, disconnect and deletion.

- [ ] **Record a short screen capture** of connect → clean → result, showing
      the Spotify attribution and link-backs.

- [ ] **Apply from the [Business page][business].** Three steps: check the
      Terms and Policy, verify the business, then describe the app, how
      people use it, and "which permissions it needs." Use the wording from
      §5 ("reads Spotify's explicit flag", "the user's own playlists").

- [ ] **Watch "Web API tier" on the app's overview** in the dashboard. The
      app stays on Personal during review. If rejected, Spotify gives the
      reason, and you can reapply once it's fixed.

## Open questions

- **Can a sole proprietor apply?** Asked on the [thread][thread] (US and UK);
  unanswered as of 2026-12-10.
- **Must the Spotify feature be live before applying?** Asked on the
  [thread][thread]; unanswered. Testing on Personal first is the safer bet.
- **Is a paid Auto-Sync for Spotify allowed?** Our reading of §IV says no.
  Not asked yet.
- **Is `external_ids` really deprecated?** Reported by a forum user, not
  confirmed by Spotify.

## Sources

- [Updates to Spotify for Developers][post] (2026-12-08)
- [Business page][business] and [Access tiers][tiers]
- [Developer Terms][terms] and [Developer Policy][policy] (effective 2027-01-07)
- [Business rate limits][rates]
- [Refresh token expiration][refresh] (2026-06-18)
- [Forum thread on the update][thread]

[post]: https://developer.spotify.com/blog/2026-12-08-updates-to-spotify-for-developers
[business]: https://developer.spotify.com/business
[tiers]: https://developer.spotify.com/documentation/web-api/concepts/access-tiers
[terms]: https://developer.spotify.com/terms
[policy]: https://developer.spotify.com/policy
[rates]: https://developer.spotify.com/business/documentation/web-api/concepts/rate-limits-business
[refresh]: https://developer.spotify.com/blog/2026-06-18-refresh-token-expiration
[thread]: https://community.spotify.com/forum/en/discussion/7564912/changes-to-spotify-for-developers-new-tiers-and-updated-terms
[dashboard]: https://developer.spotify.com/dashboard
