# flab-remote-build

A disposable build repository for testing outbound-only builds. A forge
starts `build.yml` with a source commit and a script, waits, and downloads
the result. No secrets are stored here and nothing here connects back.
