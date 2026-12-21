<p align="center">
  <img src="dist/posmos-logo.png" alt="POSMOS" width="265">
</p>

# POSMOS

[English](#english) · [简体中文](#简体中文)

## English

**POSMOS is a multi-market operations platform for merchant acquiring and point-of-sale payments.** It gives payment service providers, acquirers and their operations teams a shared view of merchants, stores, terminals, transactions and settlement.

A support agent investigating a payment can trace it to the store and terminal that accepted it. Finance can see how refunds changed the amount due to the merchant and why settlement is on hold. The device team can trace the same terminal through deployment, replacement and repair.

POSMOS draws on **mature, market-tested practices in merchant acquiring and POS operations**. The project will continue to evolve as local payment methods, merchant needs and operational processes change.

> **Current release** · This repository contains an interactive browser prototype with simulated Hong Kong and Thailand data. You can work through approvals, refunds, reconciliation and settlement without connecting to a payment provider. No real payments, refunds or payouts are executed.

### What problems does POSMOS solve?

| Operational question | How POSMOS helps |
| --- | --- |
| A merchant passed review. Can a store start taking payments? | Check the agreement, approved payment services, channel configuration and terminal assignment from the merchant workspace. |
| A merchant disputes a fee after a rate change. Which rate applied? | Inspect the terms recorded with the payment, including the rate version, channel and processing cost. |
| The provider statement differs from the platform total. Which payments can settle? | Compare individual records, assign discrepancies for investigation and recheck corrected amounts before releasing affected payments. |
| A store replaced a terminal. How do we investigate an older transaction? | Follow the historical terminal ID and device assignment, even after a replacement. |
| Part of a shipment arrived damaged. What is actually available? | Record partial receipts by serial number and track missing, damaged or mismatched devices separately. |

### Explore the workflows

| Area | Capabilities |
| --- | --- |
| **Workspace** | Switch between Operations and Finance priorities, change the reporting period, review payment volume and method mix, and open items requiring attention. |
| **Merchants and stores** | Submit market-specific applications, request corrections, review changes and record agreement references. Manage store details, freeze a store and inspect its assigned terminals. |
| **Payment products and pricing** | Configure channels and merchant rates, submit changes for review, compare versions and schedule new rates. Existing terms remain in effect while a change awaits approval. |
| **Terminals and inventory** | Import device lists, review row-level errors, assign devices to stores, swap terminals and track repairs. Move stock between depots through approval, dispatch, receipt and exception handling. |
| **Payments and refunds** | Create sample payments, search by reference, filter by status and inspect response details and event history. Submit full or successive partial refunds for review and track the remaining balance. |
| **Reconciliation and settlement** | Match a payment or run a batch by channel and business date. Assign, return and recheck exception cases. Inspect settlement batches and retry failed settlements. |
| **Partners and commissions** | Trace partner relationships to merchants, filter commission records and inspect how approved refunds and settlement affect commission amounts and status. |
| **Reports and downloads** | Filter transaction reports, export CSV files and queue merchant statements by date, payment method and status. Review downloads within the selected market. |

### Three design choices worth exploring

#### 1. A payment keeps its original terms

When a new rate takes effect, a previous transaction retains the rate version used at payment time. This lets an operator explain a historical fee even after the merchant has renegotiated pricing.

For example, a **THB 100.00** PromptPay QR payment carries a **0.80%** merchant fee in this demo scenario. Two approved refunds of THB 10.00 and THB 15.00 leave THB 75.00. POSMOS recalculates the fee on that balance.

| Stage | Remaining amount | Fee | Merchant net |
| --- | ---: | ---: | ---: |
| Original payment | THB 100.00 | THB 0.80 | THB 99.20 |
| After both refunds | THB 75.00 | THB 0.60 | **THB 74.40** |

A pending refund blocks settlement. If the provider reports THB 70.00 against the remaining THB 75.00, the payment stays on hold. The operator can investigate the THB 5.00 difference and recheck the corrected statement. A rejected refund leaves the balance unchanged.

#### 2. Device history survives a change of location

A physical device has a serial number. A payment references a terminal ID (TID). POSMOS preserves historical TIDs during replacements so support teams can investigate old payments. For depot transfers, receiving staff can confirm individual serial numbers and flag a missing or damaged unit while accepting the rest of the shipment.

#### 3. Market and language are independent

| Demo market | Currency | Local time zone | Sample payment methods |
| --- | --- | --- | --- |
| Hong Kong | HKD | Asia/Hong_Kong | Visa, Mastercard, AlipayHK, Octopus |
| Thailand | THB | Asia/Bangkok | PromptPay QR, Visa, Mastercard, TrueMoney |

Each market has its own records, local business dates and download queue. Amount calculations reject mixed-market or mixed-currency inputs. Switch between English and Simplified Chinese, or light and dark themes, without changing the active market.

### Run locally

1. Clone this repository or download and extract the ZIP archive.
2. Keep the `dist/` directory intact and open [dist/index.html](dist/index.html) in a modern browser. No build step, package installation or API credentials are required.
3. Switch to **Thailand**. Open **Payments**, select a PromptPay QR record and inspect its merchant, terminal and payment history.
4. Open **Finance → Batch reconciliation**. Choose the suggested demo channel and business date, run the comparison and open **Exception cases** to investigate a difference.
5. Switch to **Hong Kong** and compare the currency, payment methods and download queue.

The prototype saves preferences and selected workflow changes in browser local storage when available. They are local to that browser. Use fictional data only. Dashboard totals are illustrative and may differ from the sample rows. Role switching demonstrates different work priorities and does not enforce server-side permissions.

### Verification and project structure

From the repository root, run the following command with Node.js (verified with v24.24.0).

```sh
node verify.cjs
```

The checks exercise navigation, market separation, pricing changes, refunds, reconciliation, settlement retries, store and device assignments, inventory transfers and state restoration. They run in a simulated browser environment. Check visual layout and file downloads in a real browser.

| Files | Purpose |
| --- | --- |
| [dist/index.html](dist/index.html), [market.js](dist/market.js), [locale.js](dist/locale.js) | Application entry point, market settings and interface translations |
| [operations.js](dist/operations.js), [merchant-changes.js](dist/merchant-changes.js), [stores.js](dist/stores.js) | Applications, reviews, merchant changes, stores and statements |
| [flow.js](dist/flow.js), [pricing.js](dist/pricing.js), [batch.js](dist/batch.js), [partners.js](dist/partners.js) | Payment lifecycle, rate versions, reconciliation and commissions |
| [devices.js](dist/devices.js), [fleet.js](dist/fleet.js), [transfers.js](dist/transfers.js) | Terminal assignments, inventory and depot transfers |
| [verify.cjs](verify.cjs) | Automated workflow checks |

### Continued development

POSMOS will continue to refine these workflows based on feedback from merchant operations, finance and field teams. The focus is on local market requirements, clearer exception handling and traceability as the range of supported payment services and devices grows.

---

## 简体中文

**POSMOS 是一套面向多市场的商户收单与 POS 支付运营管理系统**，供收单机构、支付服务商及其运营、财务和终端管理团队使用。系统将商户、门店、终端、交易和结算记录关联起来，方便不同岗位围绕同一笔业务协作。

以商户询问“这笔钱为什么还没到账”为例，客服可以从订单查到收款门店和终端，财务可以核对退款后的应结金额、通道账单和暂停结算的原因。即使门店已经更换设备，终端管理人员也能追溯交易发生时使用的终端。

POSMOS 的设计基于**经过市场验证的成熟收单业务流程与 POS 运营实践**。随着各地支付方式、商户需求和运营流程的变化，项目将持续迭代升级。

> **当前版本** · 本仓库提供可在浏览器中交互操作的系统原型，内置中国香港和泰国两个市场的模拟数据。可以体验审核、退款、对账和结算流程。原型未接入真实支付通道，不会实际扣款、退款或划拨资金。

### 系统解决哪些问题？

| 日常业务问题 | 在 POSMOS 中如何处理 |
| --- | --- |
| 商户入网审核通过，门店就能收款了吗？ | 在商户工作区逐项查看签约记录、支付产品审批结果、通道配置及终端绑定情况。 |
| 商户调价后对历史订单的手续费有疑问，应该按哪个费率解释？ | 查看交易发生时记录的费率版本、支付通道和通道成本，还原当时的计费依据。 |
| 通道账单和平台金额不一致，哪些交易可以结算？ | 逐笔比对金额，将差异分派给经办人员处理。更正后重新核对，确认受影响的交易是否满足结算条件。 |
| 门店已经换机，如何排查旧设备上的交易？ | 根据历史终端号和设备绑定记录，追溯交易发生时使用的设备。 |
| 一批调拨设备只有部分到货，还有设备破损，哪些可以入库？ | 按序列号分批签收，将缺失、破损和序列号不符的设备单独登记处理。 |

### 主要功能

| 模块 | 功能说明 |
| --- | --- |
| **工作台** | 切换运营与财务视角，按统计周期查看交易额、支付方式占比和待办事项，直接进入需要处理的业务。 |
| **商户与门店** | 按市场填写入网申请，支持退回补充、资料变更审核和签约信息登记。可维护门店资料、冻结门店并查看已绑定终端。 |
| **支付产品与费率** | 配置支付通道和商户费率，提交变更审核，查看历史版本并设置生效日期。变更待审核期间继续沿用原费率。 |
| **终端与库存** | 批量导入设备并查看逐行错误，支持门店绑机、换机和维修跟踪。仓库之间可发起调拨，完成审批、发货、签收和异常登记。 |
| **交易与退款** | 发起模拟交易，按订单号查询或按状态筛选，查看响应信息和交易时间线。支持全额退款、多次部分退款、退款审核和剩余金额查询。 |
| **对账与结算** | 可单笔核对，也可按通道和业务日期批量对账。差异工单支持分派、退回和复核，可查看结算批次并重试失败的结算。 |
| **合作伙伴与分润** | 查看合作伙伴及其关联商户，筛选分润明细，追踪已通过的退款和结算进度对分润金额及状态的影响。 |
| **报表与下载中心** | 筛选交易报表并导出 CSV，按日期、支付方式和交易状态生成商户对账单，在当前市场的下载队列中查看任务。 |

### 三个值得体验的设计细节

#### 1. 商户调价后，历史订单仍有据可查

每笔模拟交易都会保留交易发生时适用的费率版本。即使商户后来重新议价，运营人员仍可以依据原订单解释手续费。

以一笔 **100.00 泰铢**的 PromptPay QR 交易为例，假设演示中的商户费率为 **0.80%**。两笔金额分别为 10.00 和 15.00 泰铢的退款审核通过后，交易剩余金额为 75.00 泰铢。系统按剩余金额重新计算手续费。

| 交易阶段 | 剩余金额 | 商户手续费 | 商户应结净额 |
| --- | ---: | ---: | ---: |
| 原始交易 | ฿100.00 | ฿0.80 | ฿99.20 |
| 两笔退款通过后 | ฿75.00 | ฿0.60 | **฿74.40** |

退款待审核时，该笔交易暂停结算。若此时通道账单显示 70.00 泰铢，与平台的 75.00 泰铢相差 5.00 泰铢，系统会继续拦截结算。经办人员可以排查差异，并在账单更正后重新核对。若退款申请被驳回，交易剩余金额保持不变。

#### 2. 设备换了，历史交易仍能追溯

设备序列号（SN）用于识别实体设备，终端号（TID）用于关联支付交易。门店换机后，系统保留历史终端号，方便客服排查旧订单。跨仓调拨时，收货人员也可以按序列号逐台签收，正常设备先入库，缺失或破损的设备单独跟进。

#### 3. 业务市场与界面语言可以独立切换

| 演示市场 | 币种 | 当地时区 | 示例支付方式 |
| --- | --- | --- | --- |
| 中国香港 | HKD（港币） | Asia/Hong_Kong | Visa、Mastercard、AlipayHK、八达通 |
| 泰国 | THB（泰铢） | Asia/Bangkok | PromptPay QR、Visa、Mastercard、TrueMoney |

不同市场分别管理业务记录、当地业务日期和下载队列。系统会阻止跨市场或跨币种直接汇总金额。切换英文、简体中文或深浅色主题时，当前业务市场保持不变。

### 如何在本地体验

1. 克隆本仓库，或下载 ZIP 压缩包并解压。
2. 保持 `dist/` 目录完整，用现代浏览器打开 [dist/index.html](dist/index.html)。无需构建、安装依赖或配置接口密钥。
3. 切换到泰国市场，进入 **Payments（交易）**，选择一笔 PromptPay QR 订单，查看关联商户、终端和交易记录。
4. 进入 **Finance → Batch reconciliation（财务 → 批量对账）**，选择页面提示的演示通道和业务日期，执行对账，再进入 **Exception cases（差异工单）** 查看差异。
5. 切换到中国香港市场，对比币种、支付方式和下载队列的变化。

浏览器允许本地存储时，系统会在当前浏览器保存显示偏好和部分业务操作结果。请仅使用虚构数据。工作台汇总指标用于演示，可能与样例明细合计不同。角色切换用于展示不同岗位的工作重点，当前原型没有服务端权限控制。

### 验证方式与项目结构

在仓库根目录使用 Node.js 运行以下命令，当前已在 v24.24.0 下验证通过。

```sh
node verify.cjs
```

自动化检查覆盖页面导航、市场数据隔离、费率变更、退款、对账、结算重试、门店与终端绑定、库存调拨及本地状态恢复。脚本使用模拟浏览器环境，页面布局和文件下载效果需在真实浏览器中检查。

| 文件 | 用途 |
| --- | --- |
| [dist/index.html](dist/index.html)、[market.js](dist/market.js)、[locale.js](dist/locale.js) | 应用入口、市场配置和界面翻译 |
| [operations.js](dist/operations.js)、[merchant-changes.js](dist/merchant-changes.js)、[stores.js](dist/stores.js) | 商户入网、审核、资料变更、门店与对账单 |
| [flow.js](dist/flow.js)、[pricing.js](dist/pricing.js)、[batch.js](dist/batch.js)、[partners.js](dist/partners.js) | 交易流程、费率版本、对账与分润 |
| [devices.js](dist/devices.js)、[fleet.js](dist/fleet.js)、[transfers.js](dist/transfers.js) | 终端绑定、库存与跨仓调拨 |
| [verify.cjs](verify.cjs) | 业务流程自动化检查 |

### 持续迭代

POSMOS 将结合商户运营、财务和一线终端管理团队的反馈，持续完善各市场的本地化流程。随着支付服务和设备类型的扩展，项目会重点改进异常处理和业务追溯，让经办人员更容易查明问题、确认处理进度并复核结果。
