Welcome to the freebsd-wifi-build wiki!

# A short example of how to use these scripts

# Overview

The build scripts make a few assumptions:

- The root and obj are built relative to the current directory;
- The source directory is the current directory - ie, run the scripts from inside the src checkout you wish to build from
- The configuration files are relative to the build script directory

# Assumptions

- (platformname) is the configuration file name
- (archname) is BUILDNAME in the config file - this is used to construct the path for object and root directories for the system build
- This is because multiple platforms share the same architecture, so it's easier to have one shared architecture for the build tools, objdir and root
- (kernconf) is the KERNCONF entry in the configuration file

# Setup

- Check out a source tree - I use /data/freebsd/mips/head/src
- Check out these build scripts - I use /data/freebsd/build
- Make sure you've written, adapted or checked the configuration file in question - here these live in /data/freebsd/build/cfg/
- Run the build/install as root, with the platformname matching what you've chosen from /data/freebsd/build/cfg/(platformname):
- cd /data/freebsd/mips/head/src/
- /data/freebsd/build/bin/build (platformname) buildworld buildkernel installworld installkernel distribution
- build the firmware - this depends on the platform in question.
- For "routerstation pro", it's a ubiquiti board, so do /data/freebsd/build/bin/build rspro mfsroot fsimage ubnt
- For say, the dlink dir825b1, it'll be /data/freebsd/build/bin/build dir825b1 mfsroot fsimage dlink
- For the atheros reference boards that use uboot, it'll be /data/freebsd/build/bin/build (board) mfsroot fsimage uboot