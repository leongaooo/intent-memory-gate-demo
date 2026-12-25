# 个人判断索引

资料版本 revision: 4

由 CLI 生成；state.json 为权威状态。仅显示有效判断的标题，使用前读取条件、例外与来源。
候选和历史不进入默认建议；项目不明时仅使用适用的 global 判断。

- e-d72739d7-5f93-476c-ac43-ec24d0c24f59 [demo-data-analyst] 摄取表的空业务键必须沿用上一条有效值，不得直接删行
- e-59d7da23-0ba0-4531-b01b-4923622db0cd [demo-data-analyst] 拆分发货不能只按订单号去重，必须核对发货单号
- e-c2245e3e-5ac7-43dc-8528-344e460d5018 [demo-data-analyst] 日汇总必须按业务发生时间而非入库时间分组

## 项目

- demo-data-analyst: 订单与发货数据仓库
