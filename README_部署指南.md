# 初级会计 30 天防懒闯关 —— 3 分钟上线指南

本目录所有文件均保存在 `D:\AntigravityWorkspace\study\junior_accounting\`：
- `index.html`：一体化刷题与错题本页面（电脑双击秒开 / 手机浏览器自适应）
- `questions.json` & `questions.js`：30 天计划目录 + Day 1~5 共 50 道精选高频实务题
- `.github/workflows/daily-reminder.yml`：每天 **10:00 / 16:00** 免费云端推送到 iPhone Bark 的工作流

---

## 用法 1：电脑端立刻开刷（0 秒配置）
直接双击打开 `D:\AntigravityWorkspace\study\junior_accounting\index.html`（建议拖到浏览器书签栏，或右键发送到桌面快捷方式）。

---

## 用法 2：3 分钟配好「iPhone 锁屏弹窗 + 点通知直接手机刷 10 题」

### 第 1 步：在 iPhone 安装 Bark（开源免费）
1. 在 iPhone App Store 搜索并安装 **Bark**。
2. 打开 Bark，允许推送通知，复制首页显示的专属推送链接（形如 `https://api.day.app/你的Key/`），记下最后的 **`你的Key`**。

### 第 2 步：把本文件夹推到你的 GitHub 仓库并开启 Pages
1. 在 GitHub 新建一个仓库（例如 `junior-accounting`），将 `D:\AntigravityWorkspace\study\junior_accounting` 下的所有文件（包含 `.github` 隐藏文件夹）上传/推送上去。
2. 进入仓库 **Settings → Pages**：
   - `Source` 选 **Deploy from a branch**
   - `Branch` 选 `main` / `/ (root)` → 点击 **Save**
   - 等待 1 分钟即可拿到你的专属手机刷题网址（例如 `https://你的用户名.github.io/junior-accounting`）。

### 第 3 步：填入 Bark Key，开启云端每日 10:00 / 16:00 定时推送
1. 进入仓库 **Settings → Secrets and variables → Actions**：
   - 在 **Secrets** 页签新建 2 个项：
     - `BARK_KEY`：填入第 1 步拿到的 Bark Key（或完整 `https://api.day.app/你的Key`）
     - `PAGES_URL`：填入第 2 步拿到的 GitHub Pages 网址（如 `https://你的用户名.github.io/junior-accounting`）
   - （可选）在 **Variables** 页签新建 1 个项：
     - `START_DATE`：填入你正式开始 Day 1 的日期，例如 `2026-12-29`（不填默认按 `2026-12-29` 算）。
2. 进入仓库顶部 **Actions → 初级会计每日iPhone提醒（Bark） → Run workflow**：
   - 点一次手动运行，10 秒后你的 iPhone 锁屏就会弹出提醒；**点一下通知，Safari 直接打开当天的 10 道题！**

> **提示**：GitHub Actions 免费定时在整点高峰期（10:00 / 16:00）可能会晚 5~20 分钟弹出，属正常现象。如需调整提醒时间，直接改 `.github/workflows/daily-reminder.yml` 里的 `cron` 即可。
