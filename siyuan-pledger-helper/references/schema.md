# siyuan-pledger 飞书 AI 导入数据契约

以本仓库 `src/services/aiImportService.ts` 为最终依据。文档根层级文本块可放单个 JSON 对象、对象数组，或 `json` 代码块。本技能每条记录使用独立块，便于定位和纠正。

## 账单

```json
{"kind":"bill","type":"expense","date":"2026-12-14","parentName":"支出分类","childName":"子分类","amount":12.34,"displayTime":"09:30","remark":"图片中可确认的说明"}
```

`type` 仅为 `expense` 或 `income`；`date` 为 `YYYY-MM-DD`；`amount` 大于 0，最多两位小数；`displayTime` 为 `HH:mm`，按技能正文的证据优先级填入；`remark` 可为空字符串，推定日期或时间时需注明来源。`parentName` 和 `childName` 必须精确匹配记账配置的标签层级。不得把资产转移误作消费或收入。

## 资产

```json
{"kind":"asset","date":"2026-12-14","accounts":[{"name":"资产配置中的组名","items":[{"name":"该组中的子项名","amount":0}]}]}
```

`accounts` 必须与资产配置的所有组一一对应；各组 `items` 必须与其所有 children 一一对应。名称精确匹配，金额为有限数字、最多两位小数。初始化所有金额为 0，再按同日图片覆盖；不要增加配置外的组或子项。一天只有一条资产记录。截图没显示的项目按用户约定保留 0；已经识别的项目不得因后续截图未出现而清零。

配置中若有同名或层级不明确的项目，先报告并请用户修正配置，不能猜测映射。写入前用当前安装配置重新校验；配置更新后不得沿用旧映射。
