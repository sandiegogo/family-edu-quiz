# 家庭教育选择题（GitHub Pages 可扩展版）

纯静态 + 独立题库（`questions.json`）+ PWA（iPhone 15 可添加到主屏幕），零服务器成本，改题库自动发布。

## 文件说明
- `index.html`：答题界面与「题库管理」（即答即解、交卷评分、分类筛选、错题重做、本地进度自动保存）
- `questions.json`：**独立题库文件**（扩题只需编辑此文件）
- `manifest.json` / `icon.svg`：支持在 iPhone 15 Safari「添加到主屏幕」
- `sw.js`：网络优先缓存策略，联网自动拉取最新 `questions.json`
- `.nojekyll` / `.github/workflows/pages.yml`：使用 `git` 推送时支持 GitHub Pages 原样托管与自动部署

## 零命令行上线（GitHub Pages，推荐）
1. 登录 [GitHub](https://github.com) → 点右上角 **+** → **New repository**
   - 仓库名例如：`family-edu-quiz`
   - 可见性选 **Public**（免费版 GitHub Pages 需公开仓库）
   - 点 **Create repository**
2. 在新建的仓库页面点 **uploading an existing file**，把下面 6 个文件拖进去上传（点 **Commit changes**）：
   - `index.html`
   - `questions.json`
   - `manifest.json`
   - `sw.js`
   - `icon.svg`
   - `README.md`
3. 进入仓库 **Settings** → 左侧 **Pages** → **Build and deployment** 下：
   - Source 选 **Deploy from a branch**
   - Branch 选 **main**，目录选 **/ (root)** → 点 **Save**
4. 等待约 1 分钟，刷新 Pages 页面即可看到你的公网链接：
   `https://<你的GitHub用户名>.github.io/family-edu-quiz/`
5. 在 **iPhone 15** 用 Safari 打开该链接 → 点底部 **分享** → **添加到主屏幕**，即可像 App 一样联网刷题。

*(注：若你想保留仓库为 **Private**，只需在 Cloudflare Pages / Netlify / Vercel 中免费关联该 GitHub 仓库即可，同样支持改 `questions.json` 自动发布。)*

## 使用命令行推送（可选）
若本机已安装 Xcode Command Line Tools（`xcode-select --install`）：
```bash
git init -b main
git add .
git commit -m "init: family education quiz"
git remote add origin https://github.com/<你的用户名>/family-edu-quiz.git
git push -u origin main
```

## 以后如何扩展题库
1. **同步到所有设备（最推荐）**：直接在 GitHub 网页版（或手机 GitHub App）打开 `questions.json` → 点右上角铅笔编辑 → 往 `questions` 数组里追加新题 → **Commit changes**。约 1 分钟后，iPhone 15 刷新页面就会自动加载新题。
2. **手机端先试/临时加题**：点页面右上角 **「题库管理」** → 手动新增或粘贴 JSON → 导出合并后的 `questions.json`，再贴回 GitHub 即可。

### 单题 JSON 格式
```json
{
  "id": "edu-013",
  "category": "分类名",
  "sourceTitle": "文章标题",
  "sourceAuthor": "作者",
  "sourceUrl": "https://...",
  "section": "章节",
  "question": "题干内容",
  "options": {
    "A": "选项A",
    "B": "选项B",
    "C": "选项C",
    "D": "选项D"
  },
  "answer": "B",
  "explanation": "解析内容"
}
```
