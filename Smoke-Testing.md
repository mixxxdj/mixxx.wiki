Before doing a release, we want to confirm that our builds work on every platform. This ensures that it doesn't "emit smoke" when users try to use the new version.  We do not require QA of every feature.

## Smoke Test Process

1. You must test on a clean installation -- no preexisting library or configuration present.  Therefore you must be comfortable backing up or moving your existing settings in order to help us smoke test.
2. Install the new binary
3. Start it up and select a library location
4. Confirm that the library looks good, with columns in a sensible order and at a pleasant width.
5. If necessary, configure a sound card (some platforms choose a default)
6. Load a track
7. Play it.

If you're able to hear the music, the smoke test has passed