

### 一句话简介（可直接复制到 GitHub About）
- **中文版**：
  > 面向 Blender / Unity 低多边形 3D 资产的 Agent Skill：单材质色卡与自发光合批、零穿模低面数建模、场景无损替换及多余材质球清理规范。
- **英文版**：
  > An Agent Skill for batch-friendly low-poly 3D assets (Blender/Unity): single-material color & emission palette batching, zero-clipping low-poly modeling, lossless scene replacement, and safe unused material cleanup.
- **推荐 Topics 标签**：`blender` `unity` `low-poly` `draw-call-optimization` `agent-skill` `playable-ads`

### 仓库内容概览
这个仓库（https://github.com/yigenjiao/single-material-batching-asset）是一套面向移动端/试玩广告 3D 生产管线的 **Agent Skill**，包含 [SKILL.md](file:///d:/AI-AG-Blender/single-material-batching-asset/SKILL.md)（标准技能入口）、[single-material-batching-asset.md](file:///d:/AI-AG-Blender/single-material-batching-asset/single-material-batching-asset.md) 与 [README.md](file:///d:/AI-AG-Blender/single-material-batching-asset/README.md)，核心解决 4 类工程问题：

1. **单材质色卡与自发光合批**：把多纯色/多档自发光材质合并为单材质 + `64×64`/`128×128` 色卡与 `_EmissionMap`，适配 Unity Gamma/Linear 色彩空间并保持 GPU Instancing，带独立 UV 纹理的部件自动拆分保留。
2. **Blender 安全隔离导出**：内存中克隆重映射并自动剥离 `.001` 重名后缀、强制 `DATA` 材质槽链接，不破坏源 `.blend` 文件且避免 Unity 外部材质映射断链。
3. **低面数与零穿模**：通过 `BVHTree` 表面投射与交叠校验保证贴面装饰零穿模，并将移动端单道具面数控制在紧凑预算内。
4. **Unity 无损替换与材质清理**：通过同名 Mesh（`fileIdsGeneration: 2`）与 `.meta` 映射无损替换场景网格（100% 保留既有 Transform），并基于全链路传递引用图安全清理孤立材质球。
