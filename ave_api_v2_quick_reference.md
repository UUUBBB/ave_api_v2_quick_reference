# Ave.ai API v2 快速参考表

> 基于官方文档: https://docs.ave.ai/reference/api-reference/v2

## 🚀 基础信息

- **基础URL**: `https://prod.ave-api.com/v2`
- **认证**: `X-API-KEY` (Header)
- **注册**: https://cloud.ave.ai/register

## 📋 完整接口列表

| # | 接口名称 | HTTP方法 | 端点 | 功能描述 |
|---|----------|----------|------|----------|
| 1 | **Get Your API Key** | - | - | 获取API密钥 |
| 2 | **Search Token** | GET | `/tokens?keyword={keyword}` | 搜索代币信息 |
| 3 | **Get Token Prices** | GET | `/token-prices` | 获取代币价格 |
| 4 | **Get Token Rank Topics** | GET | `/token-rank-topics` | 获取排行榜主题 |
| 5 | **Get Rank Token List By Topic** | GET | `/rank-tokens-by-topic` | 按主题获取排行榜 |
| 6 | **Get Token Detail** | GET | `/token-detail` | 获取代币详情 |
| 7 | **Get Kine Data By Pair** | GET | `/kline-data-by-pair` | 获取交易对K线 |
| 8 | **Get Kine Data By Token** | GET | `/kline-data-by-token` | 获取代币K线 |
| 9 | **Get Token Top100 Holders** | GET | `/tokens/top100/{token-id}` | 获取Top100持有者 |
| 10 | **Get Swap Transactions By Pair** | GET | `/swap-transactions-by-pair` | 获取交易对交易 |
| 11 | **Get Supported Chains** | GET | `/supported-chains` | 获取支持的链 |
| 12 | **Get Chain Main Tokens** | GET | `/chain-main-tokens` | 获取链主要代币 |
| 13 | **Get Chain Trending List** | GET | `/chain-trending-list` | 获取链趋势列表 |
| 14 | **Get Contract Risk Detection Report** | GET | `/contract-risk-detection-report` | 获取风险检测报告 |

## 🔥 常用接口

### 1. 搜索代币
```http
GET /v2/tokens?keyword=TRUMP&chain=solana&limit=10
```

### 2. 获取Top100持有者
```http
GET /v2/tokens/top100/6p6xgHyF7AeE6TZkSmFsko444wqoP15icUSqi2jfGiPN-solana
```

### 3. 获取风险检测报告
```http
GET /v2/contract-risk-detection-report?token=CONTRACT_ADDRESS&chain=solana
```

## 📊 响应格式

所有API返回统一格式：

```json
{
  "status": 1,           // 1=成功, 其他=失败
  "msg": "SUCCESS",      // 状态消息
  "data_type": 1,        // 数据类型
  "data": [...] | {...}  // 实际数据
}
```

## 🔧 认证示例

```bash
curl -H "X-API-KEY: your_api_key_here" \
     -H "Content-Type: application/json" \
     "https://prod.ave-api.com/v2/tokens?keyword=TRUMP"
```

## ⚠️ 重要提醒

1. **已弃用字段**: 风险相关字段已弃用，使用专门的风险检测API
2. **频率限制**: 注意API调用频率，避免被限流
3. **数据格式**: token_id格式为 `{contract_address}-{chain}`
4. **限制参数**: 大部分接口有数量限制（如limit=100/300）

## 🌐 支持的区块链

- `solana` - Solana
- `bsc` - Binance Smart Chain  
- `ethereum` - Ethereum
- 其他（通过Supported Chains API查询）

## 📞 技术支持

- 🔗 升级API计划: https://t.me/ave_ai_cloud
- 📖 完整文档: https://docs.ave.ai/reference/api-reference/v2
- �� 官网: https://ave.ai 