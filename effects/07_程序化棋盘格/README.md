# 原理

把 UV 放大并取整，得到格子编号；相邻格子的“行号 + 列号”奇偶交替，据此输出 0 或 1 来选择两种颜色。

## 语法预备

- frac(x)：取小数部分，1.3 → 0.3
- floor(x)：向下取整，1.7 → 1
- step(e, x)：x < e → 0，否则 1

## Code

float2 g=floor(UV*N);
float t=step(0.5,frac((g.x+g.y)*0.5));
return lerp(ColorA,ColorB,t);

## 改进

- 远处的格子会出现锯齿或摩尔纹（用 ddx/ddy 或平滑过渡可以缓解）
- UV 有接缝：球面 UV 在接缝处格子会错位
- 只能做出正方形格子（改成长方形要找不同的分法）
- 只有两色
