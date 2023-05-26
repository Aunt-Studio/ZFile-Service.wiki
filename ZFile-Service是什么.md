# ZFile Service 是什么

## ZFile 是什么

首先你可能需要知道[ZFile](https://www.zfile.vip/)是什么，因为这个项目可以看作是ZFile的辅助项目。

>最方便快捷的在线目录展示程序，支持将本地文件、FTP、SFTP、S3、OneDrive 等存储在网站上展示并浏览.

ZFile 功能十分强大————尤其是开通Pro版(a.k.a. 捐赠版) 之后。

其极具特色，包括但不限于：

* Docker、Docker Compose 支持(amd64/arm64)
* 响应式设计，多端兼容
* 支持文件操作：上传、下载、重命名、删除、新建文件夹等
* 本地文件一样的操作体验，支持拖拽选择，Ctrl + 鼠标左键 多选，Shift + 单击 多选，Ctrl + A 全选，Esc 取消全选
* 本地文件一样的上传体验，支持 Ctrl + V 粘贴上传文件/文件夹，拖拽粘贴上传文件/文件夹
* 图片画廊模式，且支持自定义列数，间距等信息。
* 文件夹加密
* 目录 readme 文档
* 文件/文件夹隐藏
* 自定义 js, css
* 支持在线浏览文本文件、PDF、图片、音乐、视频(支持 mp4、flv、hls)
* 文件直链和二维码
* 同时挂载多个存储策略
* 支持 S3 协议, 阿里云 OSS, FTP, 华为云 OBS, 本地存储, MINIO, OneDrive 国际/家庭/个人版/世纪互联版/SharePoint, , 七牛云 KODO, 腾讯云 COS, 又拍云 USS.

![image](https://github.com/yangnuozhen/ZFile-Service/assets/56541171/1e979857-e904-4c68-8e43-8b4ddc4bd911)

![image](https://github.com/yangnuozhen/ZFile-Service/assets/56541171/40306a1e-819b-4f59-b483-fde44d92d257)

ZFile分为三个不同版本，分别为社区版(FREE) ，捐赠版(PRO) ，定制版(供特殊需求用户)，多数情况下，开源版以满足多数用户的需求，如需了解定价，[请前往官网了解](https://www.zfile.vip/pricing)。

>以上片段参考资料:[ZFile 官网](https://www.zfile.vip/)、[ZFile 官方文档](https://docs.zfile.vip/)

## ZFile Service 是什么

ZFile Service 是适用于Windows系统下，便于让ZFile 以服务运行的项目。

这是一个Windows服务项目。

在第一个发行包发布时，支持的功能有：

* 将ZFile以服务运行，随服务的启动与停止控制ZFile的运行
* 实现轻松的配置
* 即点即用的控制台方案
* 支持自定义的ZFile服务端
* 支持自定义的JDK路径(请按照[ZFile 官方文档](https://docs.zfile.vip/)提供的信息选择正确的JDK)

其让ZFile以服务方式运行的特点，让ZFile在Windows 下多了开机自启、随心切换用户运行、一键在服务管理器启动等等原版不自带的特性。

