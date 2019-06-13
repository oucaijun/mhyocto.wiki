`curl "https://mirrors.tuna.tsinghua.edu.cn/git/git-repo" > ~/qh/repo  && chmod a+x ~/qh/repo`

`初始化`

`~/qh/repo init -u git://git.freescale.com/imx/fsl-arm-yocto-bsp.git -b imx-3.14.28-1.0.0_ga --repo-url='https://mirrors.tuna.tsinghua.edu.cn/git/git-repo/'`

`可以先加环境变量然后就不用每次命令都带上它了。`

`export REPO_URL='https://mirrors.tuna.tsinghua.edu.cn/git/git-repo/'`
`~/qh/repo init -u git://git.freescale.com/imx/fsl-arm-yocto-bsp.git -b imx-3.14.28-1.0.0_ga`
