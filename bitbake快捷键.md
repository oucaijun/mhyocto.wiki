下载
bitbake -c fetchall
bitbake u-boot-imx

清除
bitbake u-boot-imx  linux-imx -v -c cleanall
bitbake -c clean  meta-toolchain

查看路径
bitbake grpc -e | grep ^S= 

看依赖
bitbake -g  grpc  && cat pn-depends.dot | grep -v -e '-native' | grep -v digraph | grep -v -e '-image' | awk '{print $1}' | sort | uniq

看层次、配置概览：
执行 bitbake -vDD，然后查看其输出，它告诉我们大量关于 BitBake 如何动作的信息。


Useful bitbake commands https://community.nxp.com/docs/DOC-94953
｛
bitbake commandDescriptionbitbake <image>Bake an image (add -k to continue building even errors are found in the tasks execution)bitbake <package> -c <task>Execute a particular package's task. Default Tasks names: fetch, unpack,patch, configure, compile, install, package, package_write, and build.
Example: To (force) compiling a kernel and then build, type:
$ bitbake  linux-imx -f -c compile
$ bitbake linux-imxbitbake <image > -g -u depexpShow the package dependency for image.
Example: To show all packages included on fsl-image-gui
$ bitbake fsl-image-gui -g -u depexp
 
NOTE: This command will open a UI window, so it must be execute on a console inside the host machine (either virtual or native).bitbake <package> -c devshellOpen a new shell where with neccesary system values already defined for packagehobbitbake frontend/GUI.bitbake <package> -c listtasksList all tasks for packagebitbake virtual/kernel -c menuconfigInteractive kernel configurationbitbake <image> -c fetchallFetch sources for a particular imagebitbake-layers show-layersShow layersbitbake-layers show-recipes "*-image-*"Show possible images to bake. Without "*-images-*", it shows ALL recipesbitbake -g <image> && cat pn-depends.dot | grep -v -e '-native' | grep -v digraph | grep -v -e '-image' | awk '{print $1}' | sort | uniqShow image's packagesbitbake -g <pkg> && cat pn-depends.dot | grep -v -e '-native' | grep -v digraph | grep -v -e '-image' | awk '{print $1}' | sort | uniqShow package's dependenciesbitbake –v <image> 2>&1 | tee image_build.logPrint (on console) and store verbose bakingbitbake -s | grep <pkg>Check if certain package is present on current Yocto Setup
｝
bitbake -v mypackage -c install -f &&'



ocean@mhc:~/fsl4-release-bsp/sources$ find . -name "*core-image-minimal*.bb"
./meta-openembedded/meta-xfce/recipes-core/images/core-image-minimal-xfce.bb
./poky/meta/recipes-core/images/core-image-minimal.bb




