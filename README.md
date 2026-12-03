# single-material-batching-asset & Blender-Unity 3D Skills

面向移动端 / 试玩广告（Playable Ads）Blender + Unity 低多边形 3D 生产管线的 **Agent Skill** 仓库。

### 仓库内容概览

#### 1. `single-material-batching-asset`（[SKILL.md](./SKILL.md) / [single-material-batching-asset.md](./single-material-batching-asset.md)）
核心解决 4 类工程问题：
1. **单材质色卡与自发光合批**：把多纯色/多档自发光材质合并为单材质 + `64×64`/`128×128` 色卡与 `_EmissionMap`，适配 Unity Gamma/Linear 色彩空间并保持 GPU Instancing，带独立 UV 纹理的部件自动拆分保留。
2. **Blender 安全隔离导出**：内存中克隆重映射并自动剥离 `.001` 重名后缀、强制 `DATA` 材质槽链接，不破坏源 `.blend` 文件且避免 Unity 外部材质映射断链。
3. **低面数与零穿模**：通过 `BVHTree` 表面投射与交叠校验保证贴面装饰零穿模，并将移动端单道具面数控制在紧凑预算内。
4. **Unity 无损替换与材质清理**：通过同名 Mesh（`fileIdsGeneration: 2`）与 `.meta` 映射无损替换场景网格（100% 保留既有 Transform），并基于全链路传递引用图安全清理孤立材质球。

#### 2. `blender-unity-bip001-pipeline`（[blender-unity-bip001-pipeline/SKILL.md](./blender-unity-bip001-pipeline/SKILL.md)）
面向 Blender 4.5 + Unity 2022.3 试玩广告的建模与换装生产 SOP：
1. **3ds Max `Bip001` 角色换装**：无损复制 27 个顶点组与权重、外科式替换服饰并按手部/骨盆质心零误差对齐、烘焙局部坐标并保留 `0.01` 厘米缩放导出，100% 兼容 Unity Generic 动画。
2. **低模场景与道具实例化规范**：强制 `DATA` 链接材质槽与 `bake_space_transform=False` 保持 FBX 实例化，纯色 GPU-Instanced Standard 材质且不改动锁定项目灯光，4 顶点单面地面与 `Grp_*` 功能区分组。
3. **实时 Blender MCP 安全操作**：严禁调用 `read_factory_settings()`、操作前切换 `OBJECT` 模式、按 `node.type` 查找着色器节点兼容中文界面。

### 安装为全局技能
将对应技能文件夹复制到 `~/.gemini/config/skills/<skill-name>/`（确保包含 `SKILL.md`）即可在后续对话中自动发现并启用。
