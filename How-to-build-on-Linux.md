**Requirements:**

## Debian/Ubuntu/Mint
`apt-get install cmake libmysqlclient-dev libssl1.0-dev libboost-all-dev libprotobuf-dev protobuf-compiler`

**Create directory structure** like this:
* build
* install
 * bin (will be created by `make install`, contains executable & cfg files)
 * data
   * maps (contains maps extracted with wow-pp extractor from wow client)
   * wowpp (created with `ln -s /path/to/wow-pp-data/wowpp wowpp`)
* src (git repo of wow-pp)

To **build and install** (copy to install/bin) wow-pp do this:

`cmake -DWOWPP_BUILD_TOOLS=0 -DWOWPP_BUILD_EDITOR=0 -DWOWPP_BUILD_TESTS=0 -DCMAKE_INSTALL_PREFIX=../install ../src`

`make -j8`

`make install`

If you have problems check the docker files and bash scripts in [wow-pp-setup](https://github.com/Kyoril/wow-pp-setup). They do nearly the same things you want to do on your host system.