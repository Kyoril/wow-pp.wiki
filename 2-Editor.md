## Build wowpp with editor
```
cmake -DWOWPP_BUILD_EDITOR=ON -DWOWPP_BUILD_TOOLS=ON <dir>
```

## Get and compile OGRE
* clone from https://bitbucket.org/sinbad/ogre/ (requries mercurial)

Required Debian packages to build:
```
mercurial
libprotobuf-dev
protobuf-compiler
mercurial
libxaw7-dev
libfreetype6-dev
libxrandr-dev
qtbase5-dev
qtmultimedia5-dev
libqt5x11extras5-dev
nvidia-cg-dev
```

## Config & run

Required Debian packages to run:
```
libqt5multimediawidgets5
libqt53dextras5
```

wowpp_editor.cfg
```
version = 1

log = 
(
	active = 1
	fileName = "wowpp_editor.log"
	buffering = 0
)

game = 
(
	dataPath = "/home/user/workspace/wow-pp/data/"
	wowGamePath = "/media/hdd1/World of Warcraft/"
)
```

resources.cfg
```
[General]
FileSystem=/home/user/workspace/wow-pp/editor/

[WoW]
MPQ=/media/hdd1/World of Warcraft/Data/common.MPQ
MPQ=/media/hdd1/World of Warcraft/Data/expansion.MPQ
MPQ=/media/hdd1/World of Warcraft/Data/patch.MPQ
MPQ=/media/hdd1/World of Warcraft/Data/patch-2.MPQ
MPQ=/media/hdd1/World of Warcraft/Data/deDE/expansion-locale-deDE.MPQ
MPQ=/media/hdd1/World of Warcraft/Data/deDE/locale-deDE.MPQ
MPQ=/media/hdd1/World of Warcraft/Data/deDE/patch-deDE.MPQ
MPQ=/media/hdd1/World of Warcraft/Data/deDE/patch-deDE-2.MPQ
```

plugins.cfg
```
# Defines plugins to load

# Define plugin folder
PluginFolder=/home/user/workspace/ogre/lib/

# Define plugins
#Plugin=RenderSystem_Direct3D9
Plugin=RenderSystem_GL
Plugin=Plugin_ParticleFX
Plugin=Plugin_BSPSceneManager
Plugin=Plugin_CgProgramManager
Plugin=Plugin_PCZSceneManager
Plugin=Plugin_OctreeZone
Plugin=Plugin_OctreeSceneManager
```