## 使用docker
1. 下载镜像 `docker pull tungyao/webdav:v1.9.6`
2. 运行 `docker run -d --name=webdav --restart=always -v /mnt:/mnt -v /home/dong/webdav:/home/db -p 8049:80 -e UNAME=zxc -e UPASS=zxc -e MAXERR=0 tungyao/webdav:v1.9.6`
3. 环境变量的作用主要是输入一个管理用户，目录挂载是必须的，还要注意目录权限