# Dai Menglan · 戴猛兰 个人作品集

艺术家戴猛兰（Dai Menglan）的个人作品集单页网站。纸纹质感、细衬线字体、落雨与灰尘消散的动效，收录绘画、手稿、旅行手帐、影像、策展手记与诗歌。

A single-page artist portfolio for Dai Menglan — paper texture, fine serif typography, rain and ash-dissolve motion. Painting, works on paper, travel journal, film, curatorial notes and poetry.

## 结构 Structure

```
index.html          单文件网站（HTML + CSS + JS 全部内联，无构建步骤）
assets/             图片与视频原始文件备份（网页中引用的是平台永久链接，assets 仅作留档）
```

## 栏目 Sections

| 目录 | 内容 |
| --- | --- |
| 关于戴猛兰 · The painter behind the quiet scenes | 艺术家自述与履历 |
| 水彩 · 手稿 · Washes, paper and quick notations | 水彩、水粉、铅笔淡彩作品墙 |
| 油画 & 插画 · Oils, brushwork and illustrations | 油画与插画作品 |
| 旅行手帐 · Notes and sketches from the road | 旅途速写与手记 |
| 影像 · Moving images and film notes | 展览现场与影像记录 |
| 策展人手记 · Curator's notes and reflections | 策展文章与展览详情 |
| 诗歌 · Words that keep the light | 诗作与配图 |

## 本地查看 Local preview

直接用浏览器打开 `index.html` 即可；或起一个本地静态服务：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## GitHub Pages

仓库根目录已含 `index.html`，在仓库 Settings → Pages 中选择 `main` 分支根目录即可发布。

## 技术说明 Notes

- 单文件、零依赖、无构建；页面切换用 hash 式视图，非多页路由。
- 首屏为人物动态视频层 + 逐字浮现的英文目录；点击目录文字如灰尘飘散后再进入栏目。
- 图片与视频均托管在平台永久链接上，因此仓库中不依赖任何本地相对路径。
- 排版面向桌面端设计，窄屏（≤768px）会自动切换为单列布局。