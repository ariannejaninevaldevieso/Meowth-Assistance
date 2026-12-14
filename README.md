# Mouthful — Lip Sync Studio

A responsive Flutter app for recording dialogue or importing a WAV clip, then creating and refining a frame-based mouth-shape guide. Sessions are stored locally on the device/browser.

## Run

```sh
flutter pub get
flutter run -d chrome
```

For mobile, run the app from an IDE or use `flutter run` with a connected device. The app requests microphone permission when recording begins. Browser microphone access requires `localhost` or a secure HTTPS origin.

## Use

- Record audio from the microphone or import an uncompressed PCM WAV file.
- Preview and scrub audio alongside a synchronized mouth-shape preview.
- Review the viseme timeline, switch between 24 and 30 FPS, and edit generated keys.
- Reopen or delete locally saved sessions.
- Visit **Learn visemes** for the supplied mouth-shape chart and animation tips.

The importer currently accepts mono or stereo PCM WAV with 8-, 16-, 24-, or 32-bit samples. Other formats (including MP3) are not decoded by the analysis pipeline.

## Analysis method and limitations

Analysis runs offline on the selected audio. It divides the waveform into 100 ms windows, calculates each window’s RMS amplitude, normalizes levels against the clip’s loudest window, and maps those levels to four broad poses: Rest, Round, Wide, and Open. A key is added when the pose changes. Key frame numbers use `floor(time_seconds × FPS)`.

This is a rough loudness-to-pose timing aid, not speech recognition or phoneme detection. Loudness cannot reliably distinguish vowels (such as O and E) or detect lip closures and consonants (including M/B/P, F/V, and L); background noise may trigger an open pose. Listen to the clip and refine keys manually. No audio is sent to a server.

## Storage and dependencies

Session audio, analysis levels, and keys are stored in local preferences. A single clip is limited to 2 MB, and browser storage is further limited by the browser’s local-storage quota. Remove unneeded sessions if the browser reports a storage error.

The app uses Flutter packages `audioplayers`, `file_picker`, `record`, and `shared_preferences`. The supplied visual assets are bundled from the `01 - APP DEV_ Flutter` asset folder.
