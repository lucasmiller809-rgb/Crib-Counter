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

## 1. Before anything else

1. Install Node.js 20 or newer, then run `npm install` in this folder.
2. Open `capacitor.config.json` and change `appId` from `com.example.cribcounter`
   to an ID you own, such as `com.yourname.cribcounter`. **Both stores lock this ID
   forever after your first upload.** After you change it, run:
   ```
   npx cap sync
   ```
   On Android, also update `applicationId` and `namespace` in
   `android/app/build.gradle` to the same value.
3. If you'd like another name, change `appName` too.

If you edit `www/index.html` later, run `npx cap sync` again to copy it into both projects.

## 2. Google Play ($25 one-time)

1. Install Android Studio, then run `npx cap open android`.
2. Try it on an emulator or a phone with **Run ▶**.
3. **Build → Generate Signed App Bundle → Android App Bundle**. Create a new
   keystore and back it up. Losing it means you can't ship updates.
4. In the Google Play Console (play.google.com/console), create the app, upload
   the `.aab` and fill in the store listing (see section 4). Then complete the
   content rating and Data safety forms. For Data safety, choose "No data collected".
5. New personal developer accounts must run a closed test with at least 12 testers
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

Both stores ask for a privacy policy URL. Host this text anywhere public, such as
a GitHub gist or Google Sites:

> Crib Counter does not collect, store or share any personal information.
> Player names and scores are saved only on your device and never leave it.
> The app uses no analytics, advertising or network services.

## Screenshots

You'll need screenshots for both stores. Take them from the simulator or emulator
in the middle of a game. Apple requires 6.9" iPhone shots; Google needs at least 2 phone shots.
