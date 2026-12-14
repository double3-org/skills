# 飞书 API 操作

当智能体没有可用的飞书文档连接、但已获得用户提供的 App ID 和 App Secret 时，直接调用飞书开放平台 API。本流程已在飞书新版 `/docx/` 文档上验证过读取、追加与回读。仅把凭据发往对应飞书鉴权端点；不要输出、记录或提交凭据与 token。

1. 从文档链接提取 `/docx/<document_id>`。飞书使用 `https://open.feishu.cn`，海外 Lark 使用对应官方 API 域名。拒绝其他域名或不符合格式的链接。
2. `POST /open-apis/auth/v3/tenant_access_token/internal`，JSON 请求体为 `{"app_id":"…","app_secret":"…"}`。确认响应 `code=0`，只在内存中保存 `tenant_access_token`，后续请求加 `Authorization: Bearer <token>`。应用必须有云文档读写权限，目标文档也必须授权给应用。
3. `GET /open-apis/docx/v1/documents/<document_id>` 读取 `revision_id`；`GET /open-apis/docx/v1/documents/<document_id>/blocks?page_size=500&document_revision_id=<revision_id>` 逐页读取块。只把根块的直接文本或代码子块作为导入内容，完整解析现有 JSON，检查重复记录及同日资产。不要仅按金额或日期判断账单重复。
4. 追加时向 `POST /open-apis/docx/v1/documents/<document_id>/blocks/<document_id>/children?document_revision_id=<revision_id>` 发送 UTF-8 JSON：`{"index":-1,"children":[{"block_type":2,"text":{"elements":[{"text_run":{"content":"<完整单条 JSON 文本>"}}]}}]}`。每条记录单独追加。版本冲突时重新读取并查重后再试，不能盲目重发。
5. 写入响应 `code=0` 后重新读取目标文档，确认对应 JSON 恰好出现一次，再报告成功。网络超时或响应不明时先回读查重，不得直接重试追加。修改用户纠正的原条目时先按订单号等稳定信息定位唯一块 ID，再 `PATCH /open-apis/docx/v1/documents/<document_id>/blocks/<block_id>?document_revision_id=<revision_id>`，请求体为 `{"update_text_elements":{"elements":[{"text_run":{"content":"<修正后的完整 JSON>"}}]}}`；回读确认更新且没有新增块。无法唯一定位时停止并请用户指出。

API 可能更新，调用前核对飞书官方文档中的请求字段、权限与错误码。本文不保存个人凭据或文档 ID。
