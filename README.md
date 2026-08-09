# unitee-arm

Franka Emika Panda 机械臂操作仿真。在 Isaac Lab 中训练 RL 策略完成抓取、搬运、组装等操作任务。

硬件：RTX 5090（Blackwell / sm_120）· Ubuntu 24.04 · Isaac Sim 5.1.0 · Isaac Lab 2.3.2

---

## 与 unitee-sim 的关系

本工程与 [unitee-sim](https://github.com/qiaoxu123/unitee-sim)（Go2 四足）共享同一套 Isaac Lab 环境：

```bash
conda activate env_isaaclab        # 共用环境，不需要重新安装
```

两个工程结构平行，评测脚本和工具模式保持一致。

---

## 机器人平台

**Franka Emika Panda** — 7 自由度机械臂，Isaac Lab 原生支持，社区最广泛的操作任务基准。

| 参数 | 值 |
|------|-----|
| 自由度 | 7（臂）+ 2（夹爪） |
| 负载 | 3 kg |
| 工作半径 | 855 mm |
| 位控频率 | 1 kHz |
| Isaac Lab 配置 | `FRANKA_PANDA_CFG` |

## 任务路线图

按难度递增：

| 阶段 | 任务 | Isaac Lab 模板 | 对标 Go2 阶段 |
|------|------|---------------|-------------|
| 1 | **Lift** — 抓起桌面物体 | `manipulation/lift` | 平地行走 |
| 2 | **Reach** — 末端到达指定位置 | `manipulation/reach` | 速度跟踪 |
| 3 | **Stack** — 叠放方块 | `manipulation/stack` | 越障 |
| 4 | **Cabinet** — 开关柜门 | `manipulation/cabinet` | 爬台阶 |
| 5 | **Pick & Place** — 完整抓放管线 | `manipulation/pick_place` | SCAN-Planner |

其中 Lift 是最简单的入门任务（类似 Go2 平地行走），也是 Isaac Lab 操作任务的基准。

---

## 环境搭建

环境已在 unitee-sim 搭建完成，本工程直接复用：

```bash
conda activate env_isaaclab
export OMNI_KIT_ACCEPT_EULA=YES
KIT="--/renderer/multiGpu/enabled=false --/renderer/multiGpu/autoEnable=false"
```

验证：

```bash
python -c "from isaaclab_assets.robots.franka import FRANKA_PANDA_CFG; print('Franka OK')"
```

---

## 目录结构

```
├── README.md
├── docs/
│   ├── SETUP.md              环境搭建（引用 unitee-sim 共用环境）
│   ├── BENCHMARK.md           操作任务标准测试基准
│   ├── PROGRESS.md            进度记录
│   └── FINDINGS.md            踩坑记录
├── patches/
│   └── isaaclab/              自定义配置、评测脚本
├── logs/                      训练日志和 checkpoint（.gitignore）
└── .gitignore
```

## 快速开始

```bash
conda activate env_isaaclab
export OMNI_KIT_ACCEPT_EULA=YES

# 训练 Lift 任务（Franka Panda 抓取桌面物体）
cd ~/Workspace/IsaacLab
python source/isaaclab_tasks/isaaclab_tasks/manager_based/manipulation/lift/run.py \
  --task Isaac-Lift-Franka-IK-Rel --headless --num_envs 4096 \
  --kit_args "--/renderer/multiGpu/enabled=false --/renderer/multiGpu/autoEnable=false"
```
