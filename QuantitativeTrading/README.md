# QuantitativeTrading · 量化交易平台

面向个人 / 机构投资者的一站式量化交易平台原型，覆盖 **策略研发 → 回测验证 → 模拟实盘 → 风险监控 → Web 可视化** 全链路。项目采用 TypeScript 编写，由三个独立模块组成：

- **core** —— 量化核心库（策略、回测、因子、组合、风控、交易网关、监控）
- **server** —— Express + WebSocket API 服务，负责回测执行、结果持久化与前端托管
- **client** —— React + Vite 可视化控制台（Dashboard / Backtest / Monitor）

> `core/docs/产品规划.md` 记录了完整的产品规划（原始技术选型为 Python，当前实现已采用 TypeScript / Node.js）。

---

## 功能特性

| 模块 | 能力 |
|------|------|
| 策略框架 | 抽象 `Strategy` 基类，事件回调 `onInit / onBar / onTick / onStop`，内置 `buy / sell` 下单 |
| 回测引擎 | Bar 级事件驱动回测，支持初始资金、手续费率、滑点配置 |
| 绩效分析 | 总收益、年化收益、夏普比率、最大回撤、Calmar 比率、交易次数、交易日数 |
| 因子计算 | SMA、RSI、年化波动率，`FactorRegistry` 统一注册与批量计算 |
| 组合管理 | 等权 / 风险平价分配、组合绩效统计 |
| 风险管理 | 最大持仓、最大回撤规则，规则链 + 熔断开关 |
| 模拟交易 | `TradingEngine` + `SimGateway`，订单撮合、成交回报、账户资金/持仓更新 |
| 实时监控 | `MonitorEngine` 交易日志、权益快照与告警通道（默认控制台） |
| Web 控制台 | 指标卡片、净值曲线、回测参数表单、交易明细、WebSocket 实时事件流 |
| 数据持久化 | 基于 sql.js 的嵌入式 SQLite，回测结果落盘到 `core/data/quant.db` |

---

## 技术栈

| 层 | 技术 |
|----|------|
| 语言 | TypeScript 5/6 |
| 核心库 | Node.js、pino、csv-parse / csv-stringify |
| 后端 | Express 4、ws（WebSocket）、sql.js（SQLite WASM） |
| 前端 | React 19、react-router-dom 7、recharts 3、Vite 8 |
| 测试 | Jest + ts-jest |
| 运行 | ts-node（开发期直接运行 TS） |

---

## 目录结构

```
QuantitativeTrading/
├── core/                        # 量化核心库
│   ├── src/
│   │   ├── common/              # 数据模型、配置、日志、工具函数
│   │   │   ├── models.ts        # Bar/Tick/Order/Trade/Position 等类型与枚举
│   │   │   ├── config.ts        # 单例 Settings（JSON 配置加载）
│   │   │   ├── logger.ts        # 分级日志
│   │   │   └── utils.ts         # 股票代码解析、交易日、时间处理
│   │   ├── strategy/            # Strategy 基类 + StrategyContext（账户/持仓/订单）
│   │   ├── backtest/            # 回测引擎与绩效结果
│   │   ├── factors/             # SMA / RSI / Volatility 因子与注册表
│   │   ├── portfolio/           # 组合权重分配与统计
│   │   ├── risk/                # 风控规则与 RiskManager
│   │   ├── trading/             # 交易网关接口、模拟网关、账户、交易引擎
│   │   ├── monitor/             # 监控与告警
│   │   └── analysis/            # 回测报表打印（Visualizer）
│   ├── examples/                # 均线策略、回测示例、模拟实盘示例
│   ├── tests/                   # Jest 单元测试
│   ├── docs/                    # 产品规划文档
│   ├── data/quant.db            # 回测结果数据库（sql.js 持久化）
│   └── package.json
├── server/                      # API 服务
│   └── src/
│       ├── index.ts             # Express + WebSocket 入口
│       ├── db.ts                # sql.js 初始化与持久化
│       └── routes/backtest.ts   # 回测运行 / 历史接口
└── client/                      # 前端控制台
    └── src/
        ├── App.tsx              # 路由与侧边栏
        └── pages/
            ├── Dashboard.tsx    # 指标卡片 + 净值曲线
            ├── Backtest.tsx     # 回测参数、净值图、成交明细
            └── Monitor.tsx      # WebSocket 状态与实时权益
```

> 三个模块 **各自独立安装依赖**（无根级 workspace），请分别进入目录执行 `npm install`。

---

## 快速开始

### 环境要求

- Node.js ≥ 18
- npm ≥ 9

### 1. 安装依赖

```bash
cd core   && npm install && cd ..
cd server && npm install && cd ..
cd client && npm install && cd ..
```

### 2. 运行测试

```bash
cd core
npm test
```

### 3. 启动后端（开发模式）

```bash
# 二选一：
cd core   && npm run platform          # 内部 cd ../server 后用 ts-node 启动
cd server && npx ts-node src/index.ts  # 直接在 server 启动
```

服务默认监听 `http://localhost:3000`。

### 4. 启动前端（开发模式）

```bash
cd client
npm run dev        # http://localhost:5173，/api 与 /ws 自动代理到 :3000
```

### 5. 生产部署

```bash
cd client && npm run build      # 产物输出到 client/dist
cd ../server && npx ts-node src/index.ts
```

后端会托管 `client/dist`，访问 `http://localhost:3000` 即可。

---

## 使用示例

### 回测（CLI）

```bash
cd core
npm run backtest        # 运行 examples/run_backtest.ts（内置 Mock 行情）
npm run live-sim        # 运行 examples/run_live_sim.ts（SimGateway 模拟实盘）
```

### 自定义策略

继承 `Strategy`，实现 `onBar`，通过 `this.buy / this.sell` 下单：

```ts
import { Strategy } from './src/strategy/base';
import { BarData, Exchange } from './src/common/models';

export class MyStrategy extends Strategy {
  constructor(private fast = 5, private slow = 20) { super(); }

  onBar(bar: BarData): void {
    // 计算均线、产生信号……
    this.buy(bar.symbol, bar.exchange, bar.close, 100);
  }
}
```

### 回测引擎调用

```ts
import { BacktestEngine } from './src/backtest/engine';
import { MaCrossStrategy } from './examples/ma_cross';

const engine = new BacktestEngine({ initialCapital: 1_000_000, commissionRate: 0.0003, slippageRate: 0.0001 });
const result = await engine.run(MaCrossStrategy, bars, 5, 20);
console.log(result.getStats());
```

`getStats()` 返回：`initialCapital / finalEquity / totalReturn / annualReturn / sharpeRatio / maxDrawdown / calmarRatio / totalTrades / tradingDays`。

---

## API 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/api/backtest/run` | 运行回测。Body：`{ symbol, exchange, initialCapital, fastPeriod, slowPeriod }`（当前行情为随机生成） |
| `GET`  | `/api/backtest/history` | 返回最近 20 条回测历史记录 |
| `WS`   | `/` (同端口) | WebSocket 实时推送，连接后返回 `{ type: 'connected' }`；服务端可通过 `broadcast()` 广播 |

### 数据库表（`core/data/quant.db`）

- `strategies` —— 策略定义（id、name、code、created_at）
- `backtest_results` —— 回测汇总（初始资金、期末权益、收益率、夏普、最大回撤、交易数等）
- `trades` —— 逐笔成交明细

---

## 核心模块速览

- **StrategyContext**（`core/src/strategy/context.ts`）：维护现金、持仓、订单、成交与权益曲线，计算总权益、持仓均价。
- **BacktestEngine**（`core/src/backtest/engine.ts`）：逐 Bar 驱动策略，`popPendingOrders` 撮合并计入滑点与手续费。
- **FactorRegistry**（`core/src/factors/index.ts`）：默认注册 `SMA(5)`、`SMA(20)`、`RSI(14)`、`Volatility(20)`。
- **RiskManager**（`core/src/risk/manager.ts`）：`MaxPositionRule`、`MaxDrawdownRule`，支持熔断开关。
- **TradingEngine / SimGateway**（`core/src/trading/`）：实时交易闭环，模拟网关即时成交并回报。
- **PortfolioAllocator**（`core/src/portfolio/index.ts`）：`equal` / `risk_parity` 两种权重方案及 `portfolioStats`。
- **MonitorEngine**（`core/src/monitor/monitor.ts`）：交易日志、权益快照、`AlertManager` 多渠道告警。

股票代码工具 `parseStockCode` 支持 `6xxxxx→SHH`、`0/2/3xxxxx→SHZ`、`4/8xxxxx→BJ`，并识别 `.SH / .SZ / .BJ` 后缀。

---

## 开发路线（摘自产品规划）

| 阶段 | 内容 | 状态 |
|------|------|------|
| Phase 1 | 基础架构 & 数据（数据源、存储、配置/日志） | 部分（配置/日志/存储已完成，真实行情接入待补） |
| Phase 2 | 策略接口 + 回测引擎 + 绩效分析 + 可视化 | 已实现核心能力 |
| Phase 3 | 券商对接 + 实盘交易（QMT / PTrade / XTP 等） | 仅提供 `TradingGateway` 接口与模拟网关 |
| Phase 4 | 风控 + 监控告警 | 基础实现（规则链 + 控制台告警） |
| Phase 5 | 因子平台 / 多策略 / 机器学习 / Web UI | Web UI 已具备；因子与组合为初版 |

---

## 说明与限制

- 当前回测与接口使用**随机生成的 Mock 行情**，尚未接入 akshare / tushare / yfinance 等真实数据源。
- `core/requirements.txt` 为早期 Python 规划的遗留文件，当前实现不依赖 Python。
- 回测为 Bar 级、单标的、简化撮合模型；实盘仅提供接口抽象与模拟网关，未对接真实券商。
- 项目无根级 `package.json`，请分别在各子模块安装与运行。

---

## 许可证

暂未指定许可证（内部项目）。
