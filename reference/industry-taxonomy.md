# Fintech 行业分类与边界

## 五大垂直赛道

### 1. 支付（Payments）
**核心定义：** 涉及资金转移、结算、清算的产品与服务

**细分赛道：**
- 移动支付（Mobile Payments）：支付宝、微信支付、Apple Pay
- 跨境支付（Cross-border Payments）：SWIFT、Wise、Airwallex
- 收单（Acquiring）：银联、Stripe、Adyen、Square
- 支付网关（Payment Gateway）：Braintree、PayU
- B2B 支付：账期管理、企业支付、供应链金融
- 实时支付基础设施（RTP）：央行数字货币（CBDC）、FedNow、UPI

**边界说明：**
- 含：支付清结算、数字钱包、POS 机具、支付中间件
- 不含：纯贷款产品（→消费金融）、纯保险（→保险科技）

**中国市场关键玩家：** 支付宝（蚂蚁集团）、财付通（腾讯）、银联、银行系聚合支付
**全球关键玩家：** Visa、Mastercard、PayPal、Stripe、Adyen、Square（Block）

**归属规则：** 一家公司如果支付业务是其核心收入来源（>40%），归入支付垂直。

---

### 2. 消费金融（Consumer Finance）
**核心定义：** 面向个人消费者的借贷、理财、信用产品

**细分赛道：**
- 消费贷/信用贷：蚂蚁借呗、京东白条、美团借钱
- 先买后付（BNPL）：Klarna、Affirm、Afterpay
- 数字银行（Neobank）：Nubank、Revolut、N26、微众银行、网商银行
- 个人理财（WealthTech）：蚂蚁基金、天天基金、Robinhood
- 信用评分（Credit Scoring）：芝麻信用、百行征信

**关键指标：** AUM（资产管理规模）、NPL ratio（不良贷款率）、贷款余额、获客成本（CAC）、利差（NIM）

**中国市场监管重点：** 互联网贷款管理办法、联合贷款模式监管、助贷平台

---

### 3. 保险科技（Insurtech）
**核心定义：** 利用科技手段改造保险产品设计、销售、理赔的企业

**细分赛道：**
- 数字保险公司：众安保险、Lemonade、Root Insurance
- 保险中介/比价平台：水滴筹、慧择保险、Policygenius
- UBI 车险（Usage-Based Insurance）
- 嵌入式保险（Embedded Insurance）
- 理赔自动化

**关键指标：** 综合成本率（COR）、赔付率（Loss Ratio）、保费规模（GWP）

---

### 4. 证券科技（Wealthtech / Capital Markets Tech）
**核心定义：** 面向零售或机构投资者的证券交易、财富管理科技平台

**细分赛道：**
- 零售证券经纪：富途证券、老虎证券、Robinhood、Interactive Brokers
- 智能投顾（Robo-advisor）：Betterment、Wealthfront、招商摩羯
- 量化交易/算法交易平台
- ESG 数据与分析
- 机构金融科技（RegTech、报告自动化）

**关键指标：** AUM、活跃用户数、ARPU、佣金率

---

### 5. Web3 / 数字资产（Web3 / Digital Assets）
**核心定义：** 基于区块链的金融协议、数字资产及去中心化金融

**细分赛道：**
- 加密货币交易所（CEX）：Binance、Coinbase、OKX
- 去中心化金融（DeFi）：Uniswap、Aave、MakerDAO
- 稳定币（Stablecoins）：USDT、USDC、DAI
- NFT / 数字藏品
- Web3 支付：Circle、Fireblocks
- 区块链基础设施：节点服务商、开发工具
- 央行数字货币（CBDC）：数字人民币（e-CNY）

**关键指标：** TVL（Total Value Locked）、链上交易量、活跃钱包数、Gas 费

---

## 跨垂直公司归属规则

| 公司 | 主垂直 | 次垂直 | 归属说明 |
|------|--------|--------|----------|
| 蚂蚁集团 | 支付 | 消费金融 | 支付宝为核心，但花呗/借呗收入占比持续上升 |
| 腾讯金融 | 支付 | 消费金融 | 微信支付为核心，理财通/微粒贷为辅 |
| 陆金所 | 消费金融 | 证券科技 | 以小微贷款为主 |
| PayPal | 支付 | 消费金融 | BNPL（Pay Later）占比上升但仍以支付为主 |
| Nubank | 消费金融 | 支付 | 起家于信用卡，现扩展至支付 |
| Coinbase | Web3 | — | 纯粹 Web3 |
| Robinhood | 证券科技 | 消费金融 | 起家证券，现扩展至银行账户 |

**规则：** 若公司跨多个垂直，默认归入收入占比最高的垂直；分析时若有必要，加载两个垂直知识库并向用户说明。

---

## 常用术语对照

| 中文 | 英文 | 说明 |
|------|------|------|
| 支付宝 | Alipay | 蚂蚁集团旗下支付产品 |
| 财付通 | Tenpay | 腾讯旗下支付产品 |
| 银联 | UnionPay | 中国银联 |
| 不良贷款率 | NPL Ratio | Non-Performing Loan Ratio |
| 综合成本率 | COR | Combined Operating Ratio |
| 总锁仓价值 | TVL | Total Value Locked |
| 数字人民币 | e-CNY | 央行数字货币 |
| 先买后付 | BNPL | Buy Now Pay Later |
| 助贷机构 | Facilitator/CRO | 消费金融中间平台 |
| 联合贷款 | Co-lending | 银行+平台联合放贷模式 |
