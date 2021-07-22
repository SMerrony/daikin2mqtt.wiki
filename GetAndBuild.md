# Getting daikin2mqtt

## Releases
Unless you are helping with the development of daikin2mqtt you should probably use the latest release
of the software,

The latest release should be available at github.com/SMerrony/daikin2mqtt/releases/latest

## Binaries
A binary for 64-bit Linux (Debian-based) might be included with a release, otherwise you will need to build from source.

## Build from Source

### Prerequisites
 * *daikin2mqtt* is written in Go - you will need Go 1.16 or later installed to build the software.
  
## Obtain the Source
* Download the code in either .zip or .tar.gz format from github.com/SMerrony/daikin2mqtt/releases/latest
* Uncompress the file
* `cd` into the source directory

## Build
`go build cmd/daikin2mqtt.go`

If this is the first time you have built the software on this machine then go might automatically download a handful of small libraries that are used.

The build should complete quickly with no errors and produce a 
`daikin2mqtt` executable in the current directory.

Now move on to [Configuration](Configuration.md).