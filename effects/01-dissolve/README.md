# 01 溶解 + 边缘发光


## 原理

用一张0~1的噪声图当“地形”，把Disslove参数当“水位”。
对每个pixel计算d=Noise-Disslove:d<0，位于“水位”以下，用clip(d)将此pixel丢弃，d>0的pixel保留，
为了让边缘有燃烧感，算e=1.0-saturate(d*25.0)。
越靠近“水位”，d->0，e越亮，远离边界，e迅速降至为0。
最后输出BaseColor+float(1.0,0.4,0.08)*e*8，边界就会出现一圈发光的橙色。
此处用噪声而不是随机数，因为噪声是连续，溶解的形状是一块一块的。
用clip而不是半透明，是因为丢弃不需要排序，性能更好。

## 语法预备

- clip:丢弃像素
- saturate：限制到0~1
- 自发光*4：触发Bloom
- 噪声贴图采样（Texture Sample 的 R 通道）

## Code

float d=Noise-Disslove;
clip(d);
float e=1.0-saturate(d*25.0);
return BaseColor+float3(1.0,0.4,0.08)*e*8.0;

## 待改进

- 边缘光不是渐变
- 边缘宽度写死
- 噪声是贴图采样
- clip是硬切，没有中间态
- 溶解方向是固定的
- 噪声改动
- 溶解和法线一起改动


