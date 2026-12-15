# 快递驿站出入库与滞留预警系统

**项目编号** `047`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 047，快递驿站出入库与滞留预警系统」。具体材料以回复为准。

## 项目简介

面向校园、社区和乡镇快递驿站，统一管理快件批量入库、货架分配、取件码、本人或代取核验、退件交接、异常件和滞留预警。系统以站内快件流转台账为核心，不对接自动分拣设备和快递公司生产系统。

#### 适用角色

- **收件人**　查询本人快件、查看取件信息、提交代取授权和服务反馈。
- **快递员/交接人员**　查看本人批次交接结果并确认退件接收。
- **站点负责人**　维护站点、货架、员工、预警规则、盘点和运营统计。
- **系统管理员**　管理账号、角色、菜单、字典、公告和日志。

#### 核心功能

**站点与货架管理**

维护站点名称、地址、营业时间、负责人、联系电话和启停状态。按区域维护货架、层位、容量、适用件型和状态。展示各货架当前占用率，对满架和停用货架进行提示。

**批次交接管理**

记录交接总数、实际接收数、拒收数和双方确认结果。支持批次差异说明和异常快件明细，交接完成后不可随意删除。

**快件入库与上架**

录入运单号、快递公司、收件人、手机号、件型、到站时间和备注。支持表格批量导入和单件快速登记，校验重复运单号。系统推荐可用货架，员工确认实际货架并生成站内取件码。

**取件通知管理**

生成待通知记录，展示通知内容、通知次数和最后通知时间。支持员工记录电话、站内消息等通知结果，不强制集成短信服务商。手机号需脱敏展示，只有授权员工可查看完整信息。

**取件与代取核验**

通过运单号、手机号后四位或取件码查询待取快件。本人取件记录核验方式和经办人。代取需填写代取人及授权信息。

预警阈值由负责人配置，不同站点可采用不同规则。

**退件与快递员交接**

对拒收、超期、地址错误等快件发起退件申请。负责人确认后进入待交接，员工与对应快递员完成数量核对。记录退件原因、交接时间、接收人和凭证图片。

**异常件处理**

上传现场图片，记录发现环节、责任方、处理过程和结果。丢失或重大破损需负责人审核关闭，保留完整处理链路。

记录盘盈、盘亏、错位，异常需复核后才能调整快件位置或状态。

**数据统计需求**

首页展示今日入库、今日出库、当前在库、滞留件、异常件和货架占用率。图表包括日入出库趋势、快递公司件量、在库时长分布、时段取件量、异常类型和员工处理量。

#### 业务流程与规则

**关键业务流程与规则**

批次交接 → 快件入库 → 货架上架 → 通知 → 本人/代取核验 → 出库完成。同一站点的有效运单号不得重复入库，重新入库必须有关联说明。盘点差异不能直接删除快件，应通过异常处理和复核完成调整。

- **主流程**　到站入库→货架分配→待取通知→身份核验→出库完成/异常处理。

#### 系统设计

**技术与运行要求**

数据库使用 MySQL 8，运行环境为 JDK 17、Node.js 18、Maven 3.9。采用统一响应、分页、参数校验、异常和时间格式，权限基于 RBAC。列表全部分页，菜单按角色动态加载，快件状态变化留存操作日志。

#### 可演示的业务场景

**验收范围**

实现交接、入库、上架、通知、取件、代取、滞留、退件、异常、盘点和统计闭环。测试数据覆盖多快递公司、重复入库、多人同手机号、代取、滞留和盘点差异。不要求真实短信发送、快递公司生产接口、条码硬件和自动分拣设备接入。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/047/10.jpg)

### 功能要点

- 站点与货架管理

- 批次交接管理

- 快件入库与上架

- 取件通知管理

- 取件与代取核验

- 滞留预警管理

- 退件与快递员交接

- 异常件处理

### 演示视频

原项目包含演示视频。联系时发送「领取项目 047」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
