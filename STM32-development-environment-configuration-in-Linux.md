* 概述
    * 目的
    * 开发环境描述
    * Eclipse构建的STM32集成开发环境结构
    * GDB / GDB Server调试模型


* 搭建步骤


* 详细的搭建过程
    * 安装eclipse IDE for C/C++ developers
    * 安装交叉编译链arm-none-eabi-gcc
    * 安装JLink驱动
    * 安装GNU ARM Eclipse插件包
    * 新建一个LED_Test工程并配置、编译  


* 使用C/C++ GDB HardWare Debugging进行硬件调试
    * 安装GDB调试插件--C/C++ GDB HardWare Debugging
    * 设置Eclipse调试环境并调试
    * 另一种调试的方法


* 使用arm-none-eabi-gdb直接进行硬件调试

# 概述
## 目的
由于考虑到未来要在系统中集成机器视觉(OpenCV)和构建以ROS为核心的感知，规划和控制平台，需要在Linux下进行大量的协同开发工作。所以这里将原先飞控代码的开发环境从Win下的keil5转到Linux下的eclipse中。下面简单介绍一下开发环境，以作参考

## 开发环境介绍
宿主机：
* 操作系统：Ubuntu 16.04 LTS Desktop AMD64
* 集成开发环境：Eclipse IDE for C/C++ developers(neno)
* 交叉工具链：arm-none-eabi-gcc
* JLink驱动：JLink_Linux_V434a


硬件平台：
* MCU：STM32F103T8U6
* JLink：V8
* USB转串口：Silicon Labs CP2101

## Eclipse构建的STM32集成开发环境结构
![picture](.images/1.png)

## GDB / GDB Server调试模型

# 搭建步骤
#### 1. 安装eclipse IDE for C/C++ developers
#### 2. 安装交叉编译链arm-none-eabi-gcc
#### 3. 安装JLink驱动
#### 4. 安装GNU ARM Eclipse插件包
#### 5. 新建一个LED_Test工程并配置、编译
#### 6. 安装GDB调试插件--C/C++ GDB HardWare Debugging
#### 7. 设置Eclipse调试环境并调试

# 详细的搭建过程步骤
## 1. 安装eclipse IDE for C/C++ developers
