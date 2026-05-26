# TradingAgents-CN 技术文档

## 目录

1. [项目概述](#1-项目概述)
2. [整体架构](#2-整体架构)
3. [核心模块详解](#3-核心模块详解)
4. [智能体系统](#4-智能体系统)
5. [数据流与数据源](#5-数据流与数据源)
6. [Web后端服务](#6-web后端服务)
7. [关键类与函数参考](#7-关键类与函数参考)
8. [依赖关系](#8-依赖关系)
9. [运行方式](#9-运行方式)
10. [配置说明](#10-配置说明)

---

## 1. 项目概述

### 1.1 项目简介

TradingAgents-CN 是一个基于大语言模型(LLM)的多智能体股票分析与交易决策系统。该系统通过协调多个专业智能体协同工作，对股票进行全方位分析，并给出投资建议和风险评估。

**核心特性：**
- 多智能体协作分析（市场分析、基本面分析、新闻分析、社交媒体分析）
- 多数据源支持（A股、港股、美股）
- 多LLM提供商支持（OpenAI、Google、DeepSeek、阿里百炼等）
- 辩论机制（多空辩论、风险评估辩论）
- Web服务与API接口
- 数据缓存与同步

### 1.2 技术栈

| 类别 | 技术 |
|------|------|
| 后端框架 | FastAPI, Uvicorn |
| 智能体框架 | LangGraph, LangChain |
| 数据库 | MongoDB, Redis |
| 数据源 | AKShare, BaoStock, Tushare, yfinance, Finnhub |
| 大语言模型 | OpenAI, DeepSeek, 阿里百炼, Claude |
| 任务调度 | APScheduler |

### 1.3 项目结构

```
TradingAgents-CN/
├── tradingagents/           # 核心多智能体框架
│   ├── agents/              # 智能体定义
│   │   ├── analysts/        # 分析师智能体
│   │   ├── researchers/      # 研究员智能体
│   │   ├── managers/        # 管理员智能体
│   │   ├── risk_mgmt/       # 风险管理智能体
│   │   ├── trader/          # 交易员智能体
│   │   └── utils/           # 智能体工具
│   ├── dataflows/           # 数据流管理
│   │   ├── providers/       # 数据源提供者
│   │   ├── cache/           # 缓存管理
│   │   └── news/            # 新闻获取
│   ├── graph/               # LangGraph工作流
│   ├── llm_adapters/        # LLM适配器
│   ├── config/              # 配置管理
│   └── utils/               # 工具函数
├── app/                     # FastAPI Web后端
│   ├── routers/              # API路由
│   ├── services/            # 业务服务
│   ├── core/                # 核心配置
│   └── worker/              # 后台任务
├── frontend/                # Vue 3前端
├── examples/                # 示例代码
├── tests/                   # 测试代码
├── docs/                    # 文档
└── pyproject.toml           # 项目配置
```

---

## 2. 整体架构

### 2.1 系统架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户层 (User Layer)                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │   Web UI    │  │   API调用   │  │   CLI工具   │            │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘            │
└─────────┼────────────────┼────────────────┼────────────────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FastAPI 服务层 (Web Layer)                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │ 分析API  │  │ 股票API  │  │ 数据同步  │  │ 调度任务  │      │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘      │
└───────┼─────────────┼─────────────┼─────────────┼──────────────┘
        │             │             │             │
        ▼             ▼             ▼             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   核心智能体层 (Agent Layer)                      │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    TradingAgentsGraph                      │ │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    │ │
│  │  │ 市场分析师   │    │ 基本面分析师 │    │ 新闻分析师   │    │ │
│  │  │   Market    │    │Fundamental  │    │   News      │    │ │
│  │  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘    │ │
│  │         │                   │                  │           │ │
│  │         └───────────────────┼──────────────────┘           │ │
│  │                             ▼                               │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │              研究团队 (Research Team)                │  │ │
│  │  │   ┌─────────────┐              ┌─────────────┐     │  │ │
│  │  │   │  🐂 看涨    │   ◄────────►  │  🐻 看跌    │     │  │ │
│  │  │   │ Bull        │    辩论       │ Bear        │     │  │ │
│  │  │   └──────┬──────┘              └──────┬──────┘     │  │ │
│  │  │          └────────────┬───────────────┘             │  │ │
│  │  │                       ▼                              │  │ │
│  │  │              ┌─────────────┐                        │  │ │
│  │  │              │  研究经理   │                        │  │ │
│  │  │              │  Research   │                        │  │ │
│  │  │              └──────┬──────┘                        │  │ │
│  │  └─────────────────────┼──────────────────────────────┘  │ │
│  │                        ▼                                  │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │                    交易员 (Trader)                   │  │ │
│  │  └─────────────────────┬───────────────────────────────┘  │ │
│  │                        ▼                                  │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │              风险团队 (Risk Team)                    │  │ │
│  │  │   ┌─────────┐  ┌─────────┐  ┌─────────┐           │  │ │
│  │  │   │ 激进   │  │ 保守   │  │ 中性   │           │  │ │
│  │  │   │ Risky  │  │  Safe   │  │Neutral │           │  │ │
│  │  │   └────┬────┘  └────┬────┘  └────┬────┘           │  │ │
│  │  │        └────────────┼────────────┘                 │  │ │
│  │  │                     ▼                               │  │ │
│  │  │              ┌─────────────┐                        │  │ │
│  │  │              │ 风险经理   │                        │  │ │
│  │  │              │ Risk Judge │                        │  │ │
│  │  │              └──────┬──────┘                        │  │ │
│  │  └─────────────────────┼───────────────────────────────┘  │ │
│  └─────────────────────────┼─────────────────────────────────┘ │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    最终决策输出                              │ │
│  │         (投资建议 + 风险评估 + 置信度)                       │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      数据层 (Data Layer)                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  MongoDB     │  │   Redis     │  │  File Cache  │          │
│  │  (持久存储)   │  │  (高速缓存)  │  │  (降级备用)  │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    数据源层 (Data Sources)                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │  AKShare │  │ BaoStock │  │ Tushare  │  │ YFinance │        │
│  │  (A股)   │  │  (A股)   │  │ (专业A股) │  │  (美股)  │        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 工作流程

```
1. 输入股票代码 → 2. 数据收集 → 3. 并行分析
                                       │
                    ┌──────────────────┼──────────────────┐
                    ▼                  ▼                  ▼
              ┌──────────┐       ┌──────────┐       ┌──────────┐
              │ 市场分析 │       │ 基本面   │       │ 新闻分析 │
              │  Technical│       │Fundamental│       │  News   │
              └────┬─────┘       └────┬─────┘       └────┬─────┘
                   └──────────────────┼──────────────────┘
                                      ▼
                               4. 多空辩论
                         ┌─────────────────┐
                         │ Bull vs Bear   │
                         │ 研究员辩论      │
                         └────────┬────────┘
                                  ▼
                           5. 生成投资计划
                         ┌─────────────────┐
                         │   研究经理      │
                         │ Investment Plan│
                         └────────┬────────┘
                                  ▼
                           6. 交易决策
                         ┌─────────────────┐
                         │     交易员     │
                         │    Trader      │
                         └────────┬────────┘
                                  ▼
                           7. 风险评估
                         ┌─────────────────┐
                         │ 三方风险辩论    │
                         │ Risk Debate    │
                         └────────┬────────┘
                                  ▼
                           8. 最终决策
                         ┌─────────────────┐
                         │    风险经理    │
                         │ Final Decision │
                         └─────────────────┘
```

---

## 3. 核心模块详解

### 3.1 tradingagents.graph 模块

**文件路径：** `tradingagents/graph/trading_graph.py`

**核心类：** `TradingAgentsGraph`

**职责：** 作为整个多智能体系统的核心编排器，协调所有智能体的工作流程。

**主要功能：**
- 初始化所有智能体（分析师、研究员、交易员、风险管理员）
- 构建LangGraph状态图
- 管理状态传播和数据流
- 处理信号生成和决策输出

**关键方法：**

| 方法名 | 说明 |
|--------|------|
| `__init__(debug, config)` | 初始化图结构，创建所有智能体节点 |
| `analyze(ticker, trade_date)` | 执行完整分析流程，返回分析结果 |
| `_create_research_team()` | 创建研究团队子图（看涨/看跌研究员） |
| `_create_risk_team()` | 创建风险团队子图（三种风险评估员） |

### 3.2 tradingagents.agents 模块

**文件路径：** `tradingagents/agents/__init__.py`

**职责：** 定义所有智能体的创建函数和状态类型。

**导出函数：**

```python
# 分析师创建函数
create_market_analyst()        # 市场分析师
create_fundamentals_analyst()  # 基本面分析师
create_news_analyst()          # 新闻分析师
create_social_media_analyst()  # 社交媒体分析师

# 研究员创建函数
create_bull_researcher()       # 看涨研究员
create_bear_researcher()       # 看跌研究员
create_research_manager()      # 研究经理

# 交易员和风险管理员
create_trader()                # 交易员
create_risk_manager()          # 风险经理

# 风险评估员
create_risky_debator()         # 激进风险评估
create_safe_debator()          # 保守风险评估
create_neutral_debator()        # 中性风险评估
```

**状态类型：**

| 类型 | 说明 |
|------|------|
| `AgentState` | 主状态，包含所有分析报告和决策 |
| `InvestDebateState` | 研究团队辩论状态 |
| `RiskDebateState` | 风险团队辩论状态 |

### 3.3 tradingagents.dataflows 模块

**文件路径：** `tradingagents/dataflows/`

**职责：** 管理数据获取、缓存和多数据源协调。

**主要组件：**

| 组件 | 说明 |
|------|------|
| `interface.py` | 统一数据接口，暴露所有数据获取函数 |
| `data_source_manager.py` | 数据源管理器，处理多数据源切换和降级 |
| `cache/` | 缓存系统（MongoDB/Redis/File） |
| `providers/` | 具体数据源实现 |

**数据源支持：**

| 市场 | 数据源 | 说明 |
|------|--------|------|
| A股 | AKShare | 免费，东方财富API |
| A股 | BaoStock | 免费，百度金融 |
| A股 | Tushare | 专业数据，需API Key |
| 港股 | HK Stock API | 免费 |
| 港股 | AKShare | 免费 |
| 美股 | YFinance | 免费，Yahoo Finance |
| 美股 | Finnhub | 专业数据，需API Key |

---

## 4. 智能体系统

### 4.1 分析师智能体 (Analysts)

**文件路径：** `tradingagents/agents/analysts/`

分析师负责从不同维度收集和分析信息。

#### 4.1.1 市场分析师 (Market Analyst)

**文件：** `market_analyst.py`

**职责：** 分析股票的技术指标和市场趋势

**使用工具：**
- `get_stock_data_by_market()` - 获取股票数据
- `get_stock_stats_indicators_window()` - 获取技术指标（MA, MACD, RSI, Bollinger Bands等）

**输出：** 技术分析报告，包含趋势判断和关键价位

#### 4.1.2 基本面分析师 (Fundamentals Analyst)

**文件：** `fundamentals_analyst.py`

**职责：** 分析公司财务数据和估值水平

**使用工具：**
- `get_fundamentals_openai()` - OpenAI搜索基本面
- `get_fundamentals_finnhub()` - Finnhub API获取财务数据
- `get_china_stock_fundamentals_tushare()` - A股基本面数据

**输出：** 财务分析报告，包含PE、PB、营收、利润等指标

#### 4.1.3 新闻分析师 (News Analyst)

**文件：** `news_analyst.py`

**职责：** 收集和分析相关新闻

**使用工具：**
- `get_google_news()` - Google新闻搜索
- `get_finnhub_news()` - Finnhub新闻API
- `get_reddit_company_news()` - Reddit财经讨论

**输出：** 新闻摘要和影响分析

#### 4.1.4 社交媒体分析师 (Social Media Analyst)

**文件：** `social_media_analyst.py`

**职责：** 分析社交媒体和论坛中的舆论情绪

**使用工具：**
- `get_chinese_social_sentiment()` - 中文财经社区情绪
- `get_reddit_global_news()` - Reddit全球新闻

**输出：** 情绪分析报告（看涨/看跌/中性）

### 4.2 研究团队 (Research Team)

**文件路径：** `tradingagents/agents/researchers/`

研究团队负责整合分析师报告并进行投资辩论。

#### 4.2.1 看涨研究员 (Bull Researcher)

**文件：** `bull_researcher.py`

**职责：** 基于现有证据提出看涨论点

**策略：**
- 寻找支持买入的证据
- 强调正面因素和增长潜力
- 反驳看跌观点

#### 4.2.2 看跌研究员 (Bear Researcher)

**文件：** `bear_researcher.py`

**职责：** 基于现有证据提出看跌论点

**策略：**
- 识别风险和负面因素
- 强调下行压力和不确定性
- 反驳看涨观点

#### 4.2.3 研究经理 (Research Manager)

**文件：** `managers/research_manager.py`

**职责：** 综合多空观点，生成投资计划

**决策：**
- 权衡多空论点的可信度
- 确定投资方向（买入/持有/卖出）
- 设定目标价位和止损位

### 4.3 交易员 (Trader)

**文件：** `tradingagents/agents/trader/trader.py`

**职责：** 基于投资计划做出最终交易决策

**输出要求：**
- 投资建议（买入/持有/卖出）
- 目标价位
- 置信度（0-1）
- 风险评分（0-1）
- 详细推理

### 4.4 风险团队 (Risk Team)

**文件路径：** `tradingagents/agents/risk_mgmt/`

风险团队评估交易决策的风险。

#### 4.4.1 激进风险评估员 (Risky Debator)

**文件：** `aggresive_debator.py`

**策略：** 支持高风险高回报的投资，容忍较大波动

#### 4.4.2 保守风险评估员 (Safe Debator)

**文件：** `conservative_debator.py`

**策略：** 强调风险控制和资金安全，偏好稳健投资

#### 4.4.3 中性风险评估员 (Neutral Debator)

**文件：** `neutral_debator.py`

**策略：** 平衡风险和收益，提供客观评估

### 4.5 风险经理 (Risk Manager)

**文件：** `managers/risk_manager.py`

**职责：** 综合三方风险评估，做出最终风险决策

**输出：**
- 最终交易决策
- 风险等级
- 建议仓位
- 风险提示

---

## 5. 数据流与数据源

### 5.1 数据流架构

```
                    ┌─────────────────┐
                    │   数据源管理器   │
                    │ DataSourceManager│
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│    A股数据     │    │    港股数据    │    │    美股数据    │
│  China Data   │    │   HK Data     │    │   US Data     │
└───────┬───────┘    └───────┬───────┘    └───────┬───────┘
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ - AKShare     │    │ - AKShare     │    │ - YFinance    │
│ - BaoStock    │    │ - HK Stock API│    │ - Finnhub     │
│ - Tushare     │    │ - YFinance    │    │ - Alpha Vantage│
└───────────────┘    └───────────────┘    └───────────────┘
        │                    │                    │
        └────────────────────┼────────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │    统一缓存层    │
                    │  Cache Manager  │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│    MongoDB     │    │     Redis     │    │  File Cache   │
│  (持久存储)    │    │  (高速缓存)   │    │  (降级备用)   │
└───────────────┘    └───────────────┘    └───────────────┘
```

### 5.2 数据源管理器

**文件：** `tradingagents/dataflows/data_source_manager.py`

**核心类：** `DataSourceManager`

**职责：**
- 管理多数据源的配置和切换
- 实现数据源的自动降级
- 处理数据格式转换

**使用示例：**

```python
from tradingagents.dataflows.data_source_manager import get_data_source_manager

manager = get_data_source_manager()

# 获取A股数据（自动选择可用数据源）
china_data = manager.get_china_stock_data(ticker, start_date, end_date)

# 切换数据源
manager.set_current_source(ChinaDataSource.AKSHARE)

# 获取当前数据源状态
status = manager.get_current_source()
```

### 5.3 缓存策略

**文件：** `tradingagents/dataflows/cache/`

**缓存级别：**

| 级别 | 后端 | 用途 | TTL |
|------|------|------|-----|
| L1 | Redis | 热数据，高频访问 | 5分钟 |
| L2 | MongoDB | 中频数据，持久化 | 1小时 |
| L3 | File | 冷数据，备份降级 | 24小时 |

**缓存接口：**

```python
from tradingagents.dataflows.cache import get_cache

cache = get_cache()

# 保存数据
cache.save_stock_data(ticker, data, ttl=3600)

# 加载数据
data = cache.load_stock_data(ticker)

# 检查缓存
if cache.is_cached(ticker):
    data = cache.load(ticker)
```

---

## 6. Web后端服务

### 6.1 应用入口

**文件：** `app/main.py`

**核心组件：**
- FastAPI应用实例
- 生命周期管理（启动/关闭）
- 路由注册
- 中间件配置

**主要路由：**

| 前缀 | 模块 | 说明 |
|------|------|------|
| `/api/analysis` | analysis | 股票分析API |
| `/api/stocks` | stocks | 股票数据API |
| `/api/auth` | auth | 认证API |
| `/api/queue` | queue | 任务队列API |
| `/api/screening` | screening | 股票筛选API |
| `/api/config` | config | 配置API |
| `/api/health` | health | 健康检查 |

### 6.2 核心配置

**文件：** `app/core/config.py`

**配置类：** `Settings`

**主要配置项：**

```python
class Settings(BaseSettings):
    # 数据库配置
    MONGODB_HOST: str = "localhost"
    MONGODB_PORT: int = 27017
    MONGODB_DATABASE: str = "tradingagentscn"
    
    # Redis配置
    REDIS_HOST: str = "localhost"
    REDIS_PORT: int = 6379
    
    # LLM配置
    OPENAI_API_KEY: Optional[str] = None
    DEEPSEEK_API_KEY: Optional[str] = None
    DASHSCOPE_API_KEY: Optional[str] = None
    
    # 服务配置
    HOST: str = "0.0.0.0"
    PORT: int = 8000
    DEBUG: bool = False
    
    # 数据同步配置
    SYNC_STOCK_BASICS_ENABLED: bool = True
    TUSHARE_ENABLED: bool = False
```

### 6.3 数据库管理

**文件：** `app/core/database.py`

**核心类：** `DatabaseManager`

**职责：**
- MongoDB连接管理
- 数据库初始化
- 连接池管理

### 6.4 后台任务

**文件：** `app/worker/`

**任务类型：**

| 任务 | 说明 | 调度 |
|------|------|------|
| tushare_sync | Tushare数据同步 | Cron |
| akshare_sync | AKShare数据同步 | Cron |
| baostock_sync | BaoStock数据同步 | Cron |
| news_sync | 新闻数据同步 | Cron |
| quotes_ingestion | 实时行情入库 | Interval |

---

## 7. 关键类与函数参考

### 7.1 AgentState 类

**文件：** `tradingagents/agents/utils/agent_states.py`

```python
class AgentState(MessagesState):
    # 基本信息
    company_of_interest: str      # 目标公司
    trade_date: str              # 交易日期
    sender: str                  # 发送消息的智能体
    
    # 分析报告
    market_report: str           # 市场分析报告
    sentiment_report: str        # 情绪分析报告
    news_report: str             # 新闻分析报告
    fundamentals_report: str     # 基本面分析报告
    
    # 工具调用计数（防止死循环）
    market_tool_call_count: int
    news_tool_call_count: int
    sentiment_tool_call_count: int
    fundamentals_tool_call_count: int
    
    # 研究辩论状态
    investment_debate_state: InvestDebateState
    investment_plan: str         # 投资计划
    
    # 交易决策
    trader_investment_plan: str  # 交易员决策
    
    # 风险辩论状态
    risk_debate_state: RiskDebateState
    final_trade_decision: str    # 最终交易决策
```

### 7.2 TradingAgentsGraph 类

**文件：** `tradingagents/graph/trading_graph.py`

```python
class TradingAgentsGraph:
    def __init__(self, debug: bool = False, config: dict = None):
        """
        初始化交易智能体图
        
        Args:
            debug: 是否启用调试模式
            config: 配置字典
        """
        self.debug = debug
        self.config = config or DEFAULT_CONFIG
        self.toolkit = Toolkit(config=self.config)
        self.graph = self._build_graph()
    
    def analyze(self, ticker: str, trade_date: str) -> dict:
        """
        执行股票分析
        
        Args:
            ticker: 股票代码
            trade_date: 交易日期 (YYYY-MM-DD)
        
        Returns:
            dict: 包含分析结果的字典
        """
        pass
    
    def _build_graph(self) -> StateGraph:
        """构建LangGraph状态图"""
        pass
    
    def _create_research_team(self) -> StateGraph:
        """创建研究团队子图"""
        pass
    
    def _create_risk_team(self) -> StateGraph:
        """创建风险团队子图"""
        pass
```

### 7.3 Toolkit 类

**文件：** `tradingagents/agents/utils/agent_utils.py`

```python
class Toolkit:
    """数据获取工具集合"""
    
    def __init__(self, config: dict):
        self.config = config
        self._setup_tools()
    
    def get_stock_data(
        self,
        ticker: str,
        start_date: str,
        end_date: str
    ) -> str:
        """获取股票历史数据"""
    
    def get_market_indicators(
        self,
        ticker: str,
        curr_date: str,
        look_back_days: int
    ) -> str:
        """获取技术指标"""
    
    def get_news(
        self,
        ticker: str,
        curr_date: str,
        look_back_days: int
    ) -> str:
        """获取新闻"""
    
    def get_social_sentiment(
        self,
        ticker: str,
        curr_date: str
    ) -> str:
        """获取社交媒体情绪"""
    
    def get_fundamentals(
        self,
        ticker: str,
        curr_date: str
    ) -> str:
        """获取基本面数据"""
```

### 7.4 数据获取函数

**文件：** `tradingagents/dataflows/interface.py`

```python
# A股数据
def get_china_stock_data_unified(
    ticker: str,
    start_date: str,
    end_date: str
) -> str:
    """统一A股数据接口"""

def get_china_stock_info_unified(ticker: str) -> str:
    """获取A股基本信息"""

# 港股数据
def get_hk_stock_data_unified(
    symbol: str,
    start_date: str = None,
    end_date: str = None
) -> str:
    """统一港股数据接口"""

# 美股数据
def get_YFin_data_online(
    symbol: str,
    start_date: str,
    end_date: str
) -> str:
    """获取YFinance美股数据"""

def get_fundamentals_finnhub(ticker: str, curr_date: str) -> str:
    """获取Finnhub基本面数据"""

# 新闻数据
def get_google_news(
    query: str,
    curr_date: str,
    look_back_days: int = 7
) -> str:
    """获取Google新闻"""

def get_finnhub_news(
    ticker: str,
    curr_date: str,
    look_back_days: int
) -> str:
    """获取Finnhub新闻"""
```

---

## 8. 依赖关系

### 8.1 核心依赖

```toml
# pyproject.toml

# 后端框架
fastapi >= 0.104.0
uvicorn[standard] >= 0.24.0
pydantic >= 2.0.0
pydantic-settings >= 2.0.0

# 数据库
motor >= 3.3.0          # Async MongoDB
pymongo >= 4.0.0
redis >= 6.2.0

# AI/LLM
langchain-core >= 0.3.0
langgraph >= 0.4.8
langchain-openai >= 0.3.23
langchain-anthropic >= 0.3.15
langchain-google-genai >= 2.1.12

# 数据源
akshare >= 1.17.86
baostock >= 0.8.8
yfinance >= 0.2.63
finnhub-python >= 2.4.23
tushare >= 1.4.21

# 任务调度
apscheduler >= 3.10.0
```

### 8.2 依赖关系图

```
                    ┌─────────────────────┐
                    │   TradingAgents-CN   │
                    └──────────┬──────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐      ┌───────────────┐      ┌───────────────┐
│  Web Layer    │      │  Agent Layer  │      │  Data Layer   │
├───────────────┤      ├───────────────┤      ├───────────────┤
│   - FastAPI   │      │  - LangGraph  │      │   - MongoDB   │
│   - Uvicorn   │      │  - LangChain  │      │   - Redis     │
│   - Pydantic  │      │  - OpenAI     │      │   - File Cache│
└───────────────┘      └───────────────┘      └───────────────┘
        │                      │                      │
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐      ┌───────────────┐      ┌───────────────┐
│   Routers     │      │   Agents      │      │  Data Sources │
├───────────────┤      ├───────────────┤      ├───────────────┤
│ - analysis    │      │ - Analysts    │      │  - AKShare    │
│ - stocks      │      │ - Researchers  │      │  - BaoStock   │
│ - auth        │      │ - Traders     │      │  - Tushare    │
│ - config      │      │ - Risk Mgr    │      │  - YFinance   │
└───────────────┘      └───────────────┘      └───────────────┘
```

---

## 9. 运行方式

### 9.1 环境准备

**Python版本：** >= 3.10

**安装依赖：**

```bash
# 安装项目
pip install -e .

# 或安装所有依赖
pip install -r requirements.txt
```

### 9.2 配置环境变量

创建 `.env` 文件：

```bash
# LLM API密钥（至少配置一个）
OPENAI_API_KEY=sk-xxx
DEEPSEEK_API_KEY=sk-xxx
DASHSCOPE_API_KEY=sk-xxx

# 数据库配置
MONGODB_HOST=localhost
MONGODB_PORT=27017
REDIS_HOST=localhost
REDIS_PORT=6379

# 服务配置
DEBUG=true
HOST=0.0.0.0
PORT=8000
```

### 9.3 运行方式

#### 9.3.1 Web服务模式

```bash
# 使用uvicorn运行
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

# 或使用Python运行
python -m uvicorn app.main:app --reload
```

访问API文档：`http://localhost:8000/docs`

#### 9.3.2 命令行模式

```bash
# 运行单次分析
python examples/simple_analysis_demo.py

# 使用指定LLM运行
python examples/dashscope_examples/demo_dashscope_simple.py
```

#### 9.3.3 Docker部署

```bash
# 构建并启动所有服务
docker-compose up -d

# 仅启动API服务
docker-compose up -d api
```

### 9.4 API使用示例

#### 9.4.1 股票分析

```bash
# 请求
curl -X POST "http://localhost:8000/api/analysis/analyze" \
  -H "Content-Type: application/json" \
  -d '{
    "ticker": "000001",
    "trade_date": "2024-01-15"
  }'

# 响应
{
  "status": "success",
  "data": {
    "ticker": "000001",
    "decision": "买入",
    "confidence": 0.75,
    "target_price": 15.50,
    "risk_level": "中等"
  }
}
```

#### 9.4.2 获取股票数据

```bash
curl "http://localhost:8000/api/stocks/000001?start_date=2024-01-01&end_date=2024-01-15"
```

---

## 10. 配置说明

### 10.1 默认配置

**文件：** `tradingagents/default_config.py`

```python
DEFAULT_CONFIG = {
    # LLM设置
    "llm_provider": "openai",
    "deep_think_llm": "o4-mini",
    "quick_think_llm": "gpt-4o-mini",
    "backend_url": "https://api.openai.com/v1",
    
    # 辩论设置
    "max_debate_rounds": 1,
    "max_risk_discuss_rounds": 1,
    "max_recur_limit": 100,
    
    # 工具设置
    "online_tools": False,
    "online_news": True,
    "realtime_data": False,
    
    # 路径设置
    "results_dir": "./results",
    "data_dir": "~/Documents/TradingAgents/data",
}
```

### 10.2 LLM提供商配置

| 提供商 | provider值 | 模型示例 |
|--------|------------|----------|
| OpenAI | `openai` | `gpt-4o`, `gpt-4o-mini` |
| DeepSeek | `deepseek` | `deepseek-chat`, `deepseek-coder` |
| 阿里百炼 | `dashscope` | `qwen-plus`, `qwen-turbo` |
| Google | `google` | `gemini-pro`, `gemini-flash` |
| Anthropic | `anthropic` | `claude-3-opus`, `claude-3-sonnet` |

### 10.3 数据源配置

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `DEFAULT_CHINA_DATA_SOURCE` | 默认A股数据源 | `akshare` |
| `TUSHARE_TOKEN` | Tushare API Token | 空 |
| `FINNHUB_API_KEY` | Finnhub API Key | 空 |
| `ALPHA_VANTAGE_API_KEY` | Alpha Vantage API Key | 空 |

---

## 附录

### A. 文件路径速查

| 功能 | 文件路径 |
|------|----------|
| 核心图结构 | `tradingagents/graph/trading_graph.py` |
| 智能体定义 | `tradingagents/agents/__init__.py` |
| 状态定义 | `tradingagents/agents/utils/agent_states.py` |
| 数据接口 | `tradingagents/dataflows/interface.py` |
| 数据源管理 | `tradingagents/dataflows/data_source_manager.py` |
| 缓存管理 | `tradingagents/dataflows/cache/` |
| Web入口 | `app/main.py` |
| 核心配置 | `app/core/config.py` |
| 数据库管理 | `app/core/database.py` |

### B. 智能体创建函数速查

```python
# 分析师
create_market_analyst(llm, toolkit)           # 市场分析师
create_fundamentals_analyst(llm, toolkit)     # 基本面分析师
create_news_analyst(llm, toolkit)             # 新闻分析师
create_social_media_analyst(llm, toolkit)     # 社交媒体分析师

# 研究员
create_bull_researcher(llm)                   # 看涨研究员
create_bear_researcher(llm)                   # 看跌研究员
create_research_manager(llm)                   # 研究经理

# 交易与风险
create_trader(llm, memory)                    # 交易员
create_risk_manager(llm)                      # 风险经理
create_risky_debator(llm)                    # 激进评估
create_safe_debator(llm)                      # 保守评估
create_neutral_debator(llm)                  # 中性评估
```

### C. 环境变量速查

| 变量名 | 说明 | 必需 |
|--------|------|------|
| `OPENAI_API_KEY` | OpenAI API密钥 | 至少配置一个LLM |
| `DEEPSEEK_API_KEY` | DeepSeek API密钥 | 可选 |
| `DASHSCOPE_API_KEY` | 阿里百炼API密钥 | 可选 |
| `MONGODB_HOST` | MongoDB主机 | 可选 |
| `REDIS_HOST` | Redis主机 | 可选 |
| `TUSHARE_TOKEN` | Tushare Token | 可选 |
| `FINNHUB_API_KEY` | Finnhub API Key | 可选 |

---

**文档版本：** 1.0.0  
**最后更新：** 2024年  
**项目地址：** https://github.com/hsliuping/TradingAgents-CN
