# 原理

把0~1的灰度值当作位置，到一串颜色里取出对应颜色

## Code(此处只做三个颜色）

float3 c=lerp(Black,Red,smoothstep(0.1,0.4,T));
c=lerp(c,Yellow,smoothstep(0.6,1.0,T));
return c;

## 改进

- 没有走LUT贴图（LUT:把渐变直接做出一张图，不用多次lerp，直接使用灰度值查询即可）

