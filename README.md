# Kairos audio pitch

## Faith & Tech demo audio

**https://kairos-community.vercel.app/faith-demo-audio.html** is a separate ten-step demo player, linked from the finale room. Play the continuous 2:39.1 recording or choose AI interview, budget, NIN/face check, verification, Okefe’s donation, Abigail’s donation/fee, live updates, wallet, fee payment or donor receipt. Each section can repeat on its own using native looping. Downloads, speed, seeking, lock-screen controls and optional offline saving follow the existing rehearsal player.

The voice is extracted from the exact APWEN finale recording. Its decoded audio also matches the movie embedded in the supplied organiser-template presentation. A separate rehearsal copy receives gentle speech filtering, compression and whole-recording loudness adjustment; words, pace and timeline stay the same. The encoded full track measures -16.06 LUFS and -1.88 dBTP, with no clipping. Section levels match the continuous track. This improves the file for phone playback; the actual phone/microphone/room still needs a sound check.

Canonical files: `faith-demo-audio.html`, `faith-demo-audio-sw.js` and `faith-demo-audio/`. Offline storage is about 5.2 MB; the worker controls only this page. The original player, Ugo player and all their recordings remain unchanged. The browser funding script has changed, but no new spoken funding recording was supplied or synthesized. Builders, preservation checks and browser evidence: `../production/2026-11-27 Faith demo audio/`. Run the existing website audio sync and commit both repositories after edits.

A simple audio player with repeat enabled by default, a speed selector and a restart button. No build or installation is needed.

The player has a full-width timeline with a large drag handle, elapsed and total time, a prominent play/pause button, and 10-second back/forward buttons. On small screens the timeline has a 60px touch area and a 36px handle. Drag or tap it to move to a particular time; keyboard arrow keys also adjust playback position. The browser's native player remains available when JavaScript is disabled.

Open [index.html](index.html) in your browser and press Play. Keep `pitch.mp3` beside `index.html` when moving or downloading the player.

## Live player and website sync

The same page is also hosted at **https://kairos-community.vercel.app/audio-ptch.html** on the existing Kairos Vercel project. This repository remains the source for both copies.

After any change to `index.html` or `pitch.mp3`, run `npm run audio:sync` from the sibling `../website/` repository. This copies both files byte for byte, with checksums in `website/audio-pitch/manifest.json`. Commit the changes in both repositories and push the website to update Vercel. Local website builds also sync automatically; Vercel builds verify the committed copies. Do not edit the website's public copies separately.

## Listen while using your phone

Start playback, then switch apps or lock the screen while leaving the browser tab open. The player uses native audio and native looping, and adds play, pause and seek controls to the lock screen or media notification where supported. It also requests the playback audio-session mode when the browser provides it.

Closing the tab or quitting the browser ends playback. Background playback still depends on your phone and browser; the page cannot override operating-system restrictions or interruptions. The controls and looping have been checked in desktop Chrome, but a physical phone/locked-screen test is still needed. See the [Media Session guide](https://web.dev/articles/media-session).

## Update the voice note

1. Replace `pitch.mp3` with the latest MP3 recording, keeping the same filename.
2. Reload `index.html` in your browser.
3. Commit the updated recording in VS Code and push it to your private repository.

Git retains earlier committed recordings in the repository history. The page needs no rebuilding when the recording changes.

## Publish the repository from VS Code

1. Open the Command Palette with `Cmd+Shift+P`.
2. Run **Publish to GitHub**.
3. Use the name **kairos-audio-pitch** and choose **private**.

See the [VS Code publishing instructions](https://code.visualstudio.com/docs/sourcecontrol/repos-remotes#publish-to-github). A private repository restricts access to the stored files. Publishing the repository does not itself host a website; a hosted website's access settings are separate. See [GitHub repository visibility](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories#about-repository-visibility) and [GitHub Pages visibility](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/changing-the-visibility-of-your-github-pages-site).

## Ugo’s section rehearsal player

**https://kairos-community.vercel.app/ugo-audio.html** is the new ten-section player. Its canonical sources are `ugo-audio.html`, `ugo-audio-sw.js`, and `ugo-audio/`. The original player and MP3 are preserved.

- Play all ten sections (6:02.965), all nine spoken slide sections without the demo (2:45.226), or the demo alone (3:17.739).
- Choose any section to play it on its own. Repeat uses native audio looping: it repeats the selected section, or the entire continuous session when a full-pitch mode is selected. With repeat off, a single section stops at its end.
- Previous/next section, 10-second skips, touch/keyboard seeking, speed, restart, and current-audio download. Speed, repeat, session and position are saved in this browser; reopening restores a paused session.
- The all/without-demo modes are continuous recordings with exact sample-based chapter cues. They do not depend on background JavaScript to advance tracks. The demo is an unchanged AAC extraction from the local Faith & Tech finale movie. The nine supplied M4A voice recordings are copied byte for byte. No trimming, noise processing or pace change.
- **Save for offline** downloads about 15.3 MB into this browser. Its service worker controls only `/ugo-audio.html` and supports audio byte ranges for offline seeking. Browser storage can be cleared or evicted. Native fallback playback is available with JavaScript disabled. Opening the local HTML also plays the relative audio files offline; the browser-save button requires HTTP/HTTPS.

After edits run `npm run audio:sync` and `node scripts/sync-audio-pitch.mjs --check` in `../website/`, then commit both repositories. The website manifest verifies every page and recording during a Vercel build without needing the separate audio repo. Production builders and QA evidence: `../production/2026-11-23 Ugo audio rehearsal/`.

Desktop Chrome QA covers all tracks, actual playback, chapter boundaries, full-pitch/demo-free modes, native looping, speed/seek/reload, rapid source changes, offline reload/seek/playback and six responsive viewports. A physical Mac Safari/iPhone locked-screen listening check has not been performed.

The play/pause button swaps the actual SVG `hidden` attributes. Browser QA checks the rendered icon, as well as native audio state and the button label, through playback, pause, completion and offline use.
