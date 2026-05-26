# 环境配置说明

## 配置文件位置

配置文件位于项目根目录：`.env`

## 随机生成的配置信息

以下配置已随机生成，仅用于本地测试：

### 安全配置

| 配置项 | 值 | 说明 |
|--------|-----|------|
| JWT_SECRET | `nqT4FWzBtTX0LHn8IArv5c2jtLpbnpK8YuPFDcPvvjuOKh88` | JWT令牌密钥 |
| CSRF_SECRET | `J9c96oujqRmUL3DHoZp4mayk2K0vPsf1` | CSRF保护密钥 |

### API密钥配置

| 配置项 | 随机密钥 | 说明 |
|--------|----------|------|
| DEEPSEEK_API_KEY | `sk-k7sp9vm5AUcUe2YwS6AmCRZzQBm1Xpv6` | DeepSeek API密钥 |
| DASHSCOPE_API_KEY | `sk-9aWEv6St26ZJxzam2QFMotDKb12GyTvp` | 阿里百炼 API密钥 |
| AIHUBMIX_API_KEY | `sk-7MRerDpvHjI4EmtCWqjV4uzG7jmL6yIp` | AIHubMix API密钥 |

### 数据库配置

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| MONGODB_ENABLED | false | MongoDB未启用 |
| REDIS_ENABLED | false | Redis未启用 |
| TA_CACHE_STRATEGY | integrated | 使用文件缓存 |

### 其他配置

| 配置项 | 值 | 说明 |
|--------|-----|------|
| MEMORY_ENABLED | true | 启用记忆功能 |
| LOG_LEVEL | INFO | 日志级别 |
| MARKET_ANALYST_LOOKBACK_DAYS | 365 | 分析回溯365天 |

## 重要提醒

⚠️ **以下密钥均为随机生成的占位符，实际使用时请替换为真实密钥：**

- DeepSeek API: https://platform.deepseek.com/
- 阿里百炼: https://dashscope.aliyun.com/
- AIHubMix: https://aihubmix.com/

## 使用说明

1. 查看当前配置：`cat .env`
2. 编辑配置：`nano .env` 或 `vim .env`
3. 验证配置：`python -m cli.main config`

## 配置生效

运行以下命令使配置生效：

```bash
source .env
# 或
export $(cat .env | xargs)
```

## 生成日期

2026-05-26
