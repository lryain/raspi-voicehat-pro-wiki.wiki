# 树莓派设置指南：轻松操作步骤
好消息！你已经备齐了所有组件，接下来我们就一步步教你给树莓派安装HAT扩展板。

首先，我们默认你已经安装好树莓派操作系统（Raspberry Pi OS）并可以正常使用。现在开始吧！


## 步骤1：更新系统软件
首先要做的是确保树莓派的软件处于最新状态。打开**终端**（可在主菜单的“附件”选项中找到），依次运行以下两条命令：

```bash
sudo apt update
sudo apt-get -y upgrade
```

接下来，更新Python的设置工具，避免后续出现问题：

```bash
sudo apt install --upgrade python3-setuptools
```

下图展示了该步骤在终端中的显示效果（供参考）：
<br/>
<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/raspi-voicehat-python-depens-install.png" width="380" height="240" alt="在树莓派终端中安装Python依赖包">  


## 步骤2：搭建Python虚拟环境
如果你使用的是**树莓派操作系统Bookworm版本（或更新版本）**，则需要通过Python虚拟环境来安装模块。这种方式能让项目的依赖包保持规整，避免与其他软件产生冲突。

### 步骤2.1：安装虚拟环境工具
首先，安装创建虚拟环境所需的软件包：

```bash
sudo apt install python3.11-venv
```

### 步骤2.2：创建虚拟环境
运行以下命令，创建一个名为`env`的虚拟环境（你也可以自定义名称，只需将`env`替换成你喜欢的名字即可）：

```bash
python -m venv env --system-site-packages
```

其中，`--system-site-packages`参数的作用是让虚拟环境能够使用系统中部分核心的Python全局包（这对保证树莓派硬件兼容性很有帮助）。

### 步骤2.3：激活虚拟环境
最后，执行以下命令激活虚拟环境：

```bash
source env/bin/activate
```

激活成功后，你会在终端命令行开头看到`(env)`标识（示例：`(env) pi@raspberrypi:~ $`）。


这样就完成啦！现在你拥有了一台系统完全更新、且配有整洁规范Python环境的树莓派，随时可以搭配HAT扩展板使用。