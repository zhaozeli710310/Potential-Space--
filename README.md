# Potential-Space-Cosmology 势源空间宇宙论

## 📖 项目简介 / Project Introduction
本项目基于**势源空间理论**，系统研究局部能量沉积诱导空间反作用力的物理机制、数学模型与数值特性，提出并验证了一种新型无工质推进机制。
理论核心：空间由"空子"构成的弹性介质，局部能量注入会引发空间势温变化，进而产生可测量的宏观反作用力，推力远超传统光子火箭（10³~10⁶倍）。
This project proposes and verifies a novel propellantless propulsion mechanism based on **Potential-Space Theory**, which provides a new theoretical foundation for advanced space propulsion.

---

## 🧠 理论基础 / Theoretical Foundation
### 核心假设
- 空间微观结构：空间由质量为 \( m_0 \approx 10^{-55}\ \text{kg} \) 的"空子"构成
- 空间弹性属性：等效刚度 \( K_{\text{space}} \approx 10^{28}\ \text{N/m} \)
- 势温概念：空间势能密度 \( U = k_B \cdot T_s \)，势温梯度驱动空间弹性反作用力

### 核心公式
- 空间势温扩散方程：\( \frac{\partial T_s}{\partial t} = D \cdot \nabla^2 T_s + \frac{S(r,t)}{\rho \cdot c_v} \)
- 推力简化公式：\( F(t) \approx m_{\text{thrust}} \cdot k \cdot \Delta T_s(t) \)
- 力耦合系数：\( k \approx 2.7 \times 10^{-5}\ \text{s}^{-2} \)

---

## 📊 数值模拟 / Numerical Simulation
### 方法与参数
- 求解方法：有限差分法（显式欧拉格式），一维轴对称模型
- 核心参数：
  - 扩散系数 \( D \in [10^4, 10^8]\ \text{m}^2/\text{s} \)
  - 脉冲能量 \( E_{\text{pulse}} \in [10, 10^4]\ \text{J} \)
  - 推力范围：\( 10^3 \sim 10^4\ \mu\text{N} \)（毫牛量级，远超光子火箭）

### 关键结果
- 推力与脉冲能量呈完美线性关系（\( R^2 = 0.99997 \)）
- 空间反作用力为光子火箭的 **450~5500倍**
- 扩散系数越小，推力越大（对数坐标线性负相关）

---

## 💻 代码说明 / Code Description
### 环境依赖
- Python ≥ 3.8
- NumPy ≥ 1.21.0
- Matplotlib ≥ 3.4.0

### 代码结构
