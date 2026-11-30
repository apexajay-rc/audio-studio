# v1.0.2 release checklist

## Open-source repository
- [x] Public GitHub repository exists: https://github.com/apexajay-rc/audio-studio
- [x] MIT licence is included at the repository root.
- [x] Privacy policy includes the project GitHub Issues support channel.
- [ ] Enable GitHub Pages from the repository's `/docs` directory.
- [ ] Confirm the hosted privacy policy URL loads without authentication.
- [ ] Create GitHub Release `v1.0.2` and attach `universal-tab-audio-studio-v1.0.2.zip`.
- [ ] Attach the source archive and Chrome Web Store package to the release, or link them clearly.
- [ ] Confirm README installation instructions point to the published release asset.
- [ ] Enable GitHub Issues and monitor bug reports and security reports.

## Manual release validation
- [ ] Toolbar click on a normal HTML audio/video tab opens Studio and captures that tab only.
- [ ] Source audio remains audible through the effects graph while capture is active.
- [ ] Reverb, echo, EQ, saturation, pan, stereo width, and speed controls are audible/behave as described.
- [ ] WebM/Opus export opens and plays in a separate media player.
- [ ] WAV export opens and plays; duration and sample rate are sensible.
- [ ] Exported audio contains the applied effects, not the dry source.
- [ ] Stop capture, close Studio, close source tab, and reload/uninstall paths clean up capture and restore supported playback speed.
- [ ] Unsupported/protected pages display an accurate error and do not claim to be recording.
- [ ] Confirm no audio or tab metadata is sent over the network (for example, inspect DevTools Network while using the extension).
- [ ] Test at least two current Chromium browsers if claiming support for both; otherwise list Chrome only.

## Chrome Web Store publication (separate from the OSS release)
- [ ] Upload the packaged extension ZIP with `manifest.json` at the ZIP root.
- [ ] Complete Store listing fields from `STORE_LISTING.md`.
- [ ] Complete Privacy practices and permission justifications accurately.
- [ ] Add the verified privacy policy URL and a working support contact.
- [ ] Review the listing against current Chrome Web Store policies.
- [ ] Submit for review. Do not claim approval or set a release date before Google approves it.

## After publication
- [ ] Link the Chrome Web Store listing from the GitHub README, if approved.
- [ ] Monitor review notices, user reports, and security issues.
- [ ] For every code update, increment the manifest version and upload a new package.
