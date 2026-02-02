# GitHub Secrets 配置檢查清單

## 📋 必需的 Secrets（部署前必須配置）

### ✅ 基本部署 Secrets

- [ ] **CLOUDFLARE_API_TOKEN**
  - 來源：Cloudflare Dashboard > Account > API Tokens
  - 格式：`v1.0xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`
  - 權限：Edit Cloudflare Workers
  - 有效期：建議 1 年

- [ ] **CLOUDFLARE_ACCOUNT_ID**
  - 來源：Cloudflare Dashboard 右下角
  - 格式：32 個十六進制字符
  - 用途：識別您的 Cloudflare 帳戶

- [ ] **ANTHROPIC_API_KEY**
  - 來源：https://console.anthropic.com/account/keys
  - 格式：`sk-ant-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`
  - 用途：Claude AI 模型存取

- [ ] **MOLTBOT_GATEWAY_TOKEN**
  - 生成命令：`openssl rand -hex 32`
  - 格式：64 個十六進制字符
  - 用途：遠端存取控制面板

---

## 🔐 可選但推薦的 Secrets

### 安全認證相關

- [ ] **CF_ACCESS_AUD**
  - 來源：Cloudflare Zero Trust > Access > Applications
  - 格式：`xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.cloudflareaccess.com`
  - 用途：Cloudflare Access 應用程式識別

- [ ] **CF_ACCESS_TEAM_DOMAIN**
  - 來源：Cloudflare Zero Trust Dashboard > Settings
  - 格式：`your-team.cloudflareaccess.com`
  - 用途：Cloudflare Access Team 域名

### 資料備份相關

- [ ] **R2_ACCESS_KEY_ID**
  - 來源：Cloudflare Dashboard > R2 > API Tokens
  - 格式：20 個字符
  - 用途：R2 存儲存取

- [ ] **R2_SECRET_ACCESS_KEY**
  - 來源：Cloudflare Dashboard > R2 > API Tokens
  - 格式：40 個字符
  - 用途：R2 存儲認證

---

## 🔧 如何配置 GitHub Secrets

### 方法 1：透過 GitHub Web 界面

1. 進入您的倉庫
2. 點擊 **Settings** 標籤
3. 左側選擇 **Secrets and variables** > **Actions**
4. 點擊 **New repository secret**
5. 輸入 Secret 名稱
6. 輸入 Secret 值
7. 點擊 **Add secret**

### 方法 2：使用 GitHub CLI

```bash
# 安裝 GitHub CLI
# macOS: brew install gh
# Windows: choco install gh
# Linux: 訪問 https://github.com/cli/cli/releases

# 登入 GitHub
gh auth login

# 進入倉庫目錄
cd moltbot-personal

# 新增 Secret
gh secret set CLOUDFLARE_API_TOKEN
# 輸入您的 API Token，然後按 Enter

# 驗證 Secret 已設定
gh secret list
```

---

## 🔍 驗證 Secrets 是否正確

### 檢查 Secret 是否已設定

1. 進入倉庫 **Settings** > **Secrets and variables** > **Actions**
2. 應該看到所有已設定的 Secrets 列表
3. 每個 Secret 旁邊會顯示 "Last updated" 時間

### 測試部署

1. 進入 **Actions** 標籤
2. 選擇 **Deploy to Cloudflare Workers** 工作流程
3. 點擊 **Run workflow** > **Run workflow**
4. 監控部署進度
5. 如果失敗，查看日誌找出原因

---

## ⚠️ 常見錯誤

### 錯誤 1：Authentication Failed
**原因**：API Token 無效或過期
**解決**：
- 驗證 Token 是否完整複製
- 檢查 Token 是否已過期
- 生成新的 Token 並更新 Secret

### 錯誤 2：Account ID Not Found
**原因**：Account ID 錯誤
**解決**：
- 確認 Account ID 格式正確（32 個十六進制字符）
- 從 Cloudflare Dashboard 重新複製

### 錯誤 3：Unauthorized Access
**原因**：Gateway Token 無效
**解決**：
- 重新生成 Gateway Token：`openssl rand -hex 32`
- 更新 GitHub Secret

### 錯誤 4：API Rate Limited
**原因**：API 呼叫過於頻繁
**解決**：
- 等待 1 小時後重試
- 檢查是否有其他工作流程同時運行

---

## 🛡️ 安全最佳實踐

### ✅ 應該做

- ✅ 定期更新 API Token（每 90 天）
- ✅ 使用強密碼保護 GitHub 帳號
- ✅ 啟用 GitHub 雙因素認證 (2FA)
- ✅ 定期審查 Secret 存取日誌
- ✅ 為不同環境使用不同的 Token

### ❌ 不應該做

- ❌ 不要在程式碼中硬編碼 Secrets
- ❌ 不要在公開倉庫中提交 `.env` 文件
- ❌ 不要與他人分享 API Token
- ❌ 不要在 Git 提交信息中洩露敏感資訊
- ❌ 不要在截圖中顯示 Secrets

---

## 🔄 更新和輪換 Secrets

### 定期輪換計劃

| Secret | 輪換頻率 | 原因 |
|--------|---------|------|
| CLOUDFLARE_API_TOKEN | 90 天 | 安全最佳實踐 |
| ANTHROPIC_API_KEY | 180 天 | 降低洩露風險 |
| MOLTBOT_GATEWAY_TOKEN | 30 天 | 提高安全性 |
| R2_ACCESS_KEY_ID | 90 天 | 防止未授權存取 |

### 輪換步驟

1. 在原始服務上生成新的 Token/密鑰
2. 在 GitHub Secrets 中更新對應的 Secret
3. 驗證新 Secret 是否有效（執行測試部署）
4. 在原始服務上撤銷舊 Token/密鑰
5. 記錄輪換日期

---

## 📊 Secrets 狀態監控

### 查看 Secret 使用情況

1. 進入倉庫 **Settings** > **Secrets and variables** > **Actions**
2. 每個 Secret 旁邊顯示：
   - 建立日期
   - 最後更新日期
   - 最後使用日期（如果適用）

### 審計日誌

1. 進入 GitHub 帳號 **Settings** > **Audit log**
2. 搜尋 "secret" 查看 Secret 相關活動
3. 監控異常存取

---

## 🆘 故障排除

### 無法找到 Secrets 設定頁面

**檢查清單**：
- [ ] 您是倉庫的擁有者或有管理員權限
- [ ] 倉庫不是 fork 的私有倉庫（私有 fork 無法設定 Secrets）
- [ ] 您已登入 GitHub

### Secret 設定後仍然失敗

**檢查清單**：
- [ ] Secret 名稱拼寫正確（區分大小寫）
- [ ] Secret 值完整且無多餘空格
- [ ] 工作流程文件中正確引用了 Secret
- [ ] 工作流程文件使用了正確的語法：`${{ secrets.SECRET_NAME }}`

### 無法訪問 Cloudflare API

**檢查清單**：
- [ ] API Token 未過期
- [ ] API Token 有正確的權限
- [ ] Cloudflare 帳號未被暫停
- [ ] 檢查 Cloudflare 狀態頁面：https://www.cloudflarestatus.com/

---

## 📞 需要幫助？

如果遇到問題，請：

1. 查看 GitHub Actions 日誌
2. 檢查 Cloudflare 和 Anthropic 的狀態頁面
3. 在 GitHub Issues 中提交問題
4. 聯繫相應服務的支援團隊

---

**最後更新**：2026 年 2 月 1 日
