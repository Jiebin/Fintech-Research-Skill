# Web3 / 数字资产知识库（Web3 / Digital Assets Vertical）

> 完整版 — MVP 两大垂直之一
> 注意：本垂直支持 Glassnode MCP 链上数据集成，Phase 2 搜索时优先调用。

---

## 1. 行业定义与边界

**核心定义：** Web3 金融涵盖基于区块链的所有金融产品、协议与基础设施——包括数字资产的发行、交易、托管，以及去中心化金融协议。

**在范围内：**
- 中心化加密交易所（CEX）：Binance、Coinbase、OKX
- 去中心化金融（DeFi）：借贷、DEX、流动性挖矿、收益聚合
- 稳定币：法币支撑（USDC/USDT）、算法稳定币、CDP 稳定币（DAI）
- Web3 支付与结算：Circle、Ripple（XRP）、Stellar
- 区块链基础设施：节点服务商（Infura、Alchemy）、钱包（MetaMask）
- 机构级数字资产：Fireblocks、Anchorage、NYDIG
- 央行数字货币（CBDC）：数字人民币（e-CNY）、数字欧元
- RWA（Real World Assets）代币化：链上债券、房地产代币化

**不在范围内（但邻接）：**
- 单纯的 NFT 艺术/游戏（非金融属性）
- Web3 游戏 GameFi（→ 游戏赛道）
- Layer 1/2 基础链的技术研究（非金融应用层）

---

## 2. 产业链图谱（Value Chain）

```
Layer 0/1 基础链
(Bitcoin, Ethereum, Solana, BNB Chain...)
         ↓
Layer 2 扩展层
(Arbitrum, Optimism, zkSync, Polygon...)
         ↓
协议层 DeFi Protocols
(Uniswap/DEX, Aave/借贷, MakerDAO/稳定币...)
         ↓
基础设施 Infrastructure
(Chainlink/预言机, Infura/节点, The Graph/索引...)
         ↓
钱包 & 托管
(MetaMask/自托管, Coinbase Custody/托管, Ledger/硬件)
         ↓
交易所 Exchange
(Binance/Coinbase/OKX CEX; Uniswap/Curve DEX)
         ↓
端用户 & 机构
(零售投资者, 对冲基金, 银行, 企业财库)
```

**价值链关键洞察：**
- CEX 是连接 Web3 与传统金融世界的主要入口，掌握大量用户数据
- DeFi 协议层理论上可以绕过 CEX，但流动性仍高度依赖 CEX
- 稳定币是 Web3 金融的"石油"——所有 DeFi 活动都以稳定币计价

---

## 3. 关键指标（KPIs）

| 指标 | 英文 | 定义 | 来源 |
|------|------|------|------|
| 总锁仓价值 | TVL | 锁定在 DeFi 协议中的资产总值 | DefiLlama, Glassnode |
| 链上交易量 | On-chain Volume | 区块链上的实际转账总额 | Glassnode |
| 活跃地址数 | Active Addresses | 在特定时间窗口内有交易的地址 | Glassnode |
| 交易所储备 | Exchange Reserves | 交易所持有的比特币/以太坊总量 | Glassnode |
| MVRV 比率 | MVRV Ratio | 市值 / 已实现市值（衡量市场盈亏状态） | Glassnode |
| SOPR | SOPR | 已花费输出利润率（>1=盈利卖出） | Glassnode |
| 已实现价格 | Realized Price | 比特币平均持仓成本 | Glassnode |
| URPD | UTXO Realized Price Distribution | UTXO 在各价格区间的分布 | Glassnode |
| 矿工净头寸变化 | Miner Net Position Change | 矿工是否在增持/减仓 | Glassnode |
| 交易所 ETF 资金流向 | ETF Flows | 比特币现货 ETF 每日净申购/赎回 | BitMEX Research, Farside |
| 稳定币供应量 | Stablecoin Supply | USDT+USDC 等流通总供应量 | DeFiLlama, Glassnode |

**Glassnode MCP 调用优先场景：**
- 比特币/以太坊链上指标分析（MVRV、SOPR、URPD、交易所流量）
- DeFi TVL 趋势
- 矿工行为分析
- 长期持有者 vs. 短期持有者行为

---

## 4. 监管框架

### 中国
- **官方立场：** 全面禁止加密货币交易和挖矿（2021年9月声明至今）
- **数字人民币（e-CNY）：** 唯一合法的数字货币实验，由央行主导，2024年持续试点扩大
- **香港（差异化路径）：** 推出 VASP 牌照制度（2023年），对零售开放加密交易，SFC 主导
- **研究机构：** 中国信息通信研究院、北大/清华区块链研究中心仍活跃

### 全球关键市场
- **美国：**
  - SEC vs. CFTC 管辖权争议持续（证券 vs. 商品）
  - 比特币/以太坊现货 ETF 获批（2024年1月/5月）
  - SAB 121 / SAB 122 银行托管规则演变
  - FIT21 法案推进（加密市场结构法案）
- **欧盟：** MiCA（Markets in Crypto-Assets）2024年全面生效，统一欧盟框架
- **新加坡：** MAS 的 PSA（支付服务法案）牌照体系；DPT 服务提供商须获批
- **香港：** 亚太 Web3 枢纽战略；OSL/HashKey 获得零售许可证
- **中东（UAE）：** ADGM、DIFC 沙盒吸引 Web3 企业

---

## 5. 头部玩家简介

### 中心化交易所（CEX）

| 交易所 | 市场地位 | 注册地 | 特点 |
|--------|----------|--------|------|
| Binance | 全球第一大 CEX（现货+衍生品） | 无固定注册地（去中心化架构） | BNB 生态；监管风险高 |
| Coinbase | 美国最大合规 CEX | 美国 | 合规为核心优势；机构托管强 |
| OKX | 全球前三 | 塞舌尔/香港 | 中文用户基础强 |
| Bybit | 衍生品强 | 迪拜 | 2024年黑客事件后影响力下降 |
| Kraken | 欧美合规 | 美国 | 欧洲市场强，保守经营 |

### DeFi 协议

| 协议 | 类型 | 网络 | TVL（参考级别） |
|------|------|------|----------------|
| Aave | 借贷 | 多链 | 大型（数十亿 USD） |
| Uniswap | DEX AMM | Ethereum+多链 | 最大 DEX |
| MakerDAO/Sky | 稳定币 DAI | Ethereum | DAI 最大 CDP |
| Lido | 流动性质押 | Ethereum | 最大 ETH 质押协议 |
| Curve | 稳定币 DEX | 多链 | 稳定币交换基础设施 |

### 稳定币

| 稳定币 | 发行方 | 类型 | 流通量级 |
|--------|--------|------|----------|
| USDT | Tether | 法币支撑 | 最大（1000亿+ USD） |
| USDC | Circle | 法币支撑（合规） | 第二大 |
| DAI/USDS | MakerDAO | CDP 超额抵押 | 去中心化代表 |

---

## 6. 技术趋势

1. **比特币现货 ETF 的机构化效应：** BTC/ETH 现货 ETF 获批，机构配置加速；BlackRock IBIT 成为最快达到 100 亿美元 AUM 的 ETF
2. **Layer 2 大规模成熟：** Arbitrum、Optimism、Base（Coinbase）的 TVL 和用户数超越许多 L1；ZK rollup 技术加速落地
3. **RWA（现实世界资产）代币化：** BlackRock BUIDL 基金上链；国债代币化 TVL 快速增长
4. **AI × Web3：** AI 代理自主进行链上交易；AI 预测市场；Bittensor 等 AI 激励网络
5. **比特币生态扩展：** Ordinals/Inscriptions、Runes、比特币 L2 争议中发展
6. **稳定币监管清晰化：** 美国 GENIUS Act 推进稳定币监管框架；Circle 拟 IPO

---

## 7. 常见分析误区

1. **混淆加密市场总市值与 DeFi TVL** — 前者是持仓市值，后者是链上实际部署资本，两个完全不同的指标
2. **将中国禁令等同于零参与** — 中国资金通过香港、新加坡、离岸通道仍活跃参与；数字人民币是独立赛道
3. **TVL 增长=价值增长** — TVL 会因底层资产价格上涨而自动增大，需要看真实用户活动（协议收入、交易量）
4. **忽视 Glassnode 等链上数据** — 链上数据是 Web3 分析的核心，不看链上数据等于"闭眼分析"
5. **将监管合规企业与非合规企业等同对待** — Coinbase 与 Binance 的监管风险档次完全不同
6. **MVRV 等指标的局限性** — 短周期内链上指标噪音大，需要在月级别及以上使用才有统计意义
7. **忽略流动性风险** — DeFi 协议 TVL 高不等于流动性稳定，极端行情下清算和流动性危机可以很快发生
