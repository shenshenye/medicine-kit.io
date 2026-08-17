# 💊 家庭常用药物参考手册（Wiki 版）

一份面向家庭场景的常用药物速查 Wiki，采用纯静态 HTML + CSS 构建，
可直接部署到 **GitHub Pages**，无需任何构建工具或后端。

## 目录结构

```
家庭常用药物参考手册/
├── index.html                    # 首页（药物目录 / 概览）
├── 404.html                      # 404 页面
├── .nojekyll                     # 让 GitHub Pages 跳过 Jekyll 处理
├── assets/
│   ├── css/
│   │   └── style.css             # 全站共享样式（Wiki 布局）
│   └── images/
│       └── README.md             # 药品说明书图片放置说明
└── drugs/                        # 每个药物一个独立页面
    ├── acetaminophen.html        # 对乙酰氨基酚
    ├── oseltamivir.html          # 奥司他韦
    ├── ibuprofen.html            # 布洛芬缓释胶囊
    ├── montmorillonite.html      # 蒙脱石散
    ├── ambroxol.html             # 盐酸氨溴索
    └── loratadine.html           # 氯雷他定
```

## 功能特点

- **Wiki 风格布局**：顶部导航 + 左侧药物目录 + 内容区（面包屑、章节、信息框）。
- **6 种常用药物**：每种含「适应症与使用场景」「药物配伍禁忌与相互作用」「主要不良反应」三部分。
- **说明书占位已预留**：每个药物页正文下方都有一个全宽的「药品说明书」区块，预留了
  多页扫描图位置，把扫描图按命名规则放入 `assets/images/` 即可自动显示（详见 `assets/images/README.md`）。
- **响应式**：桌面端为侧栏布局，移动端自动收为单栏。
- **纯静态**：无依赖，双击 `index.html` 即可本地预览。

## 部署到 GitHub Pages

### 方法一：Web 界面（推荐新手）

1. 在 GitHub 新建一个仓库（如 `family-medicine-wiki`），设为 **Public**（免费账户 Pages 需公开仓库）。
2. 把本项目所有文件上传到仓库（可拖拽上传，或见下方命令行方式）。
3. 进入仓库 **Settings → Pages**：
   - **Source** 选择 **Deploy from a branch**；
   - **Branch** 选择 `main`，目录选择 **/ (root)**，点 **Save**。
4. 等待 1–2 分钟，页面顶部会出现访问地址：
   `https://<你的用户名>.github.io/<仓库名>/`，即部署成功。

### 方法二：命令行（git）

```bash
git init
git add .
git commit -m "家庭常用药物参考手册 Wiki 版"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

推送后在 **Settings → Pages** 按方法一的第 3 步开启即可。

## 添加药品说明书图片

把说明书扫描图放入 `assets/images/`，按「药名缩写 + `-manual-` + 页码」命名即可
（详见 `assets/images/README.md`）：

| 药物 | 文件名（第 1 页） |
| ---- | ----------------- |
| 对乙酰氨基酚 | `acetaminophen-manual-1.jpg` |
| 奥司他韦 | `oseltamivir-manual-1.jpg` |
| 布洛芬缓释胶囊 | `ibuprofen-manual-1.jpg` |
| 蒙脱石散 | `montmorillonite-manual-1.jpg` |
| 盐酸氨溴索 | `ambroxol-manual-1.jpg` |
| 氯雷他定 | `loratadine-manual-1.jpg` |

## 免责声明

本手册内容仅供参考，不构成任何医疗建议，不能替代医生的诊断与处方。
用药前请仔细阅读药品说明书，并在医师或药师指导下使用。
