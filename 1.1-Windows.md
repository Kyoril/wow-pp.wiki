# How to build on Windows

The easiest way to build WoW++ on Windows is to use the wow-pp-setup tool, which is embedded as a submodule.

After cloning, make sure that you initialize the submodules by entering the following two git commands:

```
git submodule init
git submodule update
```

After that, run the setup tool, namely wow-pp-setup/wow-pp-setup.exe and follow the guidelines in this tool. It will check for installed software, operating system versions and download all 3rd party libraries that aren't already installed on your system.

The tool does not need to be executed as administrator. However, if you need to install OpenSSL oder MySQL, both setup processes will ask for administrator rights.

The tool will ultimately create a WoW.sln file, which you can simply open in Visual Studio and hit the "Build Solution" button.