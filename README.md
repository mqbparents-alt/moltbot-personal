# Moltbot (OpenClaw) - Personal AI Assistant

這是一個部署在 Cloudflare Workers 上的個人 AI 助手，使用 Anthropic 的 Claude 模型提供強大的 AI 功能。

## 快速開始

1. **閱讀文檔**：查看 [QUICK_START.md](./QUICK_START.md) 了解快速部署步驟
2. **詳細指南**：查看 [moltbot_deployment_guide.md](./moltbot_deployment_guide.md) 了解完整部署過程
3. **故障排除**：遇到問題？查看 [TROUBLESHOOTING_FAQ.md](./TROUBLESHOOTING_FAQ.md)

## 文件說明

- **QUICK_START.md** - 5 分鐘快速部署指南
- **moltbot_deployment_guide.md** - 詳細的分步驟部署說明
- **DEPLOYMENT_ARCHITECTURE.md** - 系統架構和設計文檔
- **DEPLOYMENT_CHECKLIST.md** - 部署檢查清單
- **TROUBLESHOOTING_FAQ.md** - 常見問題和解決方案
- **GITHUB_SECRETS_CHECKLIST.md** - GitHub Secrets 配置指南
- **.env.example** - 環境變數範本
- **wrangler.jsonc.template** - Cloudflare Workers 配置範本

## 系統要求

- GitHub 帳號
- Cloudflare 帳號
- Anthropic API 密鑰
- Node.js 18+ (用於本地開發)

## 主要特性

- ✅ 部署在 Cloudflare Workers 上（全球邊緣計算）
- ✅ 支援多個聊天平台集成
- ✅ 使用 Claude 3.5 Sonnet 或其他 Anthropic 模型
- ✅ 自動化 GitHub Actions 部署流程
- ✅ 支援 R2 存儲備份
- ✅ Cloudflare Access 安全認證
- ✅ 實時設備配對和消息加密

## 部署架構

```
GitHub Repository
    ↓
GitHub Actions (CI/CD)
    ↓
Cloudflare Workers (邊緣計算)
    ↓
Anthropic API (AI 模型)
    ↓
聊天平台 (Telegram, Discord 等)
```

## 成本估算

| 服務 | 月度成本 |
|------|---------|
| Cloudflare Workers | $5 |
| Anthropic API | $1-10 |
| R2 存儲 | 免費 (10GB) |
| **總計** | **$6-15** |

## 快速命令

```bash
# 本地開發
npm install
npm run dev

# 本地構建
npm run build

# 查看 Worker 日誌
wrangler tail moltbot-personal

# 部署到 Cloudflare
npm run deploy
```

## 支援和幫助

- 📖 [官方文檔](https://github.com/openclaw/openclaw)
- 🐛 [報告問題](https://github.com/mqbparents-alt/moltbot-personal/issues)
- 💬 [討論](https://github.com/mqbparents-alt/moltbot-personal/discussions)

## 許可證

此項目遵循 OpenClaw 的原始許可證。詳見 LICENSE 文件。

## 貢獻

歡迎提交 Pull Request 和 Issue！

---

**準備好了？** 開始閱讀 [QUICK_START.md](./QUICK_START.md) 吧！
