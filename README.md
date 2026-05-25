# keep-supabase-alive

# 使用 GitHub Actions 保持 Supabase 免费项目活跃

Supabase 免费套餐的项目如果 **连续 7 天没有活动**（API 请求、数据库连接或登录操作），会被自动暂停。本项目通过 GitHub Actions 设置定时任务，定期向 Supabase 项目发送请求，防止被暂停。

## 适用场景

- 使用 Supabase 免费套餐
- 项目开发周期长，可能间歇性无活动
- 不想升级 Pro 套餐，希望自动化保活

## 原理

GitHub Actions 免费提供自动化运行环境，通过设置 cron 定时任务，每隔几天自动向 Supabase API 发送一个 GET 请求，模拟活动，从而避免项目因无活动而被暂停。

## 配置步骤

### 1. 在 GitHub 上创建仓库

- 使用现有仓库，或新建一个专用仓库（例如命名为 `keep-supabase-alive`）

### 2. 创建工作流文件

在仓库中创建以下目录和文件：

```plaintext
.github/workflows/prevent-supabase-pause.yml
```

将下面的内容复制到 `prevent-supabase-pause.yml` 文件中：

```yaml
# 文件路径: .github/workflows/prevent-supabase-pause.yml

name: Keep Supabase Awake

on:
  schedule:
    # 定时任务：北京时间每周一和周四早上8点运行 (UTC时间 0:00)
    # 确保活动间隔小于7天，防止项目暂停
    - cron: '0 0 * * 1,4'
  workflow_dispatch:  # 允许手动触发（用于测试）

jobs:
  ping-supabase:
    runs-on: ubuntu-latest
    steps:
      - name: Send a GET request to wake up Supabase
        run: |
          curl -X GET "https://[your-project-ref].supabase.co/rest/v1/" \
          -H "apikey: ${{ secrets.SUPABASE_ANON_KEY }}" \
          -H "Authorization: Bearer ${{ secrets.SUPABASE_ANON_KEY }}"
```

> **注意**：请将 URL 中的 `[your-project-ref]` 替换为你项目的实际引用 ID（可以在 Supabase 项目 `Settings` > `API` 页面找到 `Project URL`）。

### 3. 获取 Supabase 的 ANON KEY

1. 登录 [Supabase Dashboard](https://supabase.com/dashboard) 并选择你的项目
2. 左侧边栏点击 **`Settings`**（齿轮图标）
3. 点击 **`API`**
4. 在 **`Project API keys`** 区域找到 `anon` `public` 密钥（以 `eyJ...` 或 `sb_publishable_...` 开头）
5. 复制该密钥

### 4. 在 GitHub 仓库中设置 Secrets

1. 进入你的 GitHub 仓库页面
2. 点击顶部 **`Settings`** 标签
3. 左侧菜单栏找到 **`Secrets and variables`** > **`Actions`**
4. 点击 **`New repository secret`**
5. 填写：
   - **Name**：`SUPABASE_ANON_KEY`
   - **Secret**：粘贴从 Supabase 复制的 anon 密钥
6. 点击 **`Add secret`** 保存

### 5. 提交文件并验证

1. 将 `.github/workflows/prevent-supabase-pause.yml` 文件 **Commit** 并 **Push** 到 GitHub 仓库
2. 进入仓库的 **`Actions`** 标签页
3. 在左侧找到 `Keep Supabase Awake` 工作流
4. 点击 **`Run workflow`** > **`Run workflow`** 手动运行一次，测试是否正常

如果工作流显示绿色的对勾 ✅，说明配置成功。

## 定时任务说明

```yaml
- cron: '0 0 * * 1,4'
```

- **执行时间**：每周一和周四的 UTC 时间 00:00（北京时间 08:00）
- **执行频率**：每周 2 次，间隔 ≤ 3 天，远低于 7 天的暂停阈值
- **cron 格式**：`分钟 小时 日 月 星期`

### 其他常用 cron 示例

| 执行频率 | cron 表达式 | 说明 |
|---------|------------|------|
| 每 3 天一次 | `0 0 */3 * *` | 每 3 天的 UTC 00:00 执行 |
| 每天一次 | `0 0 * * *` | 每天 UTC 00:00 执行 |
| 每周三次（一、三、五） | `0 0 * * 1,3,5` | 周一、三、五执行 |
| 北京时间每天早 8 点 | `0 0 * * *` | UTC 0:00 = 北京时间 8:00 |

## 验证方法

配置完成后，可以通过以下方式验证：

1. **等待自动运行**：观察预定时间后 GitHub Actions 是否自动触发
2. **检查 Supabase 活跃状态**：连续 7 天以上不手动登录 Dashboard，看项目是否仍处于 Active 状态
3. **查看工作流运行记录**：GitHub Actions 页面可查看每次执行的日志

## 费用说明

- **完全免费**：GitHub Actions 对公共仓库无限制，对私有仓库每月提供 2000 分钟的免费运行时长（本任务每月仅需约 2 分钟）

## 故障排查

### 工作流运行失败（红色 ❌）

可能原因及解决方法：

1. **Secret 未正确设置**
   - 检查 GitHub 仓库 `Settings` > `Secrets` 中是否存在 `SUPABASE_ANON_KEY`
   - 确认复制的 anon 密钥是否正确无误

2. **项目引用 ID 错误**
   - 检查 URL 中的 `[your-project-ref]` 是否正确
   - 可以在 Supabase `Settings` > `API` 页面的 `Project URL` 中找到（格式：`https://xxxxx.supabase.co`，其中 `xxxxx` 就是引用 ID）

3. **网络问题**
   - 一般会自动重试，无需手动干预

### 项目仍被暂停

- 确认定时任务的执行时间间隔是否 ≤ 6 天
- 确认 GitHub Actions 工作流确实成功执行（不是跳过或失败状态）
- 检查 Supabase Dashboard 是否在 Activity 日志中看到来自 GitHub IP 的请求记录

## 注意事项

- 该保活请求仅用于模拟活动，不会消耗太多 API 额度
- 如果项目确实长时间不需要使用，也可以让其暂停，需要时通过 Dashboard 手动恢复即可（90 天内可恢复）
- 如需更稳定可靠的保活方案，建议升级到 Supabase Pro 套餐（项目不会被自动暂停）

## 相关链接

- [Supabase Dashboard](https://supabase.com/dashboard)
- [GitHub Actions 文档](https://docs.github.com/actions)
- [Cron 表达式在线编辑器](https://crontab.guru/)