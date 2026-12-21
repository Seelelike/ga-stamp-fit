# GA Stamp Fit · 遗传算法印章拟合

[在线演示](https://seelelike.github.io/ga-stamp-fit/) · [下载离线包](https://github.com/Seelelike/ga-stamp-fit/archive/refs/heads/main.zip)

用同一枚透明印章逐层拼出目标图。每一轮遗传算法搜索位置、大小、旋转角和透明度，颜色由最小二乘法求解。图片解码、拟合和导出均在浏览器内完成，无需上传个人图片。

## 试一试

在线打开后，点击「载入示例」，再点击「开始拟合」。完成后可导出 PNG 图像或包含各层参数的 JSON。

| 印章 A | 目标 B | 示例结果 |
| --- | --- | --- |
| <img src="fig/drop.svg" width="110" alt="水滴"> | <img src="fig/cartoon.png" width="180" alt="卡通头像"> | <img src="fig/result.png" width="180" alt="逐层拟合结果"> |

## 断网运行

下载并解压 ZIP，用 Chrome 或 Edge 打开 index.html，无需安装依赖或启动服务器。分别选择 fig/drop.svg 和 fig/cartoon.png，点击「开始拟合」。也可以换成自己的透明 PNG 或 SVG 印章和 PNG 或 JPEG 目标图。

纹理强度设为 0% 时只保留轮廓，提高强度可保留更多明暗纹路。层数越多通常越耗时。Q 越高、RMSE 越低，说明像素误差越小。

水滴素材来自 [OpenMoji](https://openmoji.org/library/emoji-1F4A7/)，由 OpenMoji contributors 创作，遵循 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)，原项目文件仅改名。卡通头像取自课程项目示例。
