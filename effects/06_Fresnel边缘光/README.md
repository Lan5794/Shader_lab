# 原理

表面越侧对视线，反射越强。用 1 − dot(N, V) 算出掠射程度，再用 pow 控制边缘的锐度。

## Code

float f=1.0-saturate(dot(normalize(N),normalize(V)));
f=pow(f,power);
return Basecolor+Color*f;

## 改进

- 只是近似菲涅尔：没有 F0 / Schlick，不是物理模型
- Unlit：不受光照影响，也不是真正的反射
- 背面也会亮：没做背面处理
- 没有环境/反射贡献：只有边缘颜色
- 没考虑阴影遮挡
