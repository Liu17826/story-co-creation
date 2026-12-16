# 寻找故事的同行者｜原创短篇故事共创计划

这是一个独立的故事投稿网站项目。

## 当前实现

- `index.html`：公开投稿页面，手机端适配，已连接投稿 Edge Function。
- `admin/index.html`：管理员登录与投稿管理页面。
- Supabase：独立的 `story_submissions` 投稿表；原有 `user_memories` 表未修改。
- Supabase Edge Function：`submit-story`，负责校验和保存投稿，并在配置 Bark Key 后发送提醒。
- 管理权限：Supabase Auth 用户的 `app_metadata.role = "admin"`。
- 数据安全：投稿表启用 RLS；访客只能提交指定作者字段，不能读取投稿；管理员权限通过 `app_metadata` 校验。

## 当前仍需完成

1. 创建或确认一个 Supabase Auth 管理员账号，并将其 `app_metadata.role` 设为 `admin`。
2. 在 Supabase Edge Function Secrets 中配置 `BARK_KEY`。不要把 Bark Key 写进网页或 GitHub。
3. 对 Edge Function 做真实提交测试，并确认 Bark 通知送达。
4. 选择正式托管平台和域名，再测试国内作者访问情况。

## 管理员账号配置

在 Supabase Dashboard 的 Authentication → Users 中创建管理员账号。账号创建后，将该用户的 `app_metadata` 设置为：

```json
{ "role": "admin" }
```

必须设置在 `app_metadata`，不要放进用户可自行修改的 `user_metadata`。

后台页面：`/admin/`（静态托管时对应 `admin/index.html`）。

## Bark 通知配置

在 Supabase Dashboard → Edge Functions → `submit-story` → Secrets 中添加：

- `BARK_KEY`：你的 Bark 设备 Key

Edge Function 使用服务端环境变量，不会把 Bark Key 暴露给投稿页面。未配置 Bark Key 时，投稿仍可保存，但不会发出通知。

## 重要说明

当前代码已连接 Supabase 数据库与投稿 Edge Function，但尚未完成管理员账号授权、Bark 配置、真实端到端测试和网站托管。因此目前还不能作为正式公开投稿链接发布。
