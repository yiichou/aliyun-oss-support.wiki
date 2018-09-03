
## 下载

最新版本：[latest release](https://github.com/IvanChou/aliyun-oss-support/releases/latest)

历史版本：[releases](https://github.com/IvanChou/aliyun-oss-support/releases)

~~在下载页面中 `aliyun-oss.zip` 是正式发布版本，使用了 phar 打包，如果你需要修改插件，请下载 `Source code (zip)` 版本使用~~

已经放弃使用 phar 了，在各类环境下问题太多

## 安装

1. Wordpress 管理后台安装

2. 手动解压上传到 `wp-content/plugins` 目录下

## 配置

### 基本配置

根据提示配置即可

![](https://github.com/IvanChou/aliyun-oss-support/raw/master/screenshot.png)

#### 使用阿里云内网

如果你使用的 ECS 与 OSS 在同一区域，可以开启内网传输，节约流量

勾选『区域/数据节点』下的 『内网』选项即可

#### 使用自定义/CDN 域名

『Bucket 域名/Bucket Host』一项可以设置为你的 OSS 自定义域名或 CDN 域名，它仅仅是用来生成文件 Url 的，上传等操作并不依赖它

### 图片服务

根据提示配置即可

更多关于 图片服务 的使用，请参照 [图片服务详解](https://github.com/IvanChou/aliyun-oss-support/wiki/How-to-use-Image-Service)

## 卸载

后台卸载即可

为了保持纯净，卸载时会一并删除配置信息
