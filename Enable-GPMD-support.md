# Enabling GPMD (GoPro Masterdata Format) Support

GoPro saves GPS and other metadata as an additional data stream in the MP4 file.
In some cases the GPS information is not stored in the MP4 container metadata (e.g. in case GPS was not available at the start of the video).
For these scenarios SynoVideoGPS can detect that no GPS information was found and actively try to scan the metadata filestream for GPS information.
This way even more files can be scanned successfully and indexed by the PhotoStation.

## Use pre-compiled binaries in repository
You can use the precompiled binaries in the SynoVideoGPS Repository to add GPMD support to SynoVideoGPS
1. Download `gopro2json.bin` binary from the repository
2. Save it in the same directory as the SynoVideoGPS script
3. The SynoVideoGPS script will automatically detect the binary and use it in case MP4 metadata information do not contain GPS data

## Manually compile gopro2json
Sources: [Programster.org](https://blog.programster.org/extracting-gps-from-go-pro-hero-5), [faun.me](https://www.faun.me/2015/02/17/cross-compiling-golang-applications-for-synology-1513.html), [Gopro-Utils](https://github.com/stilldavid/gopro-utils)

If the `gopro2json.bin` binary for your architecture is not available for download you can compile it yourself using Go programming language. Ideally issue all commands from within a dedicated working directory.
1. Install Go: `sudo apt-get install golang-go`
2. Get gopro2json: `wget https://raw.githubusercontent.com/JuanIrache/gopro-utils/master/bin/gopro2json/gopro2json.go`
3. Prepare dependencies:
* ``export GOPATH=`pwd` `` (select GOPATH to be your working directory including the gopro2json.go)
* `go get github.com/JuanIrache/gopro-utils/telemetry`
* `go get github.com/paulmach/go.geo`
4. Rename `gopro2json.go` to `main.go`
5. Crosscompile gopro2json for your architecture from within the GOPATH directory
`GOOS=linux GOARCH=arm GOARM=7 go build` (example for ARMv7, e.g. DS216play)
Check supported ARM architectures [here](https://github.com/golang/go/wiki/GoArm)
6. Check successful compilation
* Copy the new binary (same name as your directory) to your Diskstation and rename it to `gopro2json.bin`
* Run `ffmpeg -y -i GOPRxxxx.MP4 -codec copy -map 0:m:handler_name:"<TABULATOR>GoPro MET" -f rawvideo gps-data.bin` (enter a literal tabulator in bash using `Strg+V` and then `Tab`) to create a binary file containing the GPMD metadata of your video GOPRxxxx.MP4 only
* Run `./gopro2json.bin -i gps-data.bin -o gps-data.json`
* The resulting `gps-data.json` can be opened in a browser to see the JSON structured metadata