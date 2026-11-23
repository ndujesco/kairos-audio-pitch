# Kairos audio player

This is the canonical source for the standalone player and the copy at
https://kairos-community.vercel.app/audio-ptch.html.

After every player or recording change, also run `npm run audio:sync` from the
sibling `../website/` repository, then verify and commit both repositories.
Do not edit the generated `website/public/audio-ptch.html` or `public/pitch.mp3`
independently. Website builds sync from this folder locally; Vercel verifies
the committed copies without needing access to this separate repository.

Keep the native audio engine, large mobile controls, offline support and
system media controls. Preserve recordings in Git before replacing them.
Do not change repository visibility. The user explicitly authorized the
21 November migration and push; do not infer permission for unrelated work.

**Ugo section player, added 23 November:** `/ugo-audio.html` is a separate player with ten sections, continuous all/without-demo audio, individual native loops and optional offline caching. Canonical files are `kairos-audio-pitch/ugo-audio.html`, `ugo-audio-sw.js` and `ugo-audio/`; include them in the existing audio sync and commit both repositories after changes. Preserve the original player/MP3. The local Faith finale movie remains unembedded/unuploaded; only its extracted audio is used in the new player.
