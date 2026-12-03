---
name: blender-unity-bip001-pipeline
description: >-
  Blender 4.5 + Unity 2022.3 试玩广告（Playable Ads）3D 资产实战生产 SOP：
  (1) 在 Blender 中基于 3ds Max Bip001 骨架进行角色换装并保持 100% Unity Generic 动画兼容，
  (2) 严格实例化的低多边形场景/道具 FBX 导出与纯色 GPU-Instanced Unity Standard 材质规范，
  (3) 实时 Blender MCP 安全操作规范。
  当创建/换装 Bip001 角色，或从 Blender 向 Unity 导出低模 FBX/Mat/TEX 资产时调用。
---

# Blender → Unity（`Bip001` 与试玩广告）3D 资产生产规范

## 1. 3ds Max `Bip001` 角色换装（Unity Generic 动画 100% 兼容）

当基于现有 3ds Max `Bip001` 蒙皮角色（`Body`）制作新角色（如精灵、NPC），并要求与原角色共用同一套 Unity Generic Animator Controller（`animationType: 2`、`avatarSetup: 0` / No Avatar）时，严格按以下步骤执行：

1. **用 `.copy()` 无损复制**：
   - 同时对骨架（`Bip001`）和网格（`Body`）执行 `.copy()` + `.data.copy()`，完整保留原有全部 27 个顶点组与精确顶点权重。
   - 清除复制骨架继承的 `animation_data`，编辑前将所有姿态骨骼重置为 Rest Pose。
2. **外科式移除旧服饰（保留内层身体权重）**：
   - 按顶点数排查 `Body` 上相互独立的松散网格岛（loose mesh islands），仅删除不需要的外部配件（帽子、翅膀、护目镜、耳朵、鞋子），完整保留内层头部与躯干/手臂/手掌/腿部网格岛。
3. **新服饰刚性权重分配**：
   - 帽子 / 帽檐 / 铃铛 / 尖耳 → `Bip001 Head`（权重 `1.0`）
   - 领口 / 围巾 → `Bip001 Spine1`（权重 `1.0`，尺寸严格包在肩胸斜面之外以防穿模）
   - 腰带 / 带扣 / 衣摆 → `Bip001 Spine`（权重 `1.0`，按躯干腰围实测边界外扩定位）
   - 左 / 右鞋 → `Bip001 L Foot` / `Bip001 R Foot`（权重 `1.0`）
4. **零误差对齐与局部空间烘焙**：
   - **严禁按 `bound_box` 中心对齐**（帽檐等凸出物会拉偏 Y 轴）。必须使用绑定到 `Bip001 L Hand` / `Bip001 R Hand` 的内层手部顶点世界质心，相对于 `Bip001 Pelvis` 进行对齐（容差 `0.0000m`）。
   - **将新网格顶点烘焙回原 `Body` 的精确局部坐标系**，确保 `location`、`rotation_euler`、`scale` 与 `matrix_parent_inverse` 与原 `Body` 逐位一致（避免播放根动画时角色脚部下陷）。
5. **3ds Max `Bip001` Generic 骨架专用 FBX 导出参数**：
   - 导出前临时将目标骨架对象名重命名为精确的 **`Bip001`**，使 Unity 骨骼路径（`Bip001/Bip001 Pelvis/...`）1:1 匹配。
   - **保留 `0.01` 厘米缩放**（切勿对 3ds Max Generic 骨架执行 `0.01 → 1.0` 应用缩放）：
     - `object_types={"ARMATURE", "MESH"}`
     - `apply_unit_scale=False`
     - `apply_scale_options="FBX_SCALE_NONE"`
     - `bake_space_transform=False`
     - `add_leaf_bones=False`
     - `axis_forward="-Z"`, `axis_up="Y"`
6. **交付前强制验收**：
   - **面法线朝外校验**：执行 `bmesh.ops.recalc_face_normals`，并对底部开口的自定义 `bmesh` 网格岛（如帽子、圆环）显式校验 `f.normal.dot(f.calc_center_median() - centroid) > 0`。
   - **并排实时动画联测**：将原主角 FBX 与新导出 FBX 同时重新导回 Blender，配合项目真实动画 FBX（如 `chaoshi@idle.fbx`）在空旷处并排挂载同一动作，并用 `look` 视觉核验落地高度、姿态一致且零拉扯变形。

---

## 2. 低多边形试玩广告场景与道具导出规范（Unity 2022.3 Built-in）

1. **严格 FBX 实例化（压缩试玩包体）**：
   - 所有重复出现的资产（地板木板、墙体、栅栏、地砖、路缘石、树木、树枝、装饰物、NPC、环境道具）必须在各实例间共享 **1 个 Mesh 数据块**。
   - **关键约束**：材质槽必须全部使用 **`DATA` 链接**（`slot.link = "DATA"`）。严禁在导出 FBX 时使用 `OBJECT` 链接材质槽——Blender FBX 导出器会把 `OBJECT` 链接实例拆分成多份重复的 Geometry 网格！
   - 导出 FBX 保持 `bake_space_transform=False`，确保 Unity 中保留 Geometry 实例化。
2. **纯色材质与锁定项目灯光**：
   - 仅使用干净的纯色 Principled BSDF 材质（禁止使用 Noise、程序化纹理或 AO 着色节点）。
   - **严禁修改已锁定的 Unity 项目灯光或环境光**；如需调整明暗观感，在 `.mat` 中微调 `_Color`、`_Glossiness` 或轻量 `_EmissionColor` 提亮暗部。
   - 直接生成 Unity Built-in Standard `.mat`（`serializedVersion: 8`、`m_EnableInstancingVariants: 1`）至 `MAT/`（或 `Mat/`）、贴图至 `TEX/`、模型至 `FBX/`（或 `fbx/`），保持目录职责清晰分离。**将生成的 PNG 贴图放入新建材质球并使材质球与主 PNG 同名**（如 `T_xxx.png` → `T_xxx.mat`），同时在 Unity 对应 `.fbx.meta` 的 `externalObjects` 中将该材质球直接赋予到导出的 FBX 文件上。
   - 固定平行光下的哑光亮雪材质保持 `_Glossiness: 0.05`、`_SpecularHighlights: 0`、`_GlossyReflections: 0` 与柔和冷蓝白底色（`#C8DCF0`）。
3. **干净地面与层级组织**：
   - 地面平面必须是单面 **4 顶点 / 2 三角面片**并带完整 `[0,0]–[1,1]` 平面 UV（禁止用压扁的 12 面立方体）。
   - 按关卡功能区挂在干净的 `Grp_*` 空物体根节点下（如 `Grp_05_Unlock_Reindeer_Station`）便于 Unity 一键做解锁动画；外围环境装饰独立打包导出为 `Outer_Decor_Pack.fbx`。
   - 旋转类机械道具（如圆锯片）需拆为独立子网格，原点严格对齐旋转中心轴（Blender `local Z` = Unity `local Y`），并为程序预留 `Seat_Anchor` / `Cargo_Anchor` 空物体挂点。

---

## 3. 实时 Blender MCP 安全操作规范

- **严禁在实时 Blender MCP 会话中调用 `bpy.ops.wm.read_factory_settings()`**——该操作会重置插件并断开 MCP 通信端口。清理场景请始终使用 `bpy.data.*.remove(...)` 删除对象/集合/网格。
- 调用任何 `bpy.ops.object.*` 操作前，务必先检查 `if bpy.context.mode != "OBJECT": bpy.ops.object.mode_set(mode="OBJECT")`。
- 查找着色器节点时始终按 `node.type`（如 `"BSDF_PRINCIPLED"`、`"BACKGROUND"`）匹配，不要按英文显示名查找（避免中文 Blender 界面下节点名称本地化导致报错）。
