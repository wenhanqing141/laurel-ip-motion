# 月桂授勋 · IP 升级动效

[在线预览和下载](https://wenhanqing141.github.io/laurel-ip-motion/) · [透明效果](https://wenhanqing141.github.io/laurel-ip-motion/?format=alpha&bg=check)

角色在月桂展开时举手跃起，落地后金光点亮胸针，最后回到开场姿势。时长 5 秒，1080 × 1080，60 fps，共 300 帧，首尾帧相同。

| 下载原片 | 编码 | 大小 |
| --- | --- | --- |
| [浅底 MP4](./assets/laurel-light.mp4) | H.264 | 7.7 MB |
| [透明 MP4](./assets/laurel-alpha.mp4) | HEVC Alpha | 13.1 MB |
| [透明 MOV](https://github.com/wenhanqing141/laurel-ip-motion/releases/download/v1.0.0/laurel-prores-4444.mov) | Apple ProRes 4444 | 204 MB |

## 预览

网页预览使用从透明母版生成的同步彩色画面与灰度蒙版，在浏览器中实时合成。可在棋盘格、白色和深色之间切换，设置只影响预览。浏览器不支持合成时将回退到浅色版。下载内容始终是所选原片。

支持拖动时间轴、循环、全屏和复制所选版本的链接。空格键可暂停或播放，左右方向键可微调 0.1 秒。

## 部署

本项目为纯静态 HTML，无外部依赖。GitHub Pages 从 `preview` 分支根目录发布。`main` 用于保留确认的版本。切换到项目目录运行 `python3 -m http.server 4173 --bind 127.0.0.1` 可在本机预览。

MOV 保存在 [v1.0.0 Release](https://github.com/wenhanqing141/laurel-ip-motion/releases/tag/v1.0.0)。原片校验值见 [SHA256SUMS](./SHA256SUMS)。

