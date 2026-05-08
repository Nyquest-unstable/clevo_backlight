# Clevo 键盘背光控制驱动 (clevo-xsm-wmi)

这是一个用于控制 Clevo（蓝天）笔记本键盘背光的 Linux 内核模块。

本项目基于 TUXEDO Computers GmbH 开发的 [tuxedo-wmi](http://www.linux-onlineshop.de/forum/index.php?page=Thread&threadID=26) 驱动进行二次开发。

## 特性

- 通过 sysfs 接口动态控制键盘背光的亮度、颜色、模式和开关状态
- 支持多种背光模式（静态、呼吸、彩虹、波浪等）
- 支持 RGB 全彩背光控制
- 支持 QT 图形界面控制（可选）
- 支持触摸板照明和前置 LED 灯条（实验性）

## 支持的设备

| 产品名称             | Clevo 型号             | 备注                    |
|----------------------|------------------------|-------------------------|
| P15SM                | Clevo P15SM            |                         |
| P15SM1-A             | Clevo P15SM1-A         |                         |
| P150IM               | Clevo P150IM           | TUXEDO XC1501           |
| P15xEMx              | Clevo P150IM           | TUXEDO XC1503           |
| P65_67RSRP           | Clevo P65_67RSRP       |                         |
| P65xRP               | Clevo P65xRP           | TUXEDO XC1507           |
| P65xHP               | Clevo P65xHP           | TUXEDO XC1507v2         |
| P7xxDM(-G)           | Clevo P7xxDM(-G)       | TUXEDO XUX506 / XUX706  |
| P7xxDM2(-G)          | Clevo P7xxDM2(-G)      | TUXEDO XUX507 / XUX707  |
| P750ZM               | Clevo P750ZM           |                         |
| P775DM3(-G)          | Clevo P775DM3(-G)      | TUXEDO XUX707           |
| N85_N87              | Clevo N850HJ           | TUXEDO DX1507 / DX1707  |
| P870DM               | Clevo P870DM           |                         |
| N85_87HP6            | Clevo N870HP6          |                         |
| P95_HP,HR,HQ         | Clevo P950HP6          |                         |
| **P95xER**           | **Clevo P95xER**       | **神舟精盾 T97e**       |
| P65_67HSHP           | Clevo P65_67HSHP       |                         |

## 安装

### 依赖

\`\`\`bash
# Ubuntu/Debian
sudo apt-get install git build-essential linux-headers-$(uname -r)

# Arch Linux
sudo pacman -S git base-devel linux-headers
\`\`\`

### 编译和安装

\`\`\`bash
# 克隆仓库
git clone https://github.com/cnlohr/clevo_xsm_wmi.git
cd clevo_xsm_wmi/module

# 编译
make

# 加载模块（临时）
sudo insmod clevo-xsm-wmi.ko

# 安装模块（永久）
sudo make install
sudo depmod
\`\`\`

## 使用方法

### sysfs 接口

驱动加载后，会在 \`/sys/devices/platform/clevo_xsm_wmi/\` 目录下创建以下控制文件：

| 文件 | 说明 | 可选值 |
|------|------|--------|
| \`kb_state\` | 背光开关 | 0=关闭, 1=开启 |
| \`kb_brightness\` | 亮度等级 | 0-7（0最暗，7最亮） |
| \`kb_color\` | 颜色设置 | black, blue, red, purple, green, ice, yellow, white, aqua |
| \`kb_mode\` | 背光模式 | 0=静态, 1=呼吸, 2=彩虹, 3=波浪 |
| \`kb_rgb\` | RGB 值 | 十六进制格式，如 FF0000 |

### 常用命令示例

\`\`\`bash
# 开启键盘背光
sudo sh -c 'echo 1 > /sys/devices/platform/clevo_xsm_wmi/kb_state'

# 关闭键盘背光
sudo sh -c 'echo 0 > /sys/devices/platform/clevo_xsm_wmi/kb_state'

# 设置亮度为最大
sudo sh -c 'echo 7 > /sys/devices/platform/clevo_xsm_wmi/kb_brightness'

# 设置颜色为蓝色
sudo sh -c 'echo blue > /sys/devices/platform/clevo_xsm_wmi/kb_color'

# 设置颜色为红色
sudo sh -c 'echo red > /sys/devices/platform/clevo_xsm_wmi/kb_color'

# 设置颜色为白色
sudo sh -c 'echo white > /sys/devices/platform/clevo_xsm_wmi/kb_color'

# 切换到呼吸模式
sudo sh -c 'echo 1 > /sys/devices/platform/clevo_xsm_wmi/kb_mode'

# 切换到彩虹模式
sudo sh -c 'echo 2 > /sys/devices/platform/clevo_xsm_wmi/kb_mode'

# 切换到波浪模式
sudo sh -c 'echo 3 > /sys/devices/platform/clevo_xsm_wmi/kb_mode'
\`\`\`

### 分区颜色设置

如果键盘支持分区颜色，可以分别设置不同区域的颜色：

\`\`\`bash
# 设置左、中、右三个区域为不同颜色
sudo sh -c 'echo red,green,blue > /sys/devices/platform/clevo_xsm_wmi/kb_color'
\`\`\`

### 开机自动加载

#### 方法一：使用 modprobe 配置

\`\`\`bash
# 安装模块
sudo cp clevo-xsm-wmi.ko /lib/modules/$(uname -r)/extra/
sudo depmod

# 设置开机自动加载
echo "clevo-xsm-wmi" | sudo tee /etc/modules-load.d/clevo-xsm-wmi.conf

# 设置默认背光参数
echo "options clevo_xsm_wmi kb_color=white,white,white kb_brightness=3" | sudo tee /etc/modprobe.d/clevo-xsm-wmi.conf
\`\`\`

#### 方法二：使用 systemd 服务

\`\`\`bash
# 启用 systemd 服务
sudo systemctl enable clevo-xsm-wmi
sudo systemctl start clevo-xsm-wmi
\`\`\`

## 添加新设备支持

如果你的设备不在支持列表中，可以通过以下步骤添加支持：

1. 查看你的设备型号：
\`\`\`bash
sudo dmidecode | grep "Product Name"
\`\`\`

2. 编辑 \`module/clevo-xsm-wmi.c\` 文件，在 \`clevo_xsm_dmi_table\` 数组中添加你的设备：

\`\`\`c
{
    .ident = "Clevo 你的型号",
    .matches = {
        DMI_MATCH(DMI_PRODUCT_NAME, "你的产品名称"),
    },
    .callback = clevo_xsm_dmi_matched,
    .driver_data = &kb_full_color_ops,  // 或其他操作结构
},
\`\`\`

3. 重新编译并加载模块：
\`\`\`bash
make clean && make
sudo rmmod clevo_xsm_wmi
sudo insmod clevo-xsm-wmi.ko
\`\`\`

4. 验证是否检测到设备：
\`\`\`bash
dmesg | grep clevo
# 应该看到类似 "clevo_xsm_wmi: Model Clevo 你的型号 found" 的输出
\`\`\`

## 常见问题

### 1. 编译时报错 "Can't read private key"

这是 Ubuntu 系统的常见问题，模块未签名。解决方法：

\`\`\`bash
sudo install -m644 clevo-xsm-wmi.ko /lib/modules/$(uname -r)/extra/
sudo depmod
\`\`\`

### 2. 模块已安装但开机不自动加载

手动添加到模块加载列表：

\`\`\`bash
echo "clevo-xsm-wmi" | sudo tee /etc/modules-load.d/clevo-xsm-wmi.conf
\`\`\`

### 3. 模块加载成功但键盘背光无反应

检查是否正确识别了你的设备：

\`\`\`bash
sudo modprobe clevo-xsm-wmi
dmesg | grep clevo
\`\`\`

如果没有看到 "Model Clevo xxx found" 的输出，说明你的设备不在支持列表中，需要手动添加（参见上方"添加新设备支持"）。

### 4. 如何查看当前背光状态

\`\`\`bash
cat /sys/devices/platform/clevo_xsm_wmi/kb_state
cat /sys/devices/platform/clevo_xsm_wmi/kb_brightness
cat /sys/devices/platform/clevo_xsm_wmi/kb_color
cat /sys/devices/platform/clevo_xsm_wmi/kb_mode
\`\`\`

## 图形界面

本项目提供了一个基于 QT 的图形界面工具，位于 \`ui/\` 目录下。详细说明请参考 \`ui/README.md\`。

## 许可证

本项目采用 GNU General Public License v2.0 许可证。

## 致谢

- TUXEDO Computers GmbH - 原始 tuxedo-wmi 驱动
- 所有贡献者

## 相关链接

- [原始仓库](https://bitbucket.org/tuxedocomputers/clevo-xsm-wmi)
- [TUXEDO Computers](https://www.tuxedocomputers.com/)
