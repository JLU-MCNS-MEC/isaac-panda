# 踩坑记录

（待填充——首轮 Lift 训练后开始记录）

---

## 已知注意事项（从 unitee-sim 继承）

1. **RTX 50 系必须禁用 multiGpu**：`--/renderer/multiGpu/enabled=false --/renderer/multiGpu/autoEnable=false`
2. **SB3 不可用**：stable-baselines3 2.9.0 要求 torch≥2.8，与 Isaac Sim 的 torch 2.7.0+cu128 冲突
3. **不要通过 import 验证 Isaac Sim 模块**：必须先创建 `SimulationApp`，再导入 Isaac Lab 模块
4. **headless 必须带 `export OMNI_KIT_ACCEPT_EULA=YES`**：否则卡在 EULA 交互提示上
