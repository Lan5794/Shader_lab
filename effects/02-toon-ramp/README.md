# 02 卡通 Ramp 三阶着色

## 原理

用cosθ,即N.L表示一个pixel接受到的光，cosθ越大，θ越小，接收到的光越多，该点越亮。

## 语法预备

- 半兰伯特：(N.L)*0.5+0.5
- floor：把0~1量化到0/1/2档
- normalize(x)：将向量x归一化

## Code

float NdotL=dot(normalize(N),normalize(L));
float h=NdotL*0.5+0.5;
float b=floor(h*3.0)*0.5;
return lerp(ShadowColor,LitColor,saturate(b));


## 改进

- 档数、分界写死（无 Bias / Bands 参数）
- 光照方向是手填参数，不跟场景灯
- 硬边会闪烁
- 只有两色，中间档不是美术指定的
- Unlit 丢掉了阴影、雾、反射
