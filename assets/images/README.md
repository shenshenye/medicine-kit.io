# 药品说明书图片放置说明

本目录用于存放各药物的**药品说明书扫描图/照片**。每个药物详情页正文下方都有一个
全宽的「📄 药品说明书」区块，已预留多页图片位置。把扫描图按下面的命名规则放入本目录，
刷新页面即可自动显示，**无需修改任何代码**。

## 命名规则

每种药按「药名缩写 + `-manual-` + 页码」命名，扩展名支持 `.jpg` / `.jpeg` / `.png` / `.webp`：

| 药物 | 第 1 页 | 第 2 页 | 第 3 页 |
| ---- | ------- | ------- | ------- |
| 对乙酰氨基酚 | `acetaminophen-manual-1.jpg` | `acetaminophen-manual-2.jpg` | `acetaminophen-manual-3.jpg` |
| 奥司他韦 | `oseltamivir-manual-1.jpg` | `oseltamivir-manual-2.jpg` | `oseltamivir-manual-3.jpg` |
| 布洛芬缓释胶囊 | `ibuprofen-manual-1.jpg` | `ibuprofen-manual-2.jpg` | `ibuprofen-manual-3.jpg` |
| 蒙脱石散 | `montmorillonite-manual-1.jpg` | `montmorillonite-manual-2.jpg` | `montmorillonite-manual-3.jpg` |
| 盐酸氨溴索 | `ambroxol-manual-1.jpg` | `ambroxol-manual-2.jpg` | `ambroxol-manual-3.jpg` |
| 氯雷他定 | `loratadine-manual-1.jpg` | `loratadine-manual-2.jpg` | `loratadine-manual-3.jpg` |

## 使用说明

1. **放图**：把说明书扫描或拍照成图片，按上表命名后放入本目录即可，页面自动显示。
2. **页数不足 3 页**：只放第 1 页（或第 1、2 页）即可；多余的占位框会一直显示
   「说明书 · 第 N 页」的占位提示，不影响使用（也可把对应 `<figure class="manual-page">` 块删掉）。
3. **超过 3 页**：在对应药物页复制一个 `<figure class="manual-page">` 块，把文件名里的序号改成 4、5… 即可。
4. **清晰度建议**：扫描分辨率建议 200–300 DPI，宽度 800–1200px，竖版长图会自适应完整显示。

> 提示：本目录当前仅保留本说明文件；图片可随时增删，不影响页面其它内容。
