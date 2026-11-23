# Feishu Drive

> 通过对话管理飞书 Drive 文件——创建文件夹、列出文件、移动文件整理目录结构

## Trigger

- `/feishu-drive [操作描述]`
- "整理飞书 Drive 文件"
- "帮我在飞书建个文件夹"
- "把 XX 移到 YY 文件夹"
- 用户表达想管理飞书云空间文件/文件夹的意图

## 前置条件

- `lark-cli` >= v1.0.1（v1.0.0 有静默失败 bug，Issue #122）
- 应用在飞书开发者后台已开通 `drive:drive` scope
- 用户已通过 `lark-cli auth login --scope "drive:drive"` 授权

### 权限检查

如果报 `permission_violations: drive:drive`，引导用户：
1. 飞书开发者后台 (open.feishu.cn/app) → 应用 → 开发配置 > 权限管理 → 搜索 `drive:drive` → 开通
2. 管理员审批通过
3. `lark-cli auth login --scope "drive:drive"`

## Pipeline

### Step 1: 了解当前文件状况

```bash
# 搜索 Drive 中的文件
lark-cli docs +search --query "" --as user --format pretty

# 获取根目录 token
lark-cli api GET "/open-apis/drive/explorer/v2/root_folder/meta" --as user

# 列出指定文件夹内容
lark-cli api GET "/open-apis/drive/v1/files" \
  --params '{"folder_token":"<FOLDER_TOKEN>","page_size":"50"}' --as user
```

### Step 2: 创建文件夹

```bash
# 在根目录创建
lark-cli api POST "/open-apis/drive/v1/files/create_folder" \
  --data '{"name":"文件夹名","folder_token":"<ROOT_FOLDER_TOKEN>"}' --as user

# 在子目录创建（嵌套）
lark-cli api POST "/open-apis/drive/v1/files/create_folder" \
  --data '{"name":"子文件夹名","folder_token":"<PARENT_FOLDER_TOKEN>"}' --as user
```

返回值包含新文件夹的 `token` 和 `url`。

### Step 3: 移动文件

```bash
lark-cli api POST "/open-apis/drive/v1/files/<FILE_TOKEN>/move" \
  --data '{"type":"<FILE_TYPE>","folder_token":"<TARGET_FOLDER_TOKEN>"}' --as user
```

**type 参数对应关系：**

| URL 格式 | type 值 |
|----------|---------|
| `/docx/` | `docx` |
| `/doc/` | `doc` |
| `/sheets/` | `sheet` |
| `/bitable/` | `bitable` |
| `/file/` | `file` |

**FILE_TOKEN 提取方式：**
- 从 URL 提取：`https://your-company.feishu.cn/docx/AbCdEfGhIjKlMnOpQrStUvWxYz` → token 是 `AbCdEfGhIjKlMnOpQrStUvWxYz`
- 从 `docs +search` 结果中获取

### Step 4: 返回结果

```
操作完成

📁 文件夹结构：
项目A/
├── 子文件夹/
│   ├── 文件1
│   └── 文件2
├── 文件3
└── 文件4

🔗 文件夹链接：
- 项目A: https://your-company.feishu.cn/drive/folder/xxx
- 子文件夹: https://your-company.feishu.cn/drive/folder/yyy
```

## Rules

1. **先搜后动**：操作前先用 `docs +search` 了解文件现状，确认要移动的文件和目标
2. **确认再执行**：向用户展示整理方案，确认后再创建文件夹和移动文件
3. **批量操作**：多个文件移动可以串行执行，不需要逐个确认
4. **wiki 文件不能移动**：URL 含 `/wiki/` 的文件在知识库中，不能通过 Drive API 移动
5. **token 从 URL 提取**：`/docx/TOKEN`、`/sheets/TOKEN` 等，TOKEN 直接用于 API 调用
6. **根目录 token**：通过 `/open-apis/drive/explorer/v2/root_folder/meta` 获取，不要硬编码
7. **lark-cli 版本**：必须 >= v1.0.1，v1.0.0 的 `lark-cli api` 在报错时静默退出无输出

## Error Handling

| Situation | Action |
|-----------|--------|
| `permission_violations: drive:drive` | 引导用户在飞书开发者后台开通 scope + 管理员审批 + 重新 auth login |
| `permission_violations: space:folder:create` | 同上，`drive:drive` 包含此权限 |
| lark-cli api 静默 exit 1 无输出 | 检查 lark-cli 版本是否 >= v1.0.1，升级：`npm install -g @larksuite/cli@latest` |
| 文件移动失败 | 检查 type 参数是否正确（docx/sheet/doc），检查文件是否在 wiki 中（wiki 文件不能通过 drive API 移动） |
| TLS handshake timeout | 网络问题，等几秒重试 |
| 文件夹已存在同名 | 飞书允许同名文件夹，会创建新的；如需复用已有文件夹，先列出文件获取 token |

## Examples

**示例 1：整理 Drive 文件到项目文件夹**
```
用户：帮我整理 Drive 文件，按项目分类
Claude：搜索文件 → 展示方案 → 确认 → 创建文件夹 → 移动文件 → 返回结构
```

**示例 2：创建文件夹**
```
用户：/feishu-drive 在 Drive 根目录创建"周报"文件夹
Claude：获取根目录 token → 创建文件夹 → 返回链接
```

**示例 3：移动文件**
```
用户：把这个文档 https://your-company.feishu.cn/docx/xxx 移到"项目A"文件夹
Claude：提取 token → 找到目标文件夹 token → 移动 → 确认
```
