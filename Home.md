Welcome to the FSharp.Text.RegexProvider wiki!

# Building

* Run `.paket/paket.bootstrapper.exe`
* Run `.paket/paket.exe restore`
* Run `packages\FAKE\tools\FAKE.exe build.fsx`

# Release procedure

* Update RELEASE_NOTES.md with version and changes.
* Run build and release: `packages\FAKE\tools\FAKE.exe build.fsx Release "NugetKey=YOURNUGETKEY"`
