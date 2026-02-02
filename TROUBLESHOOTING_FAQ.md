# Moltbot (OpenClaw) 故障排除和常見問題指南

## 🆘 常見問題 (FAQ)

### Q1: 部署失敗，顯示 "Authentication Failed"

**症狀**：GitHub Actions 工作流程失敗，錯誤信息包含 "Unauthorized" 或 "Invalid token"

**原因**：
- Cloudflare API Token 無效或過期
- API Token 複製不完整
- Token 權限不足

**解決方案**：
1. 進入 Cloudflare Dashboard
2. 進入 **Account** > **API Tokens**
3. 檢查現有 Token 是否已過期
4. 如果已過期，生成新的 Token
5. 在 GitHub Secrets 中更新 `CLOUDFLARE_API_TOKEN`
6. 重新運行 GitHub Actions 工作流程

**驗證步驟**：
```bash
# 測試 API Token 是否有效
curl -X GET "https://api.cloudflare.com/client/v4/accounts" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json"
```

---

### Q2: 無法訪問控制面板，顯示 "Unauthorized"

**症狀**：訪問 `https://moltbot-personal.workers.dev/?token=...` 時收到 401 錯誤

**原因**：
- Gateway Token 不正確
- Cloudflare Access 認證失敗
- Cookie 已過期

**解決方案**：
1. 驗證 Gateway Token 是否正確複製
2. 清除瀏覽器 Cookie：`Ctrl+Shift+Delete`
3. 重新訪問 URL，確保 token 參數正確
4. 如果使用了 Cloudflare Access，驗證身份

**快速測試**：
```bash
# 測試 Gateway Token
curl -X GET "https://moltbot-personal.workers.dev/?token=YOUR_GATEWAY_TOKEN" \
  -H "Authorization: Bearer YOUR_GATEWAY_TOKEN"
```

---

### Q3: AI 不回應或回應緩慢

**症狀**：發送消息後沒有收到 AI 回應，或回應需要 30 秒以上

**原因**：
- Anthropic API 密鑰無效
- API 額度已用完
- 網路連接問題
- Worker 超時

**解決方案**：
1. 驗證 Anthropic API 密鑰是否有效
   - 進入 https://console.anthropic.com
   - 檢查 API 密鑰是否正確
   - 檢查帳戶是否有足夠的額度

2. 檢查 Worker 日誌
   - 進入 Cloudflare Dashboard
   - 選擇 **Workers & Pages** > **Workers** > `moltbot-personal`
   - 進入 **Logs** 標籤
   - 查看是否有錯誤信息

3. 檢查網路連接
   - 確認互聯網連接正常
   - 測試 DNS 解析：`nslookup api.anthropic.com`

4. 增加 Worker 超時時間
   - 編輯 `wrangler.jsonc`
   - 增加 `limits.cpu_milliseconds` 值

---

### Q4: 部署成功但 Worker 顯示 "Error 1101"

**症狀**：訪問 Worker 時收到 Cloudflare Error 1101

**原因**：
- Worker 代碼有語法錯誤
- 依賴包未正確安裝
- 環境變數未設定

**解決方案**：
1. 檢查 Worker 日誌
   ```bash
   wrangler tail moltbot-personal
   ```

2. 查看 GitHub Actions 日誌
   - 進入倉庫 **Actions** 標籤
   - 選擇失敗的工作流程
   - 查看 "Deploy to Cloudflare Workers" 步驟

3. 本地測試
   ```bash
   npm run dev
   npm run build
   ```

4. 檢查環境變數
   - 確認所有 GitHub Secrets 都已設定
   - 驗證變數名稱拼寫正確

---

### Q5: "Cannot find module" 錯誤

**症狀**：部署失敗，錯誤信息包含 "Cannot find module 'xxx'"

**原因**：
- 依賴包未安裝
- 包版本不兼容
- 包名拼寫錯誤

**解決方案**：
1. 清理並重新安裝依賴
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

2. 檢查 package.json
   - 確認所有依賴都已列出
   - 驗證版本號正確

3. 本地測試
   ```bash
   npm run build
   npm run dev
   ```

4. 提交並重新部署
   ```bash
   git add .
   git commit -m "Fix dependencies"
   git push origin main
   ```

---

### Q6: 設備無法配對

**症狀**：無法掃描二維碼或配對失敗

**原因**：
- 設備配對功能未啟用
- Gateway 連接不穩定
- 設備時間不同步

**解決方案**：
1. 驗證 Gateway 正在運行
   - 訪問 `https://moltbot-personal.workers.dev`
   - 應該看到控制面板

2. 檢查設備時間
   - 確保設備時間與伺服器時間同步
   - 相差不超過 5 分鐘

3. 重新生成配對碼
   - 進入 `/_admin/` 頁面
   - 點擊 "Generate new pairing code"
   - 重新掃描

4. 檢查防火牆設定
   - 確保 WebSocket 連接未被封鎖
   - 檢查代理設定

---

### Q7: R2 備份失敗

**症狀**：在 `/_admin/` 中看到備份失敗或 "Last backup: Never"

**原因**：
- R2 API Token 無效
- Bucket 名稱不正確
- 權限不足

**解決方案**：
1. 驗證 R2 配置
   - 進入 Cloudflare Dashboard
   - 進入 **R2** > **Buckets**
   - 確認 `moltbot-data` bucket 存在

2. 檢查 API Token
   - 進入 **R2** > **API Tokens**
   - 驗證 Token 是否有效
   - 檢查權限是否包括 "Object Read & Write"

3. 更新 GitHub Secrets
   - 更新 `R2_ACCESS_KEY_ID`
   - 更新 `R2_SECRET_ACCESS_KEY`
   - 重新部署

4. 手動測試
   ```bash
   # 使用 Wrangler 測試 R2 連接
   wrangler r2 bucket list
   ```

---

### Q8: Cloudflare Access 認證循環

**症狀**：每次訪問都需要重新認證，無法保持登入狀態

**原因**：
- Session 過期時間設定過短
- Cookie 設定不正確
- 瀏覽器隱私模式

**解決方案**：
1. 檢查 Cloudflare Access 設定
   - 進入 Cloudflare Zero Trust Dashboard
   - 進入 **Access** > **Applications**
   - 檢查 Session 過期時間

2. 增加 Session 時間
   - 編輯應用程式設定
   - 將 Session 過期時間改為 24 小時

3. 清除 Cookie
   - 清除瀏覽器 Cookie
   - 重新登入

4. 禁用隱私模式
   - 在普通瀏覽模式中訪問
   - 允許 Cookie 保存

---

### Q9: Worker 執行超時

**症狀**：部分請求返回 504 Gateway Timeout 錯誤

**原因**：
- Worker 代碼執行時間過長
- AI 模型回應緩慢
- 網路延遲

**解決方案**：
1. 優化 Worker 代碼
   - 移除不必要的操作
   - 使用異步操作
   - 實現緩存機制

2. 增加 CPU 時間限制
   - 編輯 `wrangler.jsonc`
   - 修改 `limits.cpu_milliseconds` 為 50000

3. 使用 Cloudflare Cache
   - 為常見請求啟用緩存
   - 減少 API 呼叫

4. 考慮升級方案
   - Cloudflare Workers Unbound 提供更長的執行時間

---

### Q10: 成本超出預期

**症狀**：月度賬單比預期高很多

**原因**：
- API 呼叫過於頻繁
- 大型模型使用過多
- 存儲使用量高

**解決方案**：
1. 分析成本
   - 進入 Cloudflare Dashboard 查看使用量
   - 進入 Anthropic Console 查看 API 使用
   - 進入 R2 查看存儲使用

2. 優化使用
   - 減少不必要的 API 呼叫
   - 使用更小的模型（Claude 3.5 Haiku）
   - 實現消息批處理

3. 設定告警
   - 在 Cloudflare 中設定成本告警
   - 在 Anthropic 中設定配額限制

4. 考慮替代方案
   - 使用 Anthropic 的 AI Gateway 進行速率限制
   - 實現本地緩存

---

## 🔧 故障排除工具和命令

### 檢查 Worker 狀態

```bash
# 列出所有 Workers
wrangler list

# 查看特定 Worker 的詳情
wrangler deployments list moltbot-personal

# 查看實時日誌
wrangler tail moltbot-personal

# 本地開發和測試
wrangler dev
```

### 測試 API 連接

```bash
# 測試 Cloudflare API
curl -X GET "https://api.cloudflare.com/client/v4/accounts" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json"

# 測試 Anthropic API
curl -X POST "https://api.anthropic.com/v1/messages" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-3-5-sonnet-20241022",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Hello"}]
  }'

# 測試 R2 連接
wrangler r2 bucket list
```

### 檢查環境變數

```bash
# 列出所有 Secrets
gh secret list

# 查看特定 Secret（不顯示值）
gh secret view CLOUDFLARE_API_TOKEN

# 更新 Secret
gh secret set CLOUDFLARE_API_TOKEN < new_token.txt
```

---

## 📊 診斷信息收集

當尋求幫助時，請收集以下信息：

### 系統信息
- 作業系統和版本
- Node.js 版本
- npm 或 pnpm 版本
- Wrangler 版本

### 部署信息
- 最後一次成功部署的時間
- 最近的代碼更改
- GitHub Actions 工作流程日誌
- Worker 日誌

### 錯誤信息
- 完整的錯誤信息
- 錯誤發生的時間
- 重現步驟
- 相關的日誌片段

### 環境信息
- 使用的聊天平台
- 連接的設備數量
- 平均消息量
- 使用的模型

---

## 🆘 何時尋求幫助

如果以上解決方案都無法解決問題，請：

1. **查看官方文檔**
   - [OpenClaw 文檔](https://github.com/openclaw/openclaw)
   - [Cloudflare Workers 文檔](https://developers.cloudflare.com/workers/)
   - [Anthropic API 文檔](https://docs.anthropic.com/)

2. **提交 Issue**
   - 在 GitHub 倉庫提交 Issue
   - 包含完整的診斷信息
   - 提供重現步驟

3. **聯繫支援**
   - Cloudflare 支援：https://support.cloudflare.com
   - Anthropic 支援：https://support.anthropic.com
   - GitHub 支援：https://support.github.com

4. **社群幫助**
   - OpenClaw Discord 伺服器
   - Reddit r/OpenClaw 社群
   - Stack Overflow 標籤 #openclaw

---

## 📝 日誌分析指南

### 識別常見錯誤

| 錯誤代碼 | 含義 | 解決方案 |
|---------|------|---------|
| 401 | 未授權 | 檢查 API 密鑰和 Token |
| 403 | 禁止存取 | 檢查權限設定 |
| 404 | 未找到 | 檢查 URL 和路由 |
| 429 | 請求過多 | 實現速率限制 |
| 500 | 伺服器錯誤 | 檢查 Worker 代碼 |
| 502 | 不良網關 | 檢查上游服務 |
| 503 | 服務不可用 | 等待服務恢復 |
| 504 | 網關超時 | 優化代碼或增加超時 |

### 日誌級別

- **DEBUG**：詳細的診斷信息
- **INFO**：一般信息消息
- **WARN**：警告信息
- **ERROR**：錯誤信息
- **CRITICAL**：嚴重錯誤

---

**故障排除指南最後更新**：2026 年 2 月 1 日
