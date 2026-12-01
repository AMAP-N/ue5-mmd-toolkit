![ue5-mmd-toolkit](docs/images/ue5-mmd-toolkit.png)

[![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.8%20%7C%205.9-0E1128?logo=unrealengine)](https://www.unrealengine.com/)
[![License](https://img.shields.io/github/license/AMAP-N/ue5-mmd-toolkit)](https://github.com/AMAP-N/ue5-mmd-toolkit/blob/main/LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)](#)

### 官方网站: [amap.hatoghx.com](https://amap.hatoghx.com)

[日本語](README_ja.md)  |  [English](README.md)  |  [中文](README_zh.md)  |  [한국어](README_ko.md)

## 概述
ue5-mmd-toolkit 是一款在 Unreal Engine 5 中处理 MMD 格式 PMX/VMD 的插件。

PMX 导入会生成骨骼网格体、骨架、动画蓝图、材质实例等。
本插件也是一套扩展工具，用于在 Unreal Engine 中将 PMX 运用到更高级的工作流程中。
Unreal Engine 作为实时引擎备受关注：在影像制作中以渲染器见长，在游戏中以图形表现见长，并支持 MCP、MetaHuman Mocap 以及从 DCC 工具迁移资产等。本项目的目标是建立能够向这两个方向扩展的功能。

![ue5-mmd-toolkit](docs/images/thumbnail2.png)
model: Sour暄 / [rendered demo](https://youtu.be/5gckcH_7DNo)

> [!NOTE]
>- 由于 UE 更偏向渲染器，导出功能的实现优先级较低。
>- 资产的深度编辑更适合在 DCC 工具中进行，因此本插件并不打算独自完成全部流程。（对 UE 所需流程的支持见概述。）
>- 材质支持以半写实到照片级写实为主。（卡通渲染和赛璐璐风格在 UE 中渲染的优势不大。）


## 运行要求
### 系统
- 启动器版 Unreal Engine 5.8.x 或 5.9.x
- Windows 11 64 位

以下环境无法使用：

- UE ≤ 5.7
- 从 GitHub 源码构建的引擎、工作室自定义构建等启动器版以外的引擎

### 插件
- 必需（引擎自带，需启用）
  - IK Rig
  - Control Rig
  - Compute Framework
  - Deformer Graph
- 可选
  - VRM4U（不随附，请另行安装。使用 VRM4U 材质类型时需要）


## 特点
※一般的 PMX/VMD 导入方法：主要指通过 DCC 工具转换为 FBX 的方式。

| 项目 | ue5-mmd-toolkit | 与一般方法的区别・补充 |
|---|---|---|
| 顶点变形 | 通过 Deformer Graph 的 GPU SDEF/QDEF 混合来保留并自动修复 | UE 标准不支持 SDEF，因此经 FBX 转换时通常会丢失 SDEF 信息，导致含有 SDEF 顶点的网格破损 |
| 骨骼约束 | 付与（父子）旋转・移动、轴限制、IK 链由专用 AnimGraph 节点“PMX Bone Solver”在不烘焙的情况下求解 | 多数方法只能还原烘焙动画时的外观，之后替换的动作不会跟随约束 |
| 变形 | 顶点 V／骨骼 B／材质 M／组 G 变形由 AnimGraph 节点“PMX Morph”作为变形曲线进行计算（带循环引用检测） | 组变形的权重分配和骨骼变形的叠加往往需要单独实现 |
| 绑定生成 | 一步生成 IK Rig 以及带手指・表情控制的 Control Rig | 通常只能得到骨架，IK Rig／Control Rig 需要手动搭建 |
| 物理 | 通过 Bullet Physics 解析刚体／关节，并直接写入动画蓝图的 RigidBody 节点（可在编辑器中点击选择刚体进行调试） | 头发、裙子等摆动物理往往需要手动创建物理资产等 |
| 摄像机 | 以摄像机 Actor／轨道的形式导入 Sequencer，可指定镜头切换类型 | 能处理摄像机动作的导入器很少。移植并改良了 noname0310 的 MmdCameraImporter，已修复焦点偏移等问题 |

## 功能
### 已实现
- PMX 模型导入（生成 SkeletalMesh、材质类型、白色纹理替代）
- 还原 PMX 骨骼约束（付与旋转・移动、轴限制、IK 链／链接）— AnimGraph 节点“PMX Bone Solver”
- 物理（刚体・关节）导入（Bullet Physics 转换、写入 AnimBlueprint 的 RigidBody 节点、编辑器中的调试显示）
- 还原 PMX 变形（顶点／骨骼／材质／组变形）— AnimGraph 节点“PMX Morph”
- BDEF/SDEF/QDEF 导入与顶点变形计算
- 生成 IK Rig（全身 IK）
- 生成 Control Rig（FK 控制、表情变形的面部控制面板等）
- VMD 动作导入（可选择帧率）
- VMD 摄像机导入（向 Sequencer 添加摄像机 Actor／轨道，指定镜头切换类型）
- 工具窗口和导入设置支持日语・英语・简体中文显示（跟随编辑器语言）

## 安装与使用方法
1. 准备 Unreal Engine 5.8 或 5.9（Win64）的项目。
2. 从 [Releases](https://github.com/AMAP-N/ue5-mmd-toolkit/releases) 下载与所用引擎对应的包（UE 5.8：`UMT_5-8_<版本>.zip`，UE 5.9：`UMT_5-9_<版本>.zip`）并解压。
3. 在“插件”窗口中确认以下插件已启用：IK Rig / Control Rig / Compute Framework / Deformer Graph
4. （可选）如需使用 VRM4U 材质类型，请另行将 VRM4U 安装到项目的 `Plugins` 文件夹中。
5. 将 `Plugins/ue5-mmd-toolkit` 文件夹放入项目的 `Plugins` 文件夹中。
> [!TIP]
> 最终的目录结构应如下所示。（包含可选部分时）
> ```text
> YourProject/                       (项目根目录)
> ├─ YourProject.uproject
> └─ Plugins/
>   ├─ ue5-mmd-toolkit/            (本插件)
>   │  └─ ue5-mmd-toolkit.uplugin  (保持 Plugins 下的原样)
>   └─ VRM4U/                      (可选)
>      └─ VRM4U.uplugin            (保持 Plugins 下的原样)
>```
6. 启动项目。
7. 将 PMX/VMD 拖放到内容浏览器中导入。
8. 根据需要，从“ue5-mmd-toolkit”菜单进行追加导入。
9. 摄像机 VMD 请点击 Sequencer 中的 VMD 图标导入。


> [!NOTE]
> MetaHuman Mocap 和 PMX 2.1 测试功能已从本插件中移除，改由 AMAP-Studio 提供：https://amap.hatoghx.com/items/amap-studio

## 免责声明
本插件与 Epic Games、Unreal Engine、MikuMikuDance 及其他相关企业・团体没有任何关系。
对于因使用本插件而产生的任何损失（包括但不限于项目・数据损坏、与导入的模型或动作相关的权利问题），作者概不负责。

导入的 PMX / VMD / 视频数据的著作权及使用条款，请由使用者自行确认并遵守。
本软件按“现状”（AS IS）提供，不作任何明示或暗示的保证。


## 许可证
MIT License

其他许可证信息请查看 [THIRD_PARTY_NOTICES](LICENSES/THIRD_PARTY_NOTICES.md)。


## 支持・联系
如有疑问或问题，请在本仓库提交 Issue，或直接联系作者。

AMAP-N X [@Kapelz_](https://x.com/Kapelz_)
AMAP-N Discord [Kapelz](https://discord.gg/uUxUgzHRxs)
