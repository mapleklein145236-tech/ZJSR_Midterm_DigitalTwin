# 数字孪生校园绿能监测系统

> 浙江树人学院 · 数字媒体技术专业 · 期末作品

以"未来派数据塔"为核心地标的智慧校园数字孪生可视化系统。集成 **250m 半径复杂地台**、**35m 核心监测塔**、**40 栋分区教学楼群**、**3200+ 棵茂密植被**、**智慧路灯 SpotLight 系统**、**30 秒四阶段天气循环**及多项 **AIGC 电影级特效**。

---

## 核心技术

| 技术 | 说明 |
|------|------|
| **Three.js r160** | WebGL 3D 渲染引擎，ES Module 加载 |
| **AIGC 程序化生成** | Canvas 程序化纹理 + 过程化植被/建筑布局 |
| **InstancedMesh** | 建筑/树木/路灯/云层 GPU 实例化渲染 |
| **Bloom 后处理** | EffectComposer + UnrealBloomPass 辉光特效 |
| **物理模拟照明** | SpotLight 锥形光束 + PCFSoftShadowMap + ACES 色调映射 |
| **Hunyuan3D** | 腾讯混元 3D 生成核心绿能监测塔 `.glb` 模型 |

---

## 场景规模

| 指标 | 数值 |
|------|------|
| 地台半径 | 250 米 |
| 核心塔高度 | ~35 米（自动缩放居中） |
| 教学楼 | 40 栋（InstancedMesh，4 功能区） |
| 道路 | 10 条（2 主 + 4 次 + 4 支） |
| 树木 | 3200+ 棵（InstancedMesh × 2：树干 + 树冠） |
| 路灯 | ~100 盏（InstancedMesh × 4 + SpotLight 阵列） |
| 云层 | 50 片（InstancedMesh 动态漂移） |
| 能源光球 | 80 个（InstancedMesh 轨道汇聚） |
| GPU 实例总数 | ~7000 |

---

## 功能模块

### 场景对象
| 模块 | 实现方式 |
|------|----------|
| 复杂地台 | CylinderGeometry r=250 + Canvas 程序化纹理（网格线 + 蓝紫发光灯条 + 中心十字高亮） |
| 道路系统 | 多纵多横：2 主干道(10m) + 4 次级(6m) + 4 支路(4m) + 中心环岛 |
| 核心模型 | `models/core.glb` 绝对居中，自动缩放至 35m，Emissive 发光增强 |
| 教学楼群 | InstancedMesh × 40 栋，4 功能区（科技区/人文区/图书馆/科研区），电子窗格纹理 + 屋顶盖 + 入场动画 |
| 植被系统 | InstancedMesh × 3200+ 棵，道路两侧密集排列 + 空地随机填充 |
| 智慧路灯 | InstancedMesh × 4（灯杆/灯头/灯罩外/灯罩内）+ SpotLight 锥形光束 + 地面 Target |

### AIGC 特效
| 特效 | 实现方式 |
|------|----------|
| 动态天气循环 | 30 秒四阶段循环：晴天 → 多云 → 雨天 → 黑夜，Smoothstep 插值 |
| 云层漂移 | 50 片软边缘云 InstancedMesh，100–150m 高空，沿 X 轴循环漂移 + 正弦浮动 |
| 能源汇聚流光 | 4 条十字主干道发光导轨 + 80 个 InstancedMesh 光球向核心塔汇聚 |
| 环境微尘 | 400 个淡蓝粒子 AdditiveBlending 漂浮 |
| 浮动指示器 | 塔顶双光环（外圈 + 内圈反向旋转），夜间增亮 |
| 降雨粒子 | 2000 个 PointsMaterial 粒子，雨天激活，垂直下落循环 |
| 建筑悬停高亮 | Raycaster 检测 + InstancedMesh 实例颜色切换 |

### 光照系统
| 光源 | 说明 |
|------|------|
| HemisphereLight | 冷色调基底 (0x112244 / 0x110022) |
| DirectionalLight (Sun) | 暖橘色主光 (0xff8c42)，4096 阴影贴图，绕场景旋转 |
| AmbientLight | 低强度环境光 (0x111122) |
| DirectionalLight (Moon) | 夜景补光 (0x334488)，夜间激活 |
| SpotLight × ~100 | 路灯锥形光束，夜间自动点亮 |

---

## 操作指南

### 启动方式
```bash
cd DigitalTwin_Final
python -m http.server 8080
# 浏览器访问 http://localhost:8080
```

### 视角切换
| 视角 | 按钮 | 快捷键 | 说明 |
|------|------|--------|------|
| 全局视角 | 左下 "全局视角" | `1` | 高空俯视全景，一览校园全貌 |
| 设备巡检 | 左下 "设备巡检" | `2` | 近景审视核心监测塔，查看设备状态 |

### 图层控制
| 功能 | 按钮 | 快捷键 | 说明 |
|------|------|--------|------|
| 植被开关 | 左下 "植被开关" | `V` | 一键显示/隐藏 3200+ 棵树木 |
| 昼夜锁定 | 左下 "昼夜锁定" | `N` | 锁定当前天气阶段，暂停 30 秒循环 |

### 交互操作
| 操作 | 方式 |
|------|------|
| 旋转/缩放/平移 | 鼠标左键拖拽 / 滚轮 / 右键拖拽 |
| 查看数据塔面板 | 点击中心核心模型 |
| 查看教学楼信息 | 点击任意建筑（3 秒自动消失） |
| 关闭面板 | `ESC` / 点击面板 × 按钮 |

---

## 技术架构

```
index.html (单文件应用)
├── CSS — Glassmorphism 全息面板 + 玻璃质感控制按钮 + 响应式布局
├── Three.js r160 (ES Module / CDN)
│   ├── WebGLRenderer（抗锯齿 + PCFSoftShadowMap + ACES 色调映射）
│   ├── EffectComposer + RenderPass + UnrealBloomPass（Bloom 后处理）
│   ├── OrbitControls（阻尼轨道控制，5–200m）
│   ├── GLTFLoader + LoadingManager（模型加载 + 进度追踪）
│   ├── InstancedMesh × 10+（建筑/树冠/树干/屋顶盖/灯杆/灯头/灯罩/云层/光球）
│   ├── SpotLight × ~100（物理模拟锥形光束 + 地面 Target）
│   ├── Raycaster（核心塔 / 教学楼区分 + 悬停高亮）
│   └── Canvas Procedural Texture（地台/窗格/云层）
├── 场景对象 (initObjects)
│   ├── initGround — 250m 圆柱地台 + 程序化发光网格
│   ├── initRoads — 10 条道路 + 中心环岛
│   ├── loadCoreModel — GLB 核心塔自动缩放居中
│   ├── initBuildings — 40 栋教学楼 InstancedMesh + 屋顶盖
│   ├── initVegetation — 3200+ 树木 InstancedMesh
│   ├── initClouds — 50 片云 InstancedMesh 动态漂移
│   ├── initEnergyRails — 4 轨道 + 80 光球 InstancedMesh 汇聚
│   ├── initStreetLamps — ~100 盏路灯 InstancedMesh + SpotLight
│   ├── initDustParticles — 400 环境微尘粒子
│   ├── initIndicatorRings — 塔顶双光环浮动指示器
│   └── initRainSystem — 2000 降雨粒子
├── 动画系统 (animate)
│   ├── updateWeather — 四阶段天气循环 + 光照/Bloom/雾联动
│   ├── updateClouds — InstancedMesh 矩阵更新
│   ├── updateRain — 粒子位置循环
│   ├── updateEntryAnim — easeOutExpo 建筑入场
│   ├── updateEnergyFlow — 光球轨道流动 + 颜色渐变
│   ├── updateDust — 正弦漂浮运动
│   └── updateIndicatorRings — 旋转 + 呼吸浮动
└── UI 系统 (initUI)
    ├── 全息数据面板（6 组动态数据 + 2 条柱状图）
    ├── 相机补间（easeInOutCubic）
    ├── 建筑悬停高亮（实例颜色切换）
    └── 键盘快捷键
```

---

## AI 工具链

| 工具 | 用途 |
|------|------|
| **Hunyuan3D**（腾讯混元 3D） | 生成核心绿能监测塔 `.glb` 三维模型 |
| **Claude Code**（Anthropic） | 程序化场景搭建、特效系统、交互逻辑、代码重构优化 |

---

## 项目声明

本项目为浙江树人学院数字媒体技术专业期末作业，仅供学习交流使用。
