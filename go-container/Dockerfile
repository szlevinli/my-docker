# 使用Go的官方基础镜像
FROM golang:1.22

# 设置Go代理
RUN go env -w GO111MODULE=on && \
    go env -w GOPROXY=https://mirrors.aliyun.com/goproxy/,direct

# 设置工作区
WORKDIR /workspace

# 我们可以提前下载一些常用的工具，但这不是必需的
# RUN go get github.com/githubnemo/CompileDaemon

# 容器启动时运行的命令，保持容器运行
CMD tail -f /dev/null
