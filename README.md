# 基于SpringBoot+Vue的汽车美容连锁会员与工位预约系统

**项目编号** `NEW-040`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-040，基于SpringBoot+Vue的汽车美容连锁会员与工位预约系统」。具体材料以回复为准。

## 项目简介

多门店统一会员与储值，工位按时段预约，服务项目标准化计时，跨店消费自动分账，会员等级享不同折扣。

洗车、打蜡、贴膜这类门店，周末排队一小时、工作日工位空着。会员卡跨店不能用，储值余额各店各记，连锁扩张后账目混乱。

#### 适用角色

- **车主**　预约工位、查看排队、消费与储值。
- **总部**　多店对账、会员权益、营销。

#### 核心功能

**预约与工位**

- **工位日历**　按门店与工位展示占用。
- **时段预约**　项目工时决定占用时长。
- **排队叫号**　未预约到店可排队，预计等待时间。

**会员与储值**

- **跨店通用**　余额与积分全连锁共享。
- **储值充值**　充值赠送，成本按门店分摊。

**分账与对账**

- **消费分账**　按消费门店与开卡门店比例分。
- **日对账**　各店营收与分账金额。
- **总部报表**　多店对比、会员活跃。

#### 业务流程与规则

**核心业务流程**

总部维护服务项目与标准工时，门店配置工位。车主选门店、项目与时段预约，支付或到店付。到店接车，录入车况，分配工位与技师。施工过程按项目节点打卡，完成后质检。核销扣款（会员卡或储值），跨店消费记录分账。离店后评价，储值不足时推荐续充。

**关键业务规则**

- 同一工位同一时段不可重复预约。
- **会员卡跨店消费按 7**　3 在消费店与开卡店间分账。
- 储值余额不足时不可用储值支付，需充值或改现金。
- 预约开始 15 分钟未到视为爽约，释放工位。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **门店**　相关记录包括门店名、地址、工位数、营业时间、营业、停业。
- **服务项目**　相关记录包括项目名、类别、标准工时分钟、价格、会员价、在售、下架。
- **工位预约**　相关记录包括门店、工位号、车主、项目、日期、开始、结束。
- **会员卡**　相关记录包括卡号、手机号、等级、储值余额、积分、开卡门店、正常、冻结。
- **消费记录**　相关记录包括会员卡、消费门店、关联预约、金额、储值、现金、线上、门店分账。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用门店、服务项目、工位预约定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-040/10.jpg)

### 功能要点

- 预约与工位

- 会员与储值

- 分账与对账

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-040」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
