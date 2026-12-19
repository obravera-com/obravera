# What's new in ObraVera

Every version, newest first. Each version's full release notes, and its
downloads, are on the
[Releases page](https://github.com/obravera-com/obravera/releases).

---

## 0.10.0 (December 2026)

**No watermark over someone else's work.** Before every embed, the app now
checks the file for a watermark that's already there. It also brings C2PA
checking up to date, makes Compile sign the way Embed does, and fixes
mouse-wheel scrolling on the Mac. Nothing to do after upgrading.

**New**
- **The check for an existing watermark** runs everywhere you embed: the Embed
  tab, batches, watched folders, Quick Apply and the command line. One of your
  own works: the app warns you first. Another creator's work, or a watermark
  the registry doesn't know: the app refuses and changes nothing, and offers
  **Report a mistake**. A clean file needs no connection for this check.
- **Up-to-date C2PA checking**, with the current official trust lists and a
  **Refresh Trust List** button on the Verify tab. Fixes a false error on some
  M4A and MP4 files.

**Changed**
- **Compile signs the way Embed does**, with your own key and your account's
  name, so compiled files can be registered too.
- **A warning if this computer's key belongs to another account**, instead of
  every registration being refused without explanation.
- **Your licence acceptance is recorded on your account.**
- **The AudioSeal-only warning says what you lose**, and "Update earlier works"
  says that subfolders are checked too.

**Fixed**
- **Mac: one click of a mouse wheel scrolls one step**, not a whole tab, and
  on macOS 12 and earlier the wheel scrolls the same way as in other apps.
- **Folder watching no longer re-embeds files that are already watermarked.**
- **Linking works for a pilot tester whose key changed**, and a batch's log
  prints "Done" last.

**Known limitations**
- **Windows may warn "Windows protected your PC"** for the first weeks. Under
  More info, the publisher must be Ridgway Brady.
- **Works embedded with AudioSeal alone read "recognised", not verified**, and
  some report "Verification failed" although nothing is wrong with them. Use
  Standard (audiowmark), the default.
- **Embedding takes a little longer** because of the new check, more on older
  Intel Macs and in large batches.
- Embedding accepts WAV and MP3 only. AudioSeal is still slow on older Intel
  Macs. French translations of the new messages haven't been reviewed by a
  native speaker yet.

**Open source**: each download includes `THIRD-PARTY-NOTICES.txt`; sources are
at [Third-party sources for ObraVera 0.10.0](https://github.com/obravera-com/obravera/releases/tag/third-party-sources-0.10.0).

---

## 0.9.0 (November 2026)

**"Verified" is now checked with our server.** A file reads verified only when
the server confirms that its sound is the registered work, and that it carries
the credential registered for that work, signed by that creator's key. The app
also links to your ObraVera account, and on Windows a signed installer replaces
the PowerShell kit.

**If you registered works before 0.9.0, run Update earlier works** (Account
tab) once. Until you do, those works read "recognised", not verified.

**New**
- **Verify asks the server.** You need a connection and your API key saved;
  without them the result is "cannot confirm", never a judgement against the
  file.
- **Link the app to your account** on the new **Account** tab, with a link code
  from app.obravera.com. Pilot testers keep their earlier works. Your API key
  keeps working, and we'll write to you before that changes. *(Corrected 19
  December 2026: this first said until 15 January 2027.)*
- **Windows: `ObraVera-Setup.exe`**, a code-signed installer (publisher Ridgway
  Brady). No administrator rights or PowerShell needed; your key and works are
  copied from the kit the first time it opens.
- **An end-user licence** replaces the pilot's beta-testing licence. You accept
  it once.

**Changed**
- **"Add fingerprints to earlier works" is now "Update earlier works"**, and the
  app tells you how many works need it.
- **The recommended strength is 10–20**; 15 is still the default.
- **Folder watching shows what it's doing** in an Activity box, and moves a copy
  of an already-credentialed work to `Skipped/`.
- **New credentials no longer include your email address.**
- **C2PA signing has been removed.** Files signed with it earlier still verify.

**Fixed**
- **Windows: no more black windows flashing** while you embed or verify, and
  folder watching no longer stops on file names in non-Latin scripts.
- **An embed with no connection** gives a plain message; your file is unchanged.
- **The app no longer replaces a missing signing key without asking.**

**Known limitations**
- **Windows may warn "Windows protected your PC"** for the first weeks. Under
  More info, the publisher must be Ridgway Brady.
- **Works embedded with AudioSeal alone read "recognised", not verified.** Use
  Standard (audiowmark), the default.
- **Folder watching doesn't check for an existing watermark.** Put only your own
  unwatermarked files in a watched folder.
- **On a Mac, one click of a mouse wheel can scroll a whole tab.** The trackpad
  and scroll bar work normally.
- Embedding accepts WAV and MP3 only. AudioSeal is still slow on older Intel
  Macs. French translations of the new messages haven't been reviewed by a
  native speaker yet.

**Open source**: each download includes `THIRD-PARTY-NOTICES.txt`; sources are
at [Third-party sources for ObraVera 0.9.0](https://github.com/obravera-com/obravera/releases/tag/third-party-sources-0.9.0).

---

## 0.8.2 (October 2026)

**The Intel Mac fix.** The 0.8.1 download for Intel Macs doesn't open: by
mistake it was built on an Apple Silicon Mac. 0.8.2 is a proper Intel build,
and the build now refuses to continue if it finds this mistake. On an Apple
Silicon Mac or Windows, 0.8.1 works and there's no hurry to update.

**Fixed**
- **Intel Macs: the app opens.** 0.8.1's Intel download showed a white circle
  with a line through it.
- **Works embedded while the server is unreachable are queued and sent
  later**, instead of being reported "Not registered" and forgotten.
- One problem entry in that queue no longer holds up the rest; works the server
  refuses are set aside and shown to you with its reason; nothing is lost if a
  retry is interrupted, and the window no longer freezes while the queue is
  sent.

**Unchanged**
- The audio tools are the same as 0.8.1's, so watermarks and fingerprints are
  exactly as before. Your API key, works and settings carry over.

**Known limitations**
- The Windows kit is a pilot kit (run `install.ps1`); its scripts and tools are
  code-signed.
- On Windows, small black windows still flash briefly while you embed or
  verify. Harmless; 0.8.1 said this would be fixed in the next release, but
  0.8.2 is only the Intel fix, so it's now planned for 0.9.0.
- An MP3 embedded with AudioSeal alone may not verify. Use Standard
  (audiowmark), the default.
- AudioSeal is still slow on older Intel Macs.
- French translations of the new messages haven't been reviewed by a native
  speaker yet.

**Open source**: each download includes `THIRD-PARTY-NOTICES.txt`; sources are
at [Third-party sources for ObraVera 0.8.2](https://github.com/obravera-com/obravera/releases/tag/third-party-sources-0.8.2).

---

## 0.8.1 (October 2026)

**A maintenance release.** Every audio tool ObraVera ships is now built by us
from published source, the window stays responsive while it embeds, and a few
verification results now say what actually happened.

**New**
- **Verify shows the watermark strength** the work was embedded at. Works
  embedded before 0.8.1 show "not recorded".

**Changed**
- **Embedding no longer freezes the window.** It runs in the background, and a
  second click on Embed while it's working is ignored.
- **The strength range is advice, not a rule.** 5–20 is recommended (15 is the
  default); outside it the app warns you and goes ahead.
- **Audio tools built from published source** (audiowmark, FFmpeg, fpcalc).
  Existing works keep the same fingerprints and watermarks: checked on every
  platform before release.
- A file neither the old nor the new FFmpeg can properly decode now fails with
  an error instead of being credentialed as noise.

**Fixed**
- Verify in an open window finds works the folder-watching agent has just
  credentialed, without a restart.
- An unwatermarked copy of a work is reported as "recognised, not verified",
  not as a verified, edited copy.
- Verify finds watermarks in audio that has been sped up or slowed down
  (about 0.8× to 1.25×).
- Embedding only accepts WAV and MP3, and checks before it touches the file.
- The folder-watching agent registers the AI-usage declaration you chose.
- Clearer API key messages; verification reports show file text as plain text.

**Known limitations**
- The Windows kit is a pilot kit (run `install.ps1`); its scripts and tools are
  now code-signed.
- On Windows, small black windows flash briefly while you embed or verify.
  Harmless; fixed in the next release.
- An MP3 embedded with AudioSeal alone may not verify. Use Standard
  (audiowmark), the default.
- AudioSeal is still slow on older Intel Macs.
- French translations of the new messages haven't been reviewed by a native
  speaker yet.

**Open source**: each download includes `THIRD-PARTY-NOTICES.txt`; sources are
at [Third-party sources for ObraVera 0.8.1](https://github.com/obravera-com/obravera/releases/tag/third-party-sources-0.8.1).

---

## 0.8.0 (September 2026)

**The phone release.** A work can now be checked by holding a phone up to a
speaker at [verify.obravera.com](https://verify.obravera.com), not only by
checking the file on a computer.

**New**
- **Check a work by phone.** Each registration now carries an acoustic
  fingerprint, so a recording made through a microphone can be recognised.
- **Add fingerprints to earlier works** (API Key Management). Gives works
  registered before this version a fingerprint, without changing or
  re-exporting the audio.
- **Register existing works** (API Key Management). Registers works the server
  doesn't have yet, such as ones embedded while offline. **Only your own works
  are registered**; a file carrying another creator's credential is listed and
  left alone.
- **Works in several files (audiobook chapters)**: every chapter can now be
  recognised by phone, not just the first.
- **Update notice**: the app tells you when a newer version is available. It
  never downloads or installs anything.
- **Downloads move here**, signed and notarised, with checksums
  ([how to check a download](https://github.com/obravera-com/obravera#verifying-a-download)).

**Changed**
- **Default embed strength is now 15** (was 10), for reliable recognition over a
  microphone. Measured cost: −3.53 dB SNR. Existing files are unaffected.
- **Embedding registers the work** automatically, including from the command
  line.
- **AudioSeal-only works** are registered too. A phone check reports them as
  "Recognised, not verified", and the app warns you when you choose it.
- **Clearer reports**: register and attach name every file that needs your
  attention, and why. Messages about API keys distinguish a rejected key, too
  many attempts, and an unreachable server.

**Fixed**
- Intel Macs: a first launch could switch to AudioSeal on its own, and
  AudioSeal was far slower than it should be.
- Windows: saving an API key could report an error although it had been saved.
- A stale copy of your API key could overwrite a newer one.
- The folder-watching agent now stops cleanly and says what to do.

**Known limitations**
- The Windows kit isn't code-signed yet.
- On long files the window can show "Not Responding" while it works. Leave it
  to finish, and don't click Embed again while it's busy: a second click
  starts a second embed. Addressed in 0.8.1.
- Single-file embed accepts WAV and MP3; convert other formats to WAV first.

**Open source**: each download includes `THIRD-PARTY-NOTICES.txt`; sources are
at [Third-party sources for ObraVera 0.8.0](https://github.com/obravera-com/obravera/releases/tag/third-party-sources-0.8.0).

---

## 0.7.1 (June 2026)

**Fixed**
- The folder-watching agent runs from the installed app and uses its bundled
  tools, instead of needing them installed separately.
- The agent follows the preset's ISCC setting and passes on its operator ID,
  studio ID and AI-usage declaration.

---

## 0.7.0 (June 2026)

**New**
- **French.** The whole app is translated, with the language switchable in the
  app and in macOS System Settings.
- **Folder watching.** Drop files into a watched folder and ObraVera watermarks,
  signs and registers them in the background, using your Quick Apply preset.

---

## 0.6.0 (May 2026)

**New**
- **Compilations.** Combine several watermarked sources into one work (the
  Compile tab, or `obravera compile`), keeping the attribution of every part.
  Verify shows each part's declared and detected watermark side by side.

**Changed**
- Clearer API-key error messages.

**Fixed**
- Windows: audiowmark could fail on machines without certain runtime files; the
  kit now includes them and tests the watermarking tools during installation.

---

## 0.5.0 (April 2026)

**New**
- **verify.obravera.com**, the online verifier, and the app points to it out of
  the box.
- Works offline: AudioSeal's model is included, so the first embed no longer
  needs a download.
- A build for Intel Macs.

**Changed**
- The AudioSeal watermark's error-correction layout changed to fix a rare silent
  error. Older AudioSeal watermarks are still read.
- Batch embed shows which file it's working on as it starts, not after.

---

## 0.4.0 (April 2026)

**New**
- The first packaged Mac app.
- **Embed presets**: save, edit and apply your usual settings in one click.
- API Key Management in its own tab.

---

Earlier versions were internal test builds.
