# Fluid Vault 设计文档 
## 1. 项目概述
### 1.1 背景与定位

Fluid Vault 是一个纯链上的、自适应（Adaptive）流动性管理金库。用户向金库存入资产对（如 WETH/USDC）后获得统一的金库份额代币 fLP，Vault 通过链上 TWAP 预言机获取价格锚点，并结合独立的 Volatility Proxy 计算机制感知市场波动，在 Uniswap V3 的多个费率池以及 IDLE 之间，由外部无许可触发进行动态调整；V2 Adapter 保留在架构中但不参与自动路由。

### 1.2 核心设计原则

- 单一份额层：所有底层头寸统一由 ERC20 份额代币 fLP 代表，fLP 表示用户对 Vault 净资产的比例所有权，资产收益与损失通过 NAV 及对应份额价值体现。

- 多适配器架构：Uniswap V2 和不同费率的 Uniswap V3 Venue 通过统一的 IVenueAdapter 接口进行抽象，核心金库不直接耦合底层 DEX 细节。

- 单一主动 Venue：任意时刻最多只能存在一个主动流动性 Venue；未部署的 WETH 和 USDC 可以保留在 Vault 内作为 IDLE 资产，不视为第二个主动 Venue。

- 全链上自适应引擎：TWAP 价格锚点、Volatility Proxy、风险校验、波动率分档、策略路由及 Rebalance 决策均由智能合约在链上计算。任何外部账户均可触发 Rebalance，但不能指定策略目标或执行参数，不依赖链下 Supervisor 提供策略决策。

- 动态 Tick 区间：V3 采用单头寸形态，以 TWAP 为区间中心、波动率决定区间宽度，不采用 Base + Limit 双头寸。极端波动时撤出主动流动性并转入 IDLE。

- 无许可且经济型再平衡：任何外部 Keeper 均可无许可调用 `rebalance()`。Keeper 仅负责触发交易，不能指定目标 Venue 或任意执行参数。合约通过 Oracle 有效性、Spot/TWAP Deviation、波动率分档、冷却时间控制调仓。

- 比例返还：用户按照提款时属于用户的 WETH 和 USDC 资产比例获得两种资产，不包含 Keeper Reward Reserve，不执行内部 Swap。

- 严格权限边界：Guardian 仅负责紧急暂停；Timelock 负责协议配置和参数管理；Keeper 仅拥有无许可调仓触发 Rebalance。任何单一角色均不得任意转移用户资产或修改用户 fLP 份额。

## 2. 核心业务逻辑
### 2.1 资产与份额记账
#### 2.1.1 资产语义与价格标准

- Vault 内部固定语义：`WETH`、`USDC`。
- 估值价格统一定义为：`P = USDC per 1 WETH`。
- 所有资产数量和价格在参与 NAV、存款及提款计算前，必须完成 decimals 归一化，统一使用内部计价精度。

#### 2.1.2 总资产与 NAV

Vault 的用户资产仅包括：IDLE 余额：Vault 内未部署的 WETH 和 USDC；唯一主动 Venue 中的底层资产本金：ActiveVenueWETH / ActiveVenueUSDC。

用户资产总量：
> $ UserTotalWETH = IdleWETH + ActiveVenueWETH $

> $ UserTotalUSDC = IdleUSDC + ActiveVenueUSDC $

用户净资产价值（NAV）：
> $ NAV_{user} =  \left\lfloor \frac{UserTotalWETH \times P}{1e18} \right\rfloor + UserTotalUSDC $
   
不引入借贷或杠杆负债，因此初始设计中：`TotalLiabilities = 0`

Keeper Reward Reserve： 独立记账的 USDC 奖励储备，不计入用户 NAV，不属于用户可赎回资产。

估值使用经过有效性检查的 TWAP，而不是瞬时 Spot Price，降低存款定价和份额计算受到短时价格操纵的风险。

#### 2.1.3 成对存款

用户必须同时存入 WETH 和 USDC，不支持单币存款。
存款前，若存在活跃 Venue，先调用 collectFees() 并按 2.6.1 分账，确保未领取手续费归属存款前份额。
首次存款时，由初始化参数确定初始资产价值比例。
后续存款时，以存款前 Vault 的实际 WETH 和 USDC 资产价值比例（UserTotalWETH / UserTotalUSDC，不含 Keeper Reward Reserve）作为存款基准。

存款价值：
> $ DepositValue = amountWETH \times P + amountUSDC $

其中：
> $ DepositValueWETH = amountWETH \times P $

> $ DepositValueUSDC = amountUSDC $

用户存入的两种资产价值比例与当前用户资产价值比例的偏差，必须在协议预设的 depositRatioToleranceBps 内；超出直接 revert。用户通过 minShares 保护份额定价，但不得放宽协议比例容差。

#### 2.1.4 fLP 份额计算
fLP 是代表 Vault 用户净资产比例所有权的单一 ERC20 份额代币。
所有份额计算统一使用内部 18 位 USDC 计价精度，使用全精度乘除并向下取整。

首次存款（totalSupplyBefore == 0）：
> $ shares = depositValue $

即初始份额价格按统一内部精度 1:1 发行；首次存款必须满足初始化资产比例和最小存款要求；NAV 使用内部用户资产账本计算，直接向 Vault 转账的意外资产不计入 NAV。

后续存款（totalSupplyBefore > 0）：
> $ shares = \left\lfloor \frac{depositValue \times totalSupplyBefore}{NAVBefore} \right\rfloor $

- totalSupplyBefore：存款前 fLP 总供应量。
- NAVBefore：存款前 Vault 净资产价值。
- depositValue 与 NAVBefore 使用同一内部 18 位精度。

仅当 NAVBefore > 0 时执行后续存款公式；若 NAVBefore == 0 且 totalSupplyBefore > 0，revert。

#### 2.1.5 提款资产计算
用户销毁 fLP 后，按照提款前 Vault 实际 WETH 和 USDC 总资产比例获得两种资产。

提款前，若存在活跃 Venue，先调用 collectFees() 并按 2.6.1 分账；随后活跃 Venue 按本次提款份额比例部分撤出，调用：

> `removeLiquidityByShares(Shares_withdraw, totalSupplyBefore)`

IDLE 资产按同一份额比例直接返还。实际可返还资产不足时整笔 revert。

> $ WithdrawWETH = \left\lfloor \frac {UserTotalWETH \times Shares_{withdraw}}{totalSupplyBefore}  \right\rfloor$

> $ WithdrawUSDC = \left\lfloor \frac {UserTotalUSDC \times Shares_{withdraw}}{totalSupplyBefore}  \right\rfloor$

- $Shares_{withdraw}$：用户本次准备销毁的 fLP 数量。
- totalSupplyBefore：提款交易执行前，fLP 的总供应量。
- 公式结果按内部 18 位精度计算并向下取整；USDC 实际转账前需从内部 18 位换算回 USDC 原生 6 位并向下取整。

- 不支持单币提款。
- 提款不包含 Keeper Reward Reserve。
- WithdrawWETH / WithdrawUSDC 计算向下取整
- 实际可返还资产不足时整笔 revert。
- 不执行任何内部 Swap，避免提款过程引入 Swap 滑点及相关三明治攻击面。
- 提款按照提款前 Vault 实际资产组合比例返还 WETH 和 USDC。
- `withdraw` 永远不受 `whenNotPaused` 限制。

### 2.2 TWAP 与 Volatility Proxy 引擎
Fluid Vault 使用 TWAP 作为平滑价格锚点，并通过独立的 Volatility Proxy 衡量近期价格变化程度。
采用 Uniswap V3 `observe()` 提供的历史 Tick 累积数据，将 30 分钟窗口划分为 6 个连续 5 分钟子窗口，通过相邻子窗口平均 Tick 的绝对变化构建链上波动率代理指标。

#### 2.2.1 TWAP 计算
TWAP 使用 Uniswap V3 observe() 获取指定时间窗口内的 Tick 累计值：

> $ avgTick = \frac {tickCumulatives_{now} - tickCumulatives_{past}}{period} $

- $tickCumulative_{now}$：当前时刻的 Tick 累计值。
- $tickCumulative_{past}$：TWAP 窗口起点的 Tick 累计值。
- period：TWAP 时间窗口，单位为秒。

period = 1800s（30 分钟），作为价格估值锚点及 V3 Tick 区间中心。
平均 Tick 必须采用负数安全的向下取整（floor division），避免 Solidity 整数除法向零截断造成偏差。

#### 2.2.2 Spot/TWAP Deviation
Spot/TWAP Deviation 用于衡量当前即时价格相对于 TWAP 价格锚点的偏离程度：

> $ DeviationBps = \frac {∣SpotPrice − TWAPPrice∣}{TWAPPrice} \times 10000 $

- SpotPrice：当前 Pool 的即时价格。
- TWAPPrice：指定窗口计算得到的时间加权平均价格。
- DeviationBps：即时价格相对于 TWAP 的偏离程度，以 BPS 表示。

maxDeviationBps = 300，仅用于 Oracle 异常检测和 Rebalance 前置否决，不作为市场波动率指标。

#### 2.2.3 Volatility Proxy
使用 30 分钟观察窗口，将其划分为 6 个连续的 5 分钟子窗口，通过相邻子窗口的平均 Tick 变化计算 Volatility Proxy。

初始配置：

volatilityWindow = 1800s（30 分钟）。
volatilitySubWindow = 300s（5 分钟）。
volatilitySampleCount = 6（6 个连续子窗口）。

通过 Uniswap V3 `observe()` 获取各时间点的 Tick Cumulative，并计算每个子窗口的平均 Tick：

> $ T_i=\frac{C_{i+1} - C_i}{300} $

- $ C_i $ ：对应时间点的 Tick Cumulative。
- $ T_i $：第 i 个 5 分钟子窗口的平均 Tick。
- 6 个子窗口产生 6 个平均 Tick 值。

计算相邻子窗口平均 Tick 的绝对变化：
> $ VolatilityProxyTicks = \frac{1}{5} \sum_ {i=1}^{5}|T_{i+1} - T_i| $

换算为近似 BPS：
> $ VolatilityProxyBps \approx VolatilityProxyTicks  $

由于 Uniswap V3 每个 Tick 对应约 1 bp 的价格变化，因此该指标是近似的价格移动代理指标，不等同于标准对数收益率标准差或 Realized Volatility。

该指标仅用于 Adaptive Engine 的策略分档，不用于 NAV 估值或存款份额计算。

Oracle Engine 使用两个时间窗口：TWAP 1800s 用于估值与 Tick 中心；Volatility Proxy 使用 1800s 窗口内的 6 个 300s 连续子窗口。

#### 2.2.4 Oracle 异常与 Rebalance 否决

当 Oracle 数据不可用、历史 Observation 不足、价格无效或偏差超过配置阈值时：

- 禁止普通 Rebalance。
- 禁止依赖无效 Oracle 价格计算存款份额，`deposit()` 必须 revert。
- `withdraw()` 仍然允许执行，不依赖 Oracle 价格决定应返还的 WETH 和 USDC 数量。
- Volatility Proxy 无法计算或历史数据不足时，不得将其默认视为低波动。
- 不得使用不完整的子窗口数据替代完整的 30 分钟观察窗口。

### 2.3 波动率分档

根据链上波动率分档映射候选策略（阈值初始值，可在 Fork 测试后校准）：

| 波动率档位 | 初始阈值  | 策略含义 | 推荐 Venue  |
| --------   | ------    | -----  | -----  | 
| LOW | 待校准 |  近期价格移动较小 |  V3_500（0.05%） |
| NORMAL | 待校准 | 近期价格移动适中 | V3_3000（0.30%） |
| HIGH | 待校准 |  近期价格移动较大 |  V3_10000（1.00%） |
| EXTREME | 待校准 | 不再承担主动做市风险 |  IDLE |

**V2 Venue 路由规则**

合约虽然支持 Uniswap V2 Adapter，但 V2 暂不纳入 Adaptive Engine 的自动波动率路由候选。
合约自动策略优先根据 TWAP 与 Volatility Proxy，在不同 Uniswap V3 Fee Tier 之间进行选择。
V2 Adapter 保留在系统架构中，但在自动策略中不主动选择 V2。
未来如需将 V2 纳入自动路由，必须先定义并验证其选择条件，包括流动性深度、交易费用、预期手续费收入、无常损失风险及相对于 V3 的策略收益，并通过历史行情回放和安全评估后再启用。

### 2.4 V3 动态 Tick 规则（单头寸）
 
1. Tick 中心：取 TWAP 反算出的平均 tick `（tickCenter = twapTick）`，不使用 slot0 瞬时 tick。

| 波动率档位 | halfWidthTicks  | 对应推荐 Venue | tickSpacing | 
| --------  | --------    | -------  |  -------  | 
| LOW       | 200        |     V3_500（0.05%） |  10 |
| NORMAL    | 500       |   V3_3000（0.30%） | 60 |
| HIGH      | 1500      |   V3_10000（1.00%） |  200 |
| EXTREME   | 不建仓      | IDLE  |   ——   |

- tickCenter 使用 1800 秒 TWAP Tick。
- halfWidthTicks 由 Volatility Proxy 档位查表决定。
- Keeper 不得传入 Tick 参数。

2. 对齐取整：必须对齐到目标池子的 `tickSpacing`：

> $ tickLower =  \left\lfloor \frac{tickCenter - halfWidthTicks}{tickSpacing} \right\rfloor \times tickSpacing $

> $ tickUpper = \left\lceil \frac{tickCenter + halfWidthTicks}{tickSpacing} \right\rceil \times tickSpacing $

- 对齐结果必须限制在 Uniswap V3 合法 Tick 边界内，并继续满足目标池 tickSpacing 约束；同时保证 tickLower < tickUpper。
- 若边界限制后无法形成有效区间，不得强制建立 V3 Position；应按规则 revert，或保持/转入 IDLE，保留资产在 Vault。

3. 极端行情：波动率进入 EXTREME 时不继续扩宽 V3 区间，而是撤出并转入 IDLE。

### 2.5  Rebalance执行流程

#### 2.5.1 单一主动 Venue 约束

- 任意时刻最多只能存在一个主动流动性 Venue。
- `activeVenue == IDLE` 时，不得存在任何主动 LP Position。
- `activeVenue != IDLE` 时，只允许该 Venue 存在主动 Position，不得同时存在其他 V2 或 V3 Fee Tier Position。
- 未部署的 WETH 和 USDC 可保留在 Vault 内作为 IDLE 资产，不视为第二个主动 Venue。
- Rebalance 成功后，旧 Venue Position 必须完全退出，新 Venue Position 才能建立；不得遗留未关闭的旧 Position 或未记账资产残留。
- 若旧 Position 已安全退出但无法建立有效新 Position，允许保持 `activeVenue = IDLE`，全部资产保留在 Vault。

#### 2.5.2 Rebalance 前置条件

以下条件为普通 Rebalance 的前置检查，任一必要条件不满足时回滚。

| 校验项 | 条件 | 说明 |
|--------|------|------|
| 冷却时间 | `block.timestamp >= lastRebalance + minCooldown` | `minCooldown = 1800s` |
| Gas 价格 | `tx.gasprice <= maxGasPrice` | `maxGasPrice` 按部署链配置 |
| Oracle 有效性 | TWAP 与 Volatility Proxy 可正常计算，历史 Observation 覆盖 1800s | 否则禁止普通 Rebalance |
| Spot/TWAP 偏差 | `DeviationBps <= maxDeviationBps` | `maxDeviationBps = 300` |
| 波动率 Proxy | 6 个 300s 子窗口数据完整，不得用不完整子窗口替代 | 无法计算时不得默认低波动 |
| 目标 Venue | 由合约内部根据 TWAP、Volatility Proxy 计算 | Keeper 不得传入目标 Venue 或 Tick 参数 |
| Rebalance 触发条件 | `recommendedVenue != activeVenue`或当前 V3 Position 已出界 | 满足任一即可触发；Position 在区间内且 Venue 未变时不得因一般 TWAP 波动重复部署 |

**补充说明：**
- 同 Venue 出界重部署时，目标 Venue 仍为当前 Venue；合约按 2.4 重新计算 TWAP Tick 中心与 halfWidthTicks，先完全退出旧 Position，再建立新 Position。Spot Tick 仅用于判断是否出界，不作为新 Tick 中心。
- Rebalance 前若存在活跃 Venue，先 collectFees() 并按 2.6.1 分账；NAV 快照在分账后计算。

#### 2.5.3 禁止事项

- 禁止调用者指定目标 Venue。
-rebalance() 不接受任意目标策略参数，目标由合约内部根据 TWAP、Volatility Proxy、冷却时间计算。
- 禁止调用者指定任意 Router、任意 Swap Path、任意 Tick 参数。
- 禁止在暂停状态下执行 Rebalance。
- withdraw() 不得受到 whenNotPaused 限制。

### 2.6 Keeper 激励机制
任何外部账户均可调用 rebalance()，目标策略由合约内部计算和验证；Keeper 仅拥有触发权，不拥有策略决策权。

奖励来源：仅从已实现 USDC 手续费形成的独立奖励储备中支出，不动用用户本金。
交易 Gas 由调用者 Keeper 先行自付，协议不代付。

#### 2.6.1 Keeper Reward Reserve（奖励储备）
Reserve 以 USDC 计价并独立记账，表示当前可用于 Keeper 奖励的余额 AvailableRewardReserve。

来源：仅来自实际 `collectFees()` 到账的已实现 USDC 手续费，按 rewardReserveShareBps 比例划入。

当实际收到 feeUSDC 时：

> $ ReserveContribution = feeUSDC \times \frac {rewardReserveShareBps} {10000} $

> $ UserFeeUSDC = feeUSDC - ReserveContribution $

- rewardReserveShareBps：划入 Reserve 的比例，基点表示，由协议治理/部署配置，必须满足 0 <= rewardReserveShareBps <= 10000。
- ReserveContribution：本次分账中从已实现 USDC 手续费划入 Keeper Reward Reserve 的 USDC 数量；
- UserFeeUSDC：本次分账中保留给用户的 USDC 手续费数量，计入 UserTotalUSDC 和用户 NAV。
- feeUSDC 已实际到账 Vault；分账仅改变内部账本归属，不改变实际 USDC 总余额。
- 计算使用全精度乘除并向下取整。

WETH 手续费不进入 Reserve，全部计入用户资产。
只有实际到账的 USDC 手续费才参与分账；未领取手续费不得预先划入 Reserve。
冷启动可由 Timelock 或外部地址通过独立的 fundRewardReserve() 捐赠 USDC 进入 Reserve，必须与用户资产账本隔离。
用户 USDC/WETH 本金不得进入 Reserve。
奖励支付只能减少 AvailableRewardReserve，不得减少用户资产或从用户本金补足。
调仓失败或回滚不发奖励。
同一笔调仓不可重复领取。

#### 2.6.2 Gas 补偿

Keeper 奖励由 Gas 补偿和基础奖金组成，受 AvailableRewardReserve 和 MaxRewardPerRebalance 双重约束。

概念公式：

$ GasCompensation = \min(EstimatedGasCostInUSDC, MaxGasCompensation) $

- EstimatedGasCostInUSDC = tx.gasprice × GAS_ESTIMATE:按参考价格换算为 USDC
- MaxGasCompensation：协议治理设置的单次 Gas 补偿上限。

MaxGasCompensation、BaseBounty、MaxRewardPerRebalance 均以 USDC 计价。

#### 2.6.3 基础奖金

基础奖金采用固定金额：
> $ BaseBounty = ConfiguredBaseBounty $
   
- ConfiguredBaseBounty：协议治理设置的固定基础奖金。
BaseBounty 由协议治理设置固定金额，并受到参数上限约束，不按照 Vault NAV 或总资产规模的比例计算。

#### 2.6.4 奖励

> $ Reward = \min(GasCompensation + BaseBounty,  AvailableRewardReserve,MaxRewardPerRebalance) $

- GasCompensation：受单次上限约束的 Gas 估算补偿
- BaseBounty：固定基础奖金
- AvailableRewardReserve：当前实际可用的奖励储备
- MaxRewardPerRebalance：单次奖励绝对上限

Gas 补偿是 Keeper 奖励的组成部分之一，用于估算并补贴调用者 Gas 成本。
AvailableRewardReserve = 0 时允许 Reward = 0，不得阻断 Rebalance。奖励支付后扣减 AvailableRewardReserve，不得从用户本金或用户 NAV 补足。

## 3. 系统架构

| 模块 | 核心职责 |
|---|---|
| `FluidVault.sol` | 份额记账与 NAV 计算、成对存取款、单一主动 Venue 状态机、Rebalance 流程控制、用户 NAV 损失/资产完整性等不变量校验、Keeper Reward Reserve 独立分账与奖励发放、Pausable 暂停控制 |
| `TWAPOracle.sol` | 读取 Uniswap V3 Pool 的 `observe()` 与 `slot0()`，计算 1800s TWAP、瞬时价格、Spot/TWAP DeviationBps，以及基于 6 个 300s 子窗口的 `VolatilityProxyBps`，并提供 Oracle 数据有效性检查 |
| `IVenueAdapter.sol` | 统一流动性接口：支持部分/全部部署的 `addLiquidity`（返回实际使用数量）、按比例退出的 `removeLiquidityByShares(sharesWithdraw, totalSupplyBefore)`、`removeLiquidity`、`collectFees`、`getPositionValue`、`hasPosition` 、`isOutOfRange`、`getPositionStatus` 及资产余额查询  |
| `UniswapV2Adapter.sol` | 对接 V2 Router，执行添加/按比例或全部移除流动性、回收底层资产并设置最低到账保护 |
| `UniswapV3Adapter.sol` | 管理单个 V3 NFT 头寸，按传入的 TWAP 中心与半宽对齐 `tickSpacing` 计算 `tickLower/tickUpper`，处理 `mint / decreaseLiquidity / collect / burn`、部分撤出及最低到账/最大支出保护 ，并提供 `isOutOfRange()` / `getPositionStatus()` 供 Vault 判断出界触发 |
| `VaultMath.sol / TickMath` | NAV、份额、精度归一化、`mulDiv` 全精度乘除、负数安全 `floorDiv/ceilDiv`、Tick 区间对齐等纯数学逻辑 |

## 4. 安全模型与风险控制
### 4.1 核心不变量

1. 份额不变

`totalSupplyAfter == totalSupplyBefore`

Rebalance 不得铸造或销毁 fLP，不得改变用户的份额比例。

2. 价值损失受控

Rebalance 执行前后，Vault 使用相同 Oracle 价格和统一资产精度计算用户 NAV，确保调仓过程中的资产价值损失不超过协议允许范围。

> $ actualValue >= expectedValue \times \frac{10000 - maxRebalanceLossBps} {10000} $

- expectedValue：Rebalance 前 Vault 用户 NAV。
- actualValue：Rebalance 完成后 Vault 用户 NAV。
- maxRebalanceLossBps：允许的最大调仓价值损失比例。

3. 资产核算完整性

Vault 的全部资产必须能够被完整核算，不允许存在未登记或重复计入的资产。

资产至少分为：

- IDLE：Vault 持有的未部署 WETH 和 USDC。
- Active Position：当前主动 Venue 中的流动性资产。
- Keeper Reward Reserve：独立于 fLP 用户资产的 Keeper 奖励储备。

UserTotalWETH / UserTotalUSDC 不包含 Keeper Reward Reserve。

若 Reserve 与用户资产由同一 Vault 地址持有，必须通过独立账本隔离，不得直接用 USDC.balanceOf(vault) 作为用户可赎回资产总额。

实际 USDC 余额应满足：
> $ USDC.balanceOf(vault) \times 1e12 \ge IdleUSDC_{user} + AvailableRewardReserve $

> $ WETH.balanceOf(vault) \ge IdleWETH_{user} $

奖励支付后 `AvailableRewardReserve >= 0`，且用户可赎回资产不因奖励支付而减少。

IDLE 余额允许在任何非 IDLE 状态下存在，不得要求 Vault 的 WETH 和 USDC 余额必须为零。
Keeper Reward Reserve 不得重复计入 fLP NAV。

4. 单一主动 Venue

任意时刻主动 Venue Position 数 ≤ 1。
activeVenue == IDLE 时数量为 0。
Rebalance 成功后旧 Position 必须已完全退出。

### 4.2 攻击向量与缓解

| 攻击向量 | 缓解措施 |
|---------|---------|
| 重入攻击 | 所有状态变更函数加 nonReentrant；遵循 Checks-Effects-Interactions |
| 预言机操纵 | 使用 TWAP 作为价格锚点和估值基准，使用独立 Volatility Proxy 进行策略分档；Spot/TWAP 偏差超限直接否决普通 Rebalance。 |
| 三明治攻击 | Rebalance 前后用户 NAV 快照校验，跌幅超过 maxRebalanceLossBps 整笔回滚；Adapter 层设置 amountMin 辅助保护；不做调仓 Swap，减少可被夹的主动交易面 |
| Griefing / 刷单 | Rebalance 仅在满足策略切换或 V3 Position 出界等有效触发条件时执行；奖励仅在成功后支付，受独立 Reserve 余额及单次奖励上限约束。 |
| 舍入/粉尘攻击 | 份额铸造与提款资产计算统一向下取整（对 Vault 有利方向）；首笔最小存款；提款按实际余额比例计算 |

### 4.3 decimals 与精度口径

| 项目 | 精度/口径 |
|------|----------|
| WETH | 18 decimals |
| USDC | 6 decimals |
| fLP | 18 decimals |
| Oracle Price `P` | 1e18，表示 `USDC per 1 WETH` |
| NAV / 内部计价精度 | 1e18 |
| Keeper Reward Reserve 账本 | 内部统一 18 位精度；实际 USDC 转账时换算回 6 位 |
| BPS 参数 | 整数基点，`10000 = 100%`（`1 bps = 0.01%`） |





