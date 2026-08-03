# 派客教育（香港）Prep-IN Education (Hong Kong) Website

## 需要补充的文件

发布前请将以下文件复制到此目录：

1. **Logo.jpg** - 公司 Logo（从 `~/Downloads/DOWNLOADS-ROOT/派客教育公司网站/Logo.jpg` 复制）
2. **wechat-qr.png** - 微信二维码（从 `~/Downloads/DOWNLOADS-ROOT/派客教育公司网站/wechat-qr.png` 复制）

## 发布步骤

```bash
# 1. 复制图片文件
cp ~/Downloads/DOWNLOADS-ROOT/派客教育公司网站/Logo.jpg ~/.qclaw/workspace/prepineducation-hk/
cp ~/Downloads/DOWNLOADS-ROOT/派客教育公司网站/wechat-qr.png ~/.qclaw/workspace/prepineducation-hk/

# 2. 初始化 Git 仓库
cd ~/.qclaw/workspace/prepineducation-hk
git init
git add -A
git commit -m "Initial commit: Prep-IN Education (Hong Kong) website"

# 3. 创建 GitHub 仓库并推送
gh repo create prepineducation-hk --public --source=. --remote=origin --push

# 4. 启用 GitHub Pages
gh api repos/cirecire/prepineducation-hk/pages -X POST -f source='{"branch":"main","path":"/"}'

# 5. 配置自定义域名（可选）
# 如果你有 prepineducation.hk 域名，在 GitHub 仓库 Settings → Pages → Custom domain 中设置
```

## 网站访问

发布后，网站将可通过以下地址访问：
- GitHub Pages 默认地址：`https://cirecire.github.io/prepineducation-hk/`
- 自定义域名（需要配置）：`https://prepineducation.hk`

## 公司信息

- **公司全称（中文）**：派客教育（香港）諮詢管理有限公司
- **公司全称（英文）**：Prep-IN Education (Hong Kong) Consulting Management Company Limited
- **地址**：香港九龍觀塘 EASTCORE 11樓 1113室
- **电话/WhatsApp**：+852 5104 5829

---
© 2026 Prep-IN Education (Hong Kong) Consulting Management Company Limited
