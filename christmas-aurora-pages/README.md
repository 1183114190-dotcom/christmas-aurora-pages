# 冬夜极光 · 璀璨圣诞星小屋（GitHub Pages 部署包）

## 文件结构（全部位于同一层级）
- `index.html`：主网页入口（GitHub Pages 自动识别）
- `config.js`：配置文件（修改信封文案、歌名、8张照片标题与寄语）
- `music.mp3`：背景音乐（已预置你上传的音频）
- `1.jpg` ~ `8.jpg`：挂在圣诞树上的 8 张实景照片（已预置 8 张高清冬日插画）

## 如何替换自己的照片与音乐
1. **换照片**：把你自己的 8 张照片重命名为 `1.jpg` 到 `8.jpg`，直接覆盖同文件夹里的同名文件即可（如果放的是 `.png` / `.webp`，程序也会自动识别，无需改代码）。
2. **换音乐**：把你的音频命名为 `music.mp3` 覆盖即可（或修改 `config.js` 里的 `audioSrc`）。
3. **改文案**：用记事本或 GitHub 网页端打开 `config.js`，直接修改信封文字、每张照片的标题和寄语。

## 上传到 GitHub 生成网页（GitHub Pages）
1. 在 GitHub 新建一个公开仓库（Public Repository）。
2. 点击 **Add file → Upload files**，把解压后文件夹**里面的所有文件**（`index.html`、`config.js`、`music.mp3`、`1.jpg`~`8.jpg`）一起拖进去并点击 **Commit changes**。
3. 打开仓库顶部的 **Settings → Pages**。
4. 在 **Build and deployment → Branch** 选择 `main` 分支、根目录 `/ (root)`，点击 **Save**。
5. 等待 1~2 分钟刷新页面，顶部即会出现你的专属网页链接，直接发到手机浏览器或微信打开即可！
