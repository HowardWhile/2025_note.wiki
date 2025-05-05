# Omniverse


## Isaac ROS

### Isaac ROS Common
目前的版本是3.2 Update 5

isaac ros 的基礎是 isaac ros common [doc](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_common/index.html) [github](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_common) ，isaac ros的環境又是依靠docker來建立的。

一般要執行isaac ros的各種功能都會先透過isacc ros common將docker image建立出來，再把容器環境跑起來。最後再執行對應的功能例如


```shell
cd ${ISAAC_ROS_WS}/src/isaac_ros_common && \
./scripts/run_dev.sh
```



#### 關於建立自訂的環境

只要把run_dev的關了，每次都要重新 apt update  & install 缺少的 pkg 

依照 **Customize your Dev Environment** To customize your development environment, reference [this guide](https://nvidia-isaac-ros.github.io/concepts/docker_devenv/index.html#development-environment). 裡面的建議，可以這樣做。

- **建立一個dockerfile輸入以下內容**

```shell
code ~/workspaces/isaac_ros-dev/docker_addons/Dockerfile.apriltag
```

```dockerfile
ARG BASE_IMAGE
FROM ${BASE_IMAGE}

RUN apt-get update && \
    apt-get install -y ros-humble-isaac-ros-apriltag && \
    apt-get install -y ros-humble-isaac-ros-examples && \
    apt-get install -y ros-humble-isaac-ros-apriltag-benchmark && \
    rm -rf /var/lib/apt/lists/*
```

- **維護配置檔** `.isaac_ros_common-config` 的 `CONFIG_IMAGE_KEY` 與 `CONFIG_DOCKER_SEARCH_DIRS` 

```shell
code ~/.isaac_ros_common-config
```

```shell
CONFIG_IMAGE_KEY=ros2_humble.apriltag
CONFIG_DOCKER_SEARCH_DIRS=(~/workspaces/isaac_ros-dev/docker_addons/)
```

- 在執行一次 `run_dev.sh` 來做出包含 docker_addons 的 image

```shell
cd ${ISAAC_ROS_WS}/src/isaac_ros_common && \
./scripts/run_dev.sh
```



#### 每次都要 apt update & install 

例如像是 [isaac_ros_apriltag](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_apriltag/isaac_ros_apriltag/index.html#) 的範例

```shell
cd ${ISAAC_ROS_WS}/src/isaac_ros_common && \
./scripts/run_dev.sh

sudo apt-get update
sudo apt-get install -y ros-humble-isaac-ros-apriltag
sudo apt-get install -y ros-humble-isaac-ros-examples
...
```

可以參考關於建立自訂環境**Customize your Dev Environment** To customize your development environment, reference [this guide](https://nvidia-isaac-ros.github.io/concepts/docker_devenv/index.html#development-environment). 

https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_benchmark/isaac_ros_benchmark/index.html#quickstart



#### 一些自訂環境的應用

如果我想在基礎的image上再整合兩個自訂的dockerfile的話可以這樣做

我維護了兩個dockerfile放在 `~/workspaces/isaac_ros-dev/docker_addons/` 

**Dockerfile.tools** 安裝工具

```dockerfile
ARG BASE_IMAGE
FROM ${BASE_IMAGE}

RUN apt-get update && \
    apt-get install -y net-tools htop && \
    rm -rf /var/lib/apt/lists/*
```



**Dockerfile.apriltag** 安裝isaac-ros-apriltag

```dockerfile
ARG BASE_IMAGE
FROM ${BASE_IMAGE}

RUN apt-get update && \
    apt-get install -y ros-humble-isaac-ros-apriltag && \
    apt-get install -y ros-humble-isaac-ros-examples && \
    apt-get install -y ros-humble-isaac-ros-apriltag-benchmark && \
    rm -rf /var/lib/apt/lists/*
```



**~/.isaac_ros_common-config** 設定範例

```shell
CONFIG_IMAGE_KEY=ros2_humble.tools.apriltag
CONFIG_DOCKER_SEARCH_DIRS=(~/workspaces/isaac_ros-dev/docker_addons/)
```

`.tools.apriltag` 它會先 build tools → 再 build apriltag → 成為一個新的 image！

