# Getting daikin2mqtt

## Releases
Unless you are helping with the development of daikin2mqtt you should probably use the latest release
of the software,

The latest release should be available at github.com/SMerrony/daikin2mqtt/releases/latest

## Binaries
A binary for 64-bit Linux (Debian-based) might be included with a release, otherwise you will need to build from source.

## Build from Source

### Prerequisites
 * *daikin2mqtt* is written in Ada - you will need GNAT Ada version 9.4 or later installed to build the software.
 * `ada-toml` from https://github.com/pmderodat/ada-toml
 * `mosquitto` (mosquitto-ada) from https://github.com/persan/mosquitto-ada
  
## Obtain the Source
* Download the code in either .zip or .tar.gz format from github.com/SMerrony/daikin2mqtt/releases/latest
* Uncompress the file
* `cd` into the source directory

## Build
`gprbuild -Xmode=release`

The build should complete quickly with no errors and produce a 
`daikin2mqtt` executable in the current directory.

Now move on to [Configuration](Configuration.md).