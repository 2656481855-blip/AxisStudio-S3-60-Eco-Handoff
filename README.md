# AxisStudio · 原机调试交接

**[下载交接附件](https://github.com/2656481855-blip/AxisStudio-S3-60-Eco-Handoff/releases/tag/handoff-20261230)　·　[安装与验收顺序](HANDOFF.md)　·　[依赖命令](SETUP.md)　·　[附件 SHA-256](HANDOFF-SHA256SUMS.txt)**

当前源码基线为 `484dfb446449fcf6f080279c6c7e34ea49b3553e`。本仓库公开可读，克隆源码和下载附件无需登录。附件包含原工位的标定及现场素材，日期按原机文件记录。项目暂未添加统一开源许可证，第三方组件和资料保留各自的许可条件。

## 先拿这两份附件

在新电脑的工作目录下载 **AxisStudio.station.zip** 和 **AxisStudio-weights.zip**。把本仓库克隆在同一目录中，目录结构如下。

~~~text
D:\Robot\
    AxisStudio.station.zip
    AxisStudio-weights.zip
    AxisStudio-S3-60-Eco\
        HANDOFF.md
        SETUP.md
        SpeedJog\
~~~

在空目录中运行以下 PowerShell 命令即可匿名下载。完整附件列表见下文。

~~~powershell
$ErrorActionPreference = 'Stop'
$repo = 'https://github.com/2656481855-blip/AxisStudio-S3-60-Eco-Handoff'
git clone "$repo.git" AxisStudio-S3-60-Eco
if ($LASTEXITCODE) { throw '克隆失败' }
foreach ($name in 'AxisStudio.station.zip','AxisStudio-weights.zip') {
    curl.exe -fL --retry 3 -o "$name" "$repo/releases/download/handoff-20261230/$name"
    if ($LASTEXITCODE) { throw "下载失败 $name" }
}
Set-Location AxisStudio-S3-60-Eco
~~~

从 [HANDOFF.md](HANDOFF.md) 第二节的 `wsl.exe -l -v` 开始，跳过重复克隆。校验下载的附件后，先离线检查，再按手册安装 Windows 与 WSL 环境，恢复工位，最后只读核对原工控机。不要将 12 月 28 日的历史代码、标定或二进制覆盖当前版本。没有现场确认前，请勿上电、操作夹爪、执行轨迹或一键补拍。

## 交接时的真实状态

| 项目 | 记录 |
| --- | --- |
| 现场工具 | 夹爪5  12/29，法兰系 XYZ 为 −8.378、13.803、231.535 mm。工位快照中未单独设置最大开口，兼容值 46 mm。接手后先核对实际净距和 TCP |
| 开合 | 本次重装后已在网页后端反向映射，操作意图与 IPC 命令相反。不要再在前端或 IPC 端二次调换。改装后还需现场验证 |
| 标定 | 相机12/29，30 组样本，记录的拟合 RMS 约 1.90 mm。该值不能用作实际抓取精度。已编译的关节补偿须与本地程序及远端版本配套 |
| 当前软件 | GraspNet 和 HGGD 共用所应用工具的最大净开口。支持单、双、三视角、配准、掩膜合并、候选与轨迹预览。多视角换位单独约束关节转动，手动模式不继承此约束 |
| 验证范围 | 干净源码副本通过 144 项 Python 离线检查及视觉、TCP 界面检查。已演练 242 个工位文件恢复。五个程序重新构建与旧机本地版本哈希相同。没有在新电脑或实机上验证 |
| 待核实 | 实物夹爪相对预览有过 XY 偏差。先检查 TCP、夹爪对称性及标定，再用同一目标比较单视角和配准结果。旧版独立 test_grasp_worker 中仍有 13 项历史 TCP/模型不匹配，不属于当前双模型的回归入口 |
| 另行交接 | 不含 SSH 密钥、密码、操作系统、虚拟环境和浏览器用户目录。浏览器内其他工具、TCP 草稿、点位及程序按 HANDOFF 第一节导出。工控机实时状态和远端程序哈希在现场重新读取 |

## 附件目录

| 附件 | 用途 |
| --- | --- |
| AxisStudio.station.zip | 当前生效 TCP、相机库及标定图、关节补偿清单、三个配套程序。用 station_transfer.py 恢复 |
| AxisStudio-weights.zip | SAM 2.1 Small、GraspNet、HGGD 三套权重，解压到仓库根目录 |
| AxisStudio.bundle | 可替代联网克隆，含截至 484dfb4 的完整 main 历史 |
| Station-support.zip | 旧机本地控制器和启动读取程序备份、通信脚本、标定分析及离线复盘文件，仅供比对。此包不要解压进运行目录 |
| C50-extra.zip | 补充 A3 换挡座、A05 与 C04 套筒、拓竹排版和受力分析文件。切片前核对材料与机型 |
| Multiview-current.zip | 原机当前保存的完整多视角实验组，与旧归档部分重复。实验回放用每组自己的标定 |
| Captures-extra.zip | 旧归档之后新增或大小变化的单次采集，按相对路径与原始帧包对照 |
| Archive-docs-CAD.zip | 12 月 28 日项目导航、开题文档、装配体、零件、采购清单、试制说明及归档索引 |
| Archive-source.zip | 12 月 28 日源码与部署参考，当前版本以本仓库为准 |
| Archive-models.zip | 旧归档的模型文件，恢复历史导航时用，无需和当前权重重复安装 |
| Archive-experiments.zip | 旧标定、标定板、离线验证和多视角拍摄组 |
| Archive-single.zip | 旧归档内的“历史单次采集.zip”，需再解压一层查看 RGB、深度和掩膜 |
| Archive-media.zip | 展示视频、现场照片和界面配图 |

如要完整浏览历史材料，将六个 Archive- 开头的附件解压到同一个空文件夹，再打开 00_项目导航.html。建议将额外实验资料和机械资料分别解压到独立目录。文件名带有 slice 的拓竹文件以及旧版本二进制只供核对，勿直接下发。

校验方法如下。在本仓库根目录运行，按需修改附件目录。

~~~powershell
$downloads = '..'
Get-Content .\HANDOFF-SHA256SUMS.txt | ForEach-Object {
    $hash, $name = $_ -split '  ', 2
    $f = Join-Path $downloads $name
    if (Test-Path -LiteralPath $f) {
        if ((Get-FileHash -LiteralPath $f).Hash -ne $hash) { throw "校验失败 $name" }
        Write-Output "OK $name"
    }
}
~~~

---

## 工程说明

**更换上位机请先读 [换机交接指南](HANDOFF.md)**。同一台工控机继续使用时，需迁移旧机的关节补偿、规划程序、相机库与当前工具。仅克隆仓库无法恢复工位状态。

适用于末端安装 D435i 的 S3-60 Eco。仓库提供 Windows 工作台、视觉抓取、运动规划和 SpeedJog 工控机源码。详见 [安装和验证](SETUP.md) 和 [模型权重](https://github.com/2656481855-blip/AxisStudio-S3-60-Eco/releases/tag/v1.0.0-curobo)。

| 目录 | 作用 |
| --- | --- |
| [SpeedJog/web](SpeedJog/web) | 浏览器工作台、实机示教、点位库、TCP 工具、MoveJ / MoveL / MoveC 编程、速度倍率和受管电源接口 |
| [SpeedJog/vision](SpeedJog/vision) | RGB-D 同步冻结、SAM 2.1 选物和合并、GraspNet / HGGD 切换、点云、热力图、接近与返回 |
| [cuRobo](cuRobo) | 独立 GPU 进程，规划预抓取和返回的关节路径。MoveIt 2 负责逆解、直线接近和场景检查 |
| [AxisJog](AxisJog)、[SpeedJog/controller](SpeedJog/controller) | 实时运动、EtherCAT、夹爪与电源、原始 STL 碰撞校验 |
| [AxisStudio](AxisStudio)、[Heatmap-grasp-reference](Heatmap-grasp-reference) | 3D 资源、参考抓取算法、机器人模型和标定配置 |

抓姿搜索保留原始抓姿，比较 180° 等效方向和不同倾角，按六轴加权代价选解。深度优化只沿夹爪自身 Z 轴平移。实机运动仍需通过控制器校验。

## 先做离线检查

在 Windows PowerShell 执行。下面的命令从公开源码仓库匿名克隆。下面的测试使用本地样例，不启动相机或控制器。

```powershell
git clone https://github.com/2656481855-blip/AxisStudio-S3-60-Eco.git
Set-Location AxisStudio-S3-60-Eco
# 使用 Python 3.11 和 Node.js，环境单独放在当前目录
py -3.11 -m venv .venv-check
.\.venv-check\Scripts\python.exe -m pip install numpy opencv-python pyyaml scipy
.\.venv-check\Scripts\python.exe -B -X utf8 tools\check_offline.py
```

## 复用边界

- [历史工具示例](examples/active_tcp.json) 仅演示文件格式。TCP 工具库支持为各工具保存最大净开口。应用后两种模型共用该参数，旧记录缺省 46 mm。当前 C50 安装使用反向开合映射，迁移后需核对实际方向与开口。
- 支持相机库、手眼与关节联合标定、单视角和多视角采集、自动配准、融合及选物。已有现场补偿时不要用通用构建覆盖本地规划程序。控制器中的数值范围不能作为真实机械限位，详见 [换机验收](HANDOFF.md)。
- 工程包含本设备的静态配置和测试数值。浏览器点位、个人账号凭据、SSH 私钥、相机画面、运行日志、缓存和虚拟环境均未随仓库分发。请在目标机重新建立登录和标定。
- 本次发布只做离线验证。未向工控机安装、上电、执行抓取或试动。不要把网页停止按钮当作实体急停。

## 来源

抓取参考 [Heatmap-grasp d746a4e](https://github.com/ldy2310399435/Heatmap-grasp/tree/d746a4e7121e07c4361901240543d968248813e6)。第三方组件包括 [SAM 2](https://github.com/facebookresearch/sam2)、[HGGD](https://github.com/THU-VCLab/HGGD/tree/69580ffefc70247e982f08f3d80d619561919b5e)、[GraspNet](https://github.com/graspnet/graspnet-baseline)、[cuRobo](https://github.com/NVlabs/curobo/tree/v0.9.0)、FCL、libccd、Eigen 和设备 SDK。依赖、模型、权重保留各自授权条件，分发前请核对许可。
