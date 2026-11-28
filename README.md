> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# DeepSeek HARNESS Quant

A natural-language-driven A-share quant system. Low frequency. Human judgment + a hard-coded engine + data as the arbiter.

The AI does not predict individual stocks. This is a hard constraint, not an option.

```
驱动层  语言模型        控制 · 挖因子 · 审计 · 牛散蒸馏
执行层  写死引擎        评分 · 回测 · 风控 · 扫描（确定性 Python，可复现）
事实层  数据系统        PIT · T+1 · 覆盖率分年核查（可证伪）
```

## Getting Started

New users should go straight to [One-click deployment](docs/一键部署.md). Once the AI API is connected, the AI wizard handles the data sources, configuration, and validation for you — there's no need to read the rest of this page.

## Connecting the DeepSeek API

Once the API is connected, the language model takes over the driver layer. Control, factor mining, auditing, and modding all unlock. Without it, you get only the hard-coded engine — no AI.

**Prerequisite**: The full package (zip) ships with the HARNESS runtime built in; the single-file build (exe) does not include HARNESS, so the AI console is unavailable there. The system needs Node.js 18+ (https://nodejs.org). If it's missing, HARNESS is skipped automatically and the quant system runs as usual.

**Fastest path**: Double-click `接入API.cmd`, paste your Key, and it writes and verifies it for you.

```bash
# 1. 获取 Key
#    https://platform.deepseek.com/api_keys

# 2. 复制凭据模板，填入 Key（或直接用接入API.cmd）
copy harness\home\.credentials.yaml.example harness\home\.credentials.yaml
#    编辑 .credentials.yaml：
#    DEEPSEEK_API_KEY: sk-<your-key>

# 3. 启动（打印「启动 DeepSeek HARNESS」即集成成功）
python launcher.py
#    http://127.0.0.1:8787/control
```

Once connected, just talk to it:

- **Control the system**: send "1" to trigger autonomous progression (audit / repair / archive — the system evolves on its own)
- **Mine factors**: say "research retail-sentiment quantification" — the AI breaks down the hypothesis → generates factors → runs nine-step validation → admits to the pool or falsifies
- **Audit**: ask the AI to self-check for look-ahead bias, coverage, collinearity, and overfitting
- **Veteran traders**: pick stocks through conversations with 7 veteran-trader personas; decisions are automatically logged into the forward pool for validation
- **Modding**: dynamic Cordis plugin hot-reload — change system behavior at runtime, no recompile

For other data sources (Tushare etc.), connect the AI API first and let the AI walk you through them. The core logic: hook up the AI's API, and the AI helps you hook up everything else.

## Architecture

| Module | Responsibility |
|---|---|
| data/ | Data fetching + local cache + Point-in-Time (cache.py is the only read interface) |
| factors/ | Factor engine + opportunity scanning + forward pool (five pools, T+1/5/20/60 validation) |
| strategy/ | Decision chain (L0 timing → L2 Pitch approval → T+1 execution) + portfolio construction |
| risk/ | Seven risk controls (data audit / factor health / FRC landmine screening / Beneish / auction / single-factor / L0 gating) |
| backtest/ | Backtest engine (T+1 open / limit-up board filtering / cost model / conclusion grading) |
| etf/ | ETF mapping (strategy exposure → tradable allocation) |
| deck/ ui_v2/ | Web decision console (9 pages, zero hardcoding on the front end) |
| harness/ | DeepSeek HARNESS runtime (AI console / veteran-trader bridge / dynamic plugins) |
| config/ | Strategy registry / ETF pools / thresholds — fully config-driven, with .example templates |

## Factors

123+ factors, all empirically validated locally on A-shares (PIT / T+1 / by year). Nine-step admission; 17+ falsification records on file.

| Dimension | Examples | Empirical |
|---|---|---|
| Turnover | turn_mid_prox / turnover / turn_std20 | turn_mid_prox ICIR 0.87 |
| Low volatility | lowvol / std20 / downside_vol | mainstay of the defensive core |
| Reversal | reversal20 / o2c intraday reversal family | limup_ex_5 ICIR 1.24 |
| Liquidity | amihud | 0.43, long-short Sharpe 1.12 |
| Lottery/skewness | max_ret20 / skew20 / rmax | max_ret20 0.64 |
| Amplitude/momentum | amp20 / open_prem_20 | open_prem_20 0.96 |
| Fundamental low-frequency | f_score / sue / accruals / asset_growth / bp | f_score 120-day 0.49 |
| Short-term limit moves | limit_up_* / consec_limit_down | limit-down landmine screening 0.97 |
| Institutional behavior | lhb_jg_cnt_20 / shebao_chg | lhb 0.90 |
| Industry level | ind_crowd_60 / ind_rs_20 | crowding 0.30 |
| Alpha101 | alpha015 / alpha050 / alpha006 / alpha003 / alpha044 | alpha015 0.76 |

Sources: academic replication · open-source strategy reimplementation · event-driven empirical work · veteran-trader distillation · AI auto-mining · institutional capital behavior.

## Skills

12 skill files that package methodology + assets + pitfall notes, loaded by the AI on demand.

- Factor mining: factor-mining-workflow · alpha-gpt-factor-mining · alpha-gpt-researcher · backtest-acceptance
- Veteran-trader distillation: niu-san-distillation + 林园 / 陈小群 / 章盟主 / 赵老哥 / 炒股养家 / 冯柳
- System maintenance: github-maintainer

## Install and Run

```bash
# 源码
pip install -r requirements.txt
python data/demo/build_demo_db.py    # 生成演示数据
python launcher.py                   # deck:8787 + HARNESS:3080

# 单文件
QuantDeck.exe                        # 双击即用，自动开浏览器

# 完整包
DSHQuant-v1.0.9-Release.zip          # 解压即用，含 HARNESS 运行时
```

> **Download note**: Get `DSHQuant-v1.0.9-Release.zip` (the full package, with the HARNESS runtime) from the **Assets** section of the Release page.
> **Do not** download "Source code (zip)" from the bottom of the page — that's the source package, with harness/node_modules excluded, and it has no AI console.
> How to tell: after extracting, if the `harness\node_modules` folder exists, you have the full package; if it doesn't, you grabbed the wrong one.

Requirements: Python 3.10+ (source) / none (exe). The HARNESS console needs Node.js 18+ (optional).

## Data

You obtain the data yourself. The system does not distribute data.

- Market data comes from third parties (Tushare etc.). The repo contains only fetch scripts + synthetic demo data.
- Turnover is missing before 2019; any turnover-based conclusion for periods before 2019 is void.
- Config: `config/params.yaml.example` (Tushare token).

## License

MIT. For research and learning only. Not investment advice.

## Docs
[资产盘点](docs/资产盘点.md) · [架构说明](docs/架构.md) · [一键部署](docs/一键部署.md) · [快速开始](docs/快速开始.md) · [HARNESS 接入](docs/HARNESS接入.md) · [数据说明](docs/数据说明.md) · [分钟数据接入](docs/分钟数据接入说明.md)

更新机制：`scripts/update.py`（manifest 驱动，用户配置保护，应用前自动备份）。


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
