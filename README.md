# 城温 (City Temp)

查询城市真实气温。数据源：Open-Meteo（无需 API key）。

## 目标平台

| 平台 | 方式 | 产出 |
|------|------|------|
| 🍎 iOS | Capacitor → Xcode | IPA |
| 🤖 Android | Capacitor → Gradle | APK |
| ⌚ 手表 | 触屏 + 窄屏 CSS | 同 APK |
| 💍 智能戒指 | 上下倾切换城市 / 摇一摇刷新 | DeviceOrientation |
| 🦯 智能手杖 | 轻点刷新 / 摆动切换城市 | DeviceMotion |

## 功能

- 输入城市名查询实况气温、体感、湿度、风速
- 常用城市快捷芯片
- 定位当前位置气温
- 穿戴手势控制

## 命令

```bash
npm install
npm test
npm start          # 本地预览 www/
npm run apk:debug  # 打 Android debug APK
```

## 同步说明

改 HTML/JS 后：`npm run build`，再 `npx cap sync android`。
