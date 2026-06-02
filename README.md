# mujoco-docker-vnc## MuJoCo  RL可视化启动教程（基于你的环境）myenv

### 环境信息
| 项目 | 配置 |
|------|------|
| 容器 | `kongdeping-isaac-sim` |
| SSH 端口 | `6037` |
| VNC 端口 | `5901` |
| VNC 密码 | `666` |
| Conda 环境 | `myenv` |
| 项目路径 | `/workspace/openarmx_robosuite_RL/openarmx_robosuite_RL-6.0/project` |

---

## 完整启动流程

### 步骤 1：建立 SSH 隧道（Windows PowerShell）

Powershell


ssh -L 5901:127.0.0.1:5901 root@192.168.37.20 -p 6037

**验证隧道**：
Powershell


netstat -an | findstr :5901


应显示 `LISTENING`

---

### 步骤 2：进入容器（新终端）

Bash

ssh -p 6037 root@192.168.37.20

---

### 步骤 3：启动 VNC 服务（容器内）


# 配置密码
mkdir -p /isaac-sim/.vnc
printf '666\n' | vncpasswd -f > /isaac-sim/.vnc/passwd
chmod 600 /isaac-sim/.vnc/passwd

Bash


# 清理旧进程
pkill -9 Xtigervnc 2>/dev/null
rm -rf /tmp/.X1-lock /tmp/.X11-unix/X1 2>/dev/null


# 启动 VNC 服务器
Xtigervnc :1 -geometry 1920x1080 -depth 24 -rfbauth /isaac-sim/.vnc/passwd -localhost no &

# 等待启动
sleep 5

# 启动 XFCE 桌面
DISPLAY=:1 dbus-launch --exit-with-session startxfce4 &


**验证 VNC**：
Bash

ss -lntp | grep 5901  # 应显示 LISTEN
ps -ef | grep Xtigervnc | grep -v grep  # 应有进程
```

---

### 步骤 4：连接 VNC 桌面（Windows）

1. **打开 TightVNC Viewer**
2. **地址**：`localhost:5901`
3. **密码**：`666`

---

### 步骤 5：在 VNC 桌面中运行 MuJoCo

在 VNC 桌面内**右键 → Open Terminal Here**，然后执行：

bash
# 激活环境
conda activate rl

# 进入项目目录
cd /workspace/openarmx_robosuite_RL/openarmx_robosuite_RL-6.0/project

# 运行查看器
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 NUMBA_DISABLE_JIT=1 \
python run_openarmx_standalone_viewer.py --pure-physics --debug-state


## 一键启动脚本

### 容器内创建 `/tmp/start_vnc.sh`：
Bash


#!/bin/bash
echo "🚀 启动 VNC 服务..."

# 清理
pkill -9 Xtigervnc 2>/dev/null
rm -rf /tmp/.X1-lock /tmp/.X11-unix/X1 2>/dev/null

# 配置密码
mkdir -p /isaac-sim/.vnc
printf '666\n' | vncpasswd -f > /isaac-sim/.vnc/passwd
chmod 600 /isaac-sim/.vnc/passwd

# 启动 VNC
Xtigervnc :1 -geometry 1920x1080 -depth 24 -rfbauth /isaac-sim/.vnc/passwd -localhost no &
sleep 5

# 启动桌面
DISPLAY=:1 dbus-launch --exit-with-session startxfce4 &
sleep 5



echo "✅ VNC 已启动"
echo "🔌 连接 localhost:5901，密码 666"

bash

chmod +x /tmp/start_vnc.sh
/tmp/start_vnc.sh

### 容器内创建 `/tmp/run_mujoco.sh`：

```bash
#!/bin/bash
conda activate myenv
cd /workspace/openarmx_robosuite_RL/openarmx_robosuite_RL-6.0/project
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 NUMBA_DISABLE_JIT=1 \
python run_openarmx_standalone_viewer.py --pure-physics --debug-state

bash

chmod +x /tmp/run_mujoco.sh
/tmp/run_mujoco.sh


---

## 端口配置总览

| 服务 | 容器端口 | 本地端口 | 用途 |
|------|----------|----------|------|
| SSH | 22 → 6037 | - | 远程连接 |
| VNC | 5901 | 5901 | TightVNC 连接 |


## 常见问题

| 问题 | 解决方案 |
|------|----------|
| `Connection refused` | 检查 SSH 隧道是否运行 |
| 黑屏 | 重启 VNC：`pkill -9 Xtigervnc` 后重新启动 |
| `GLFWError: Failed to open display` | 必须在 VNC 桌面终端内运行，不要用 SSH 终端 |
| `vncpasswd: command not found` | `apt-get install -y tigervnc-standalone-server` |
| 僵尸进程 | `pkill -9 Xtigervnc` 清理后重启 |

---

## 速查表

| 步骤 | 位置 | 命令 |
|------|------|------|
| 1 | Windows PowerShell | `ssh -L 5901:127.0.0.1:5901 root@192.168.37.20 -p 6037` |
| 2 | 新终端（SSH） | `ssh -p 6037 root@192.168.37.20` |
| 3 | 容器内 | `/tmp/start_vnc.sh` |
| 4 | Windows | TightVNC → `localhost:5901`，密码 `666` |
| 5 | VNC 桌面终端 | `/tmp/run_mujoco.sh` |






## 🎯 OpenArmX 双臂机器人仿真启动总结()

### 📋 完整启动流程

#### **第一步：建立 SSH 隧道（Windows PowerShell）**
Powershell

ssh -L 5901:127.0.0.1:5901 root@192.168.37.20 -p 6037

保持窗口运行，最小化即可。

---

#### **第二步：进入容器（新终端）**
Bash

ssh -p 6037 root@192.168.37.20
# 密码：输入您的 SSH 密码

---

#### **第三步：启动 VNC 服务（容器内）**
Bash

# 清理旧进程
pkill -9 Xtigervnc 2>/dev/null
rm -rf /tmp/.X1*

# 启动 VNC 服务器
Xtigervnc :1 -geometry 1920x1080 -depth 24 -localhost no &

# 等待 5 秒
sleep 5

# 启动 XFCE 桌面
DISPLAY=:1 dbus-launch --exit-with-session startxfce4 &

#### **第四步：连接 VNC 桌面**
1. 打开 **TightVNC Viewer**
2. 地址：`localhost:5901`
3. 密码：`666`

---

#### **第五步：在 VNC 桌面中启动仿真**
在 VNC 桌面内打开终端（右键 → Open Terminal Here），执行：

bash
# 加载环境
source /workspace/openarmx_ws/install/setup.bash

# 启动仿真
ros2 launch openarmx_bimanual_moveit_config demo_sim.launch.py

---

### 🎮 仿真操作

RViz 启动后：

| 操作 | 步骤 |
|------|------|
| **选择手臂** | Planning Group → `left_arm` 或 `right_arm` |
| **选择动作** | Goal State → `hands_up` / `home` |
| **规划路径** | 点击 **Plan** 按钮 |
| **执行运动** | 点击 **Execute** 按钮 |
| **控制夹爪** | Planning Group → `left_gripper` → Goal State → `open`/`closed` |
| **调整速度** | Velocity Scaling Factor → 建议 0.1-0.3 |

---

### ✅ 成功标志

- RViz 窗口自动打开
- 显示**双臂机械臂** 3D 模型
- 左侧有 **Planning** 面板
- 控制台无错误信息

---

### 🐛 常见问题快速解决

| 问题 | 解决方案 |
|------|----------|
| `Permission denied` (SSH) | 检查密码是否正确 |
| `bind: Permission denied` | 关闭占用 5901 端口的程序 |
| VNC 黑屏 | `pkill -9 Xtigervnc` 后重新启动 |
| 找不到包 | 确保已编译：`colcon build --packages-select openarmx_bimanual_moveit_config` |
| RViz 无机器人 | 检查 Fixed Frame 是否为 `base_link` |

---

### 📦 已编译的必要包

```bash
# 仿真核心包
- openarmx_description       # 机器人描述文件
- openarmx_bimanual_moveit_config  # MoveIt 配置
- openarmx_bringup           # 启动文件
- openarmx_preview_bringup   # 预览启动
```

---

### 🔄 快速重启脚本

保存为 `/tmp/start_sim.sh`：

```bash
#!/bin/bash
# 启动 VNC
pkill -9 Xtigervnc 2>/dev/null
rm -rf /tmp/.X1*
Xtigervnc :1 -geometry 1920x1080 -depth 24 -localhost no &
sleep 5
DISPLAY=:1 dbus-launch --exit-with-session startxfce4 &

echo "✅ VNC 已启动"
echo "📡 连接 localhost:5901，密码 666"
echo ""
echo "在 VNC 终端中执行："
echo "source /workspace/openarmx_ws/install/setup.bash"
echo "ros2 launch openarmx_bimanual_moveit_config demo_sim.launch.py"
```

使用：
```bash
chmod +x /tmp/start_sim.sh
/tmp/start_sim.sh
```

---

**现在您可以在 VNC 桌面中启动仿真了！** 🚀




## 🎯 MuJoCo 可视化完整启动步骤总结（）

基于你的环境（容器 `kongdeping-isaac-sim`，SSH端口 `6037`，VNC端口 `5901`），以下是完整的启动流程：

---

### 📋 整体流程概览

| 步骤 | 位置 | 操作 |
|------|------|------|
| 1 | Windows PowerShell | 建立 SSH 隧道 |
| 2 | 终端 | SSH 进入容器 |
| 3 | 容器内 | 启动 VNC 服务 |
| 4 | Windows | TightVNC 连接 |
| 5 | VNC 桌面终端 | 运行 MuJoCo |

---

### 步骤 1：建立 SSH 隧道（Windows PowerShell）

powershell
ssh -L 5901:127.0.0.1:5901 root@192.168.37.20 -p 6037

**保持此窗口运行，最小化即可。**

验证隧道成功：
Powershell

netstat -an | findstr :5901
应显示 `LISTENING`

---

### 步骤 2：进入容器（新终端）

Bash

ssh -p 6037 root@192.168.37.20
# 输入密码

---

### 步骤 3：启动 VNC 服务（容器内）


# 安装 VNC（首次需要）
apt-get update
apt-get install -y tigervnc-standalone-server tigervnc-common xfce4 dbus-x11

# 设置密码
mkdir -p /root/.vnc
vncpasswd -f <<< "666" > /root/.vnc/passwd
chmod 600 /root/.vnc/passwd


Bash

# 清理旧进程
pkill -9 Xtigervnc 2>/dev/null
rm -rf /tmp/.X1* 2>/dev/null


# 启动 VNC 服务器
Xtigervnc :1 -geometry 1920x1080 -depth 24 -rfbauth /root/.vnc/passwd -localhost no &

# 等待启动
sleep 5

# 启动 XFCE 桌面
DISPLAY=:1 dbus-launch --exit-with-session startxfce4 &

echo "✅ VNC 已启动，密码: 666"
```

验证 VNC 运行：
Bash

ss -lntp | grep 5901   # 应显示 LISTEN

---

### 步骤 4：连接 VNC 桌面（Windows）

1. 打开 **TightVNC Viewer**
2. 地址：`localhost:5901`
3. 密码：`666`
4. 点击 **Connect**

成功后会看到 XFCE 桌面环境。

---

### 步骤 5：在 VNC 桌面中运行 MuJoCo

在 VNC 桌面内：
- 右键桌面 → **Open Terminal Here**
- 或点击菜单 → Terminal

执行以下命令：

```bash
# 激活 conda 环境
conda activate mujoco_env_py310

# 进入项目目录
cd /workspace/openarmx_mujoco-6.0_basic

# 设置显示
export DISPLAY=:1

# 运行 MuJoCo 控制程序
python control.py
```

---

### 🚀 一键启动脚本

将以下脚本保存到容器内 `/tmp/start_mujoco_vnc.sh`：

```bash
#!/bin/bash
# 启动 VNC
pkill -9 Xtigervnc 2>/dev/null
rm -rf /tmp/.X1* 2>/dev/null

mkdir -p /root/.vnc
vncpasswd -f <<< "666" > /root/.vnc/passwd
chmod 600 /root/.vnc/passwd

Xtigervnc :1 -geometry 1920x1080 -depth 24 -rfbauth /root/.vnc/passwd -localhost no &
sleep 5
DISPLAY=:1 dbus-launch --exit-with-session startxfce4 &

echo "✅ VNC 已启动，连接 localhost:5901，密码 666"
```

使用：
```bash
chmod +x /tmp/start_mujoco_vnc.sh
/tmp/start_mujoco_vnc.sh
```

---

### ✅ 成功标志

- MuJoCo 查看器窗口打开
- 显示 OpenArmX 双臂机器人 3D 模型
- 右侧面板有关节控制滑块

---

### 🐛 常见问题快速解决

| 问题 | 解决方案 |
|------|----------|
| `Connection refused` | 检查 SSH 隧道是否运行 |
| `No password configured` | 重新执行步骤 3 设置密码 |
| VNC 黑屏 | `pkill -9 Xtigervnc` 后重启 |
| `command not found: vncpasswd` | `apt-get install tigervnc-standalone-server` |
| 无法导入 mujoco | `conda activate mujoco_env_py310` |

---

### 📌 速查表

| 操作 | 命令 |
|------|------|
| 建立隧道 | `ssh -L 5901:127.0.0.1:5901 root@192.168.37.20 -p 6037` |
| 进入容器 | `ssh -p 6037 root@192.168.37.20` |
| 启动 VNC | `/tmp/start_mujoco_vnc.sh` |
| 连接 VNC | TightVNC → `localhost:5901`，密码 `666` |
| 运行 MuJoCo | `conda activate mujoco_env_py310 && cd /workspace/openarmx_mujoco-6.0_basic && python control.py` |

---

完成以上步骤后，你就能看到 OpenArmX 双臂机器人的 MuJoCo 仿真
