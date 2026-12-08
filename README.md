# Crib Counter: store build guide

This is a three-player cribbage score counter, packaged with Capacitor for the
Apple App Store and Google Play. It works fully offline, has no ads and collects no data.

```
www/          the app itself (index.html + bundled fonts)
android/      Android Studio project
ios/          Xcode project
assets/       source icon and splash (1024 px icon, 2732 px splash)
capacitor.config.json
```

## 1. Building the Android app (automatic, on GitHub)

Every push to `main` builds the app on GitHub. Go to the **Actions** tab, open the
latest "Build Android app" run, and download **crib-counter-android** at the bottom.
Inside you'll find:

- `app-release.aab`, the file you upload to Google Play
- `app-release.apk`, which you can install straight onto an Android phone to try it

Builds are signed only when the repository secrets `KEYSTOREBASE64` and
`KEYSTOREPASSWORD` are set (Settings → Secrets and variables → Actions).
Without them, the build is unsigned and Google Play will reject it.

App ID: `io.github.lucasmiller809rgb.cribcounter`. Never change it after
the first upload.

If you edit `www/index.html`, run `npx cap sync` and push.

## 2. Google Play ($25 one-time)

1. In the Google Play Console (play.google.com/console), create the app, upload
   the `.aab` and fill in the store listing (see section 4). Then complete the
   content rating and Data safety forms. For Data safety, choose "No data collected".
2. New personal developer accounts must run a closed test with at least 12 testers
   for 14 days before they can publish to production.

## 3. Apple App Store ($99/year, needs a Mac)

1. Install Xcode, then run `npx cap open ios`.
2. Select the **App** target. Under **Signing & Capabilities**, pick your team.
   The bundle identifier should match your `appId`.
3. Test it on a simulator or your iPhone.
4. Choose **Product → Archive**, then **Distribute App → App Store Connect**.
5. In App Store Connect, create the app, add screenshots and the listing, and
   set App Privacy to "Data Not Collected". Then submit it for review.

Heads-up: Apple sometimes rejects simple apps under guideline 4.2 (minimum
functionality). If that happens, adding app-like features usually gets it through,
such as haptics on peg moves, game history or a hand-score calculator.

## 4. Store listing text (ready to paste)

**Name:** Crib Counter
**Subtitle / short description:** Three-player cribbage scoreboard
**Description:**
Keep score for three-player cribbage without a board. Each player gets their own
lane on a wooden-style board, with front and back pegs that leapfrog just like
the real thing.

- Quick buttons for common scores, plus custom entry
- Undo any score
- Dealer and crib tracking with counting order
- Skunk and double-skunk detection at 121
- Running tally of games won
- Works offline, no ads, no accounts

**Category:** Games → Card (Google) / Games → Card (Apple)

## 5. Privacy policy

The policy text is in `PRIVACY.md`. Store images (icon, feature graphic,
screenshots) are in `store/`.


Both stores ask for a privacy policy URL. Host this text anywhere public, such as
a GitHub gist or Google Sites:

> Crib Counter does not collect, store or share any personal information.
> Player names and scores are saved only on your device and never leave it.
> The app uses no analytics, advertising or network services.

## Screenshots

You'll need screenshots for both stores. Take them from the simulator or emulator
in the middle of a game. Apple requires 6.9" iPhone shots; Google needs at least 2 phone shots.
