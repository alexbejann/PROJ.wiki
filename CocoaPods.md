Wiki inspired from [ngageopoint/PROJ](https://github.com/ngageoint/PROJ/wiki/CocoaPods)

# PROJ-LibTIFF

* [Download](https://proj.org/en/9.2/download.html#current-release) and build the PROJ release
* [Compile](https://proj.org/en/9.2/install.html#compilation-and-installation-from-source-code) PROJ (install not required)
* Grab the following generated files from the build for setting up the CocoaPods release branch
  * ```data/proj.db```
  * ```src/proj_config.h```

# Setup 
* Sync the fork with [OSGeo/PROJ](https://github.com/OSGeo/PROJ)
* Go to the desired [release](https://github.com/OSGeo/PROJ/releases) tag
* Create a new branch on the fork from the release tag commit
  * branch_name potentially as ```x.x.x_release``` to be used for ```x.x.x release/tag``` and ```x.x.x.x patch``` releases/tags as needed
  * ```git branch branch_name <commit-hash>```
  * ```git push origin branch_name```
* Update the branch with additional [files and changes](https://github.com/alexbejann/PROJ/wiki/CocoaPods#files-and-changes)
* Test using lint locally
* Create a [release](https://github.com/alexbejann/PROJ/releases) to match the PROJ release (x.x.x or x.x.x.x for patch releases)
* Test using ```lint spec```
* Deploy to trunk

# Files and Changes

[Changes for CocoaPods](https://github.com/libsdl-org/libtiff/compare/master...alexbejann:libtiff:4.6.2_release) on the new branch.
_Note: I manually enforce the libtiff support by removing the TIFF_ENABLED._
* Adjusted [CMakeLists.txt](https://github.com/ngageoint/PROJ/compare/master...alexbejann:PROJ:9.3.1_release#diff-1e7de1ae2d059d21e1dd75d5812d5a34b0222cef273b7c3a2af62eb747f9d20a)
* Added libtiff dependency to [PROJ-LibTIFF.podspec](https://github.com/ngageoint/PROJ/compare/master...alexbejann:PROJ:9.3.1_release#diff-1a22356b8607ef0dd948b151a2c976e2d91f6d8c754531c4ab5be5ffc4300f0c)
* Adjusted the [src/grids.cpp](https://github.com/ngageoint/PROJ/compare/master...alexbejann:PROJ:9.3.1_release#diff-bd2c4dbe29e5b64a23731ef910683e832f0a92f01920b45006e1e976fa7cae93) to enforce libtiff

# Build & Deploy

PROJ-include
[CocoaPod Specs](https://github.com/CocoaPods/Specs/tree/master/Specs/6/9/7/PROJ-include)

lint locally:

```pod lib lint PROJ-include.podspec```

lint release:

```pod spec lint PROJ-include.podspec```

deploy to trunk:

```pod trunk push PROJ-include.podspec```


PROJ-LibTIFF
[CocoaPod Specs](https://github.com/CocoaPods/Specs/tree/b4ca408df55672d93b1a1fad02f6d6e385e5ca89/Specs/d/2/0/PROJ-LibTIFF/9.3.1)

_NOTE: If you released a new version of the PROJ-LibTIFF dependencies don't forget to update your pod repo by running ```pod repo update``` before running the commands below, otherwise will fail._

lint locally:

```pod lib lint PROJ-LibTIFF.podspec --use-libraries --allow-warnings```

lint release:

```pod spec lint PROJ-LibTIFF.podspec --use-libraries --allow-warnings```

deploy to trunk:

```pod trunk push PROJ-LibTIFF.podspec --use-libraries --allow-warnings```
