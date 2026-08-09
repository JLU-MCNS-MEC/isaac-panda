# 环境搭建

本工程与 `unitee-sim`（Go2 四足仿真）共享同一套 conda 环境。以下为快速引用，完整踩坑记录见 [unitee-sim/docs/SETUP.md](../unitee-sim/docs/SETUP.md)。

## 前提

已安装：Miniconda → Isaac Sim 5.1 + Isaac Lab 2.3.2，conda 环境名为 `env_isaaclab`。

```bash
conda activate env_isaaclab
export OMNI_KIT_ACCEPT_EULA=YES
```

## 验证机械臂可用

```bash
conda activate env_isaaclab
python -c "
from isaaclab_assets.robots.franka import FRANKA_PANDA_CFG
print(f'Franka Panda: {FRANKA_PANDA_CFG.spawn.usd_path}')
"
```

## Isaac Lab 操作任务列表

```bash
ls ~/Workspace/IsaacLab/source/isaaclab_tasks/isaaclab_tasks/manager_based/manipulation/
# cabinet/  deploy/  dexsuite/  inhand/  lift/  pick_place/  place/  reach/  stack/
```

## 训练命令模板

```bash
conda activate env_isaaclab
export OMNI_KIT_ACCEPT_EULA=YES
KIT="--/renderer/multiGpu/enabled=false --/renderer/multiGpu/autoEnable=false"

cd ~/Workspace/IsaacLab

# Lift（最简单入门任务）
python source/isaaclab_tasks/isaaclab_tasks/manager_based/manipulation/lift/run.py \
  --task Isaac-Lift-Franka-IK-Rel --headless --num_envs 4096 \
  --kit_args "$KIT"

# Reach（末端位置跟踪）
python source/isaaclab_tasks/isaaclab_tasks/manager_based/manipulation/reach/run.py \
  --task Isaac-Reach-Franka-IK-Rel --headless --num_envs 4096 \
  --kit_args "$KIT"
```

> **RTX 50 系必读**：`multiGpu/enabled=false` 和 `multiGpu/autoEnable=false` 不能省，详见 unitee-sim 的踩坑记录。
