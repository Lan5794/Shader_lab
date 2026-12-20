# 原理

给每个顶点加上随时间变化的正弦偏移

## Code

float angle=Worldpos.x*20.0+Time*2.0;
float wave=sin(angle);
return float3(0.0,1.0,0.0)*(wave*Amp);

## 改进

- 系数写死：6.0、2.0 应做成参数
- 只有单一正弦波
