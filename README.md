# 我的数据小馆

一个静态个人主页 / 个人数据展示网站，用音乐、旅行、阅读、相册和交互彩蛋整理个人生活片段。项目主体是单页 `index.html`，搭配本地图片、音频、动图资源，可以直接部署到 GitHub Pages、Netlify、Vercel、Cloudflare Pages 等静态站点平台。

## 在线预览

部署完成后，可以把这里替换成你的公网地址：

- GitHub Pages: `https://你的GitHub用户名.github.io/my-data-cafe/`
- 自定义域名: `https://你的域名/`

## 功能亮点

- 个人主页封面与进入动画
- 音乐宇宙：歌手、歌曲、播放相关互动
- 旅行日记：城市照片与旅行记忆展示
- 阅读书单：书封、摘录和阅读数据
- 相册精选：个人照片轮播展示
- 图表展示：基于 Chart.js 的数据可视化
- 彩蛋互动：头像、卷轴、音乐页面等隐藏交互

## 目录结构

```text
my-data-cafe/
├── index.html              # 网站入口，包含页面结构、样式和脚本
├── README.md               # 项目说明
├── README.txt              # 彩蛋说明
├── ASSETS.md               # 素材授权和版权说明
├── .gitignore              # Git 忽略规则
├── .nojekyll               # 让 GitHub Pages 原样发布静态文件
├── .gitattributes          # Git 文本/媒体文件处理规则
├── netlify.toml            # Netlify 静态部署配置
├── vercel.json             # Vercel 静态部署配置
├── images/                 # 背景图、词云、书籍、旅行、相册、歌手图片
├── music/                  # 页面使用的音频文件
└── pig/                    # 小猪头像、动图与音效相关素材
```

## 本地预览

这个项目不需要安装依赖，直接打开 `index.html` 就可以预览。

也可以在项目目录启动一个本地静态服务器：

```bash
# Python 3
python -m http.server 5173
```

然后访问：

```text
http://localhost:5173
```

如果页面中的字体或图表没有加载，请确认网络可以访问 Google Fonts 和 jsDelivr CDN。

## 部署到公网

### 方案一：GitHub Pages

适合个人主页、作品展示和开源项目展示。免费、稳定，和 GitHub 仓库绑定。

1. 把项目提交到 GitHub 仓库。
2. 进入仓库页面的 `Settings`。
3. 在左侧找到 `Pages`。
4. `Build and deployment` 选择 `Deploy from a branch`。
5. `Branch` 选择 `main`，目录选择 `/root`。
6. 点击保存，等待 GitHub Pages 构建完成。
7. 访问 GitHub 给出的地址，例如：

```text
https://你的GitHub用户名.github.io/my-data-cafe/
```

如果你使用自定义域名，可以在 GitHub Pages 页面填写域名，并在域名服务商处配置 DNS。

### 方案二：Netlify

适合拖拽部署或从 GitHub 自动部署。

1. 打开 Netlify 并登录。
2. 选择 `Add new site`。
3. 可以选择 `Import an existing project` 连接 GitHub 仓库，也可以直接拖拽整个项目文件夹。
4. 构建命令留空。
5. 发布目录填写 `.`。
6. 部署完成后，Netlify 会生成一个公网地址。

本项目已经包含 `netlify.toml`，Netlify 会按静态站点方式发布。

### 方案三：Vercel

适合从 GitHub 自动部署静态页面。

1. 打开 Vercel 并登录。
2. 点击 `Add New Project`。
3. 导入 GitHub 仓库。
4. Framework Preset 选择 `Other`。
5. Build Command 留空。
6. Output Directory 填写 `.`。
7. 点击 Deploy。

本项目已经包含 `vercel.json`，Vercel 会把 `index.html` 作为静态入口。

### 方案四：Cloudflare Pages

适合希望使用 Cloudflare CDN 和自定义域名的静态站点。

1. 打开 Cloudflare Dashboard。
2. 进入 `Workers & Pages`。
3. 创建 Pages 项目并连接 GitHub 仓库。
4. 构建命令留空。
5. 输出目录填写 `.`。
6. 部署完成后绑定自定义域名。

## 开源前检查

这个项目包含个人照片、音乐、书籍封面、歌手图片等素材。开源和公网发布前建议逐项确认：

- 个人隐私：照片、文字、地理位置、昵称、头像是否适合公开。
- 音乐版权：`music/` 中的歌曲如果不是原创或未获授权，公开发布可能涉及版权风险。
- 图片版权：歌手照片、书籍封面、背景图、网络图片需要确认来源和授权。
- 文件体积：图片和音频较多，仓库可能比较大；必要时压缩图片或改用外部对象存储/CDN。
- 敏感信息：确认没有身份证、手机号、地址、学校/公司内部信息、账号密钥等内容。

如果素材授权不明确，推荐先把仓库设为 Private，或移除相关素材后再公开。

## GitHub 开源建议

推荐添加以下内容：

- `README.md`：说明项目用途、预览地址、部署方式。
- `.gitignore`：忽略系统文件、临时文件和编辑器缓存。
- `LICENSE`：声明代码授权方式。
- `ASSETS.md`：说明图片、音乐、照片等素材的授权边界。

当前 `LICENSE` 使用 MIT License，主要适用于代码。项目中的图片、音乐、照片、书封、歌手图等素材是否允许复用，需要你根据实际来源单独确认。

## 彩蛋说明

- 点击主界面中的右侧卷轴。
- 打开声音后，多次点击主界面中的小猪头像。
- 打开声音后，在音乐宇宙界面中点击耳机循环榜的歌手头像。

## 维护建议

- 新增素材时尽量使用英文或简洁中文文件名，避免跨平台路径问题。
- 大图建议压缩到 WebP/JPG，减少首次加载时间。
- 音频建议控制码率和体积，避免页面加载过慢。
- 如果继续扩展功能，可以考虑拆分 `index.html` 中的 CSS 和 JavaScript，便于维护。


