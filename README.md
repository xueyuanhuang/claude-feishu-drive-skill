# /feishu-drive — Claude Code Feishu Drive Skill

通过对话管理飞书 Drive 文件——创建文件夹、列出文件、移动文件整理目录结构。

## 效果

告诉 Claude Code "帮我整理 Drive 文件，按项目分类"，它会自动搜索你的文件、提出整理方案、创建文件夹、把文件移到对应位置。不需要在飞书界面一个个拖拽，也不需要记 API 参数。

## 安装

1. 复制 `SKILL.md` 到 `~/.claude/skills/feishu-drive/`
2. 确保 `lark-cli` >= v1.0.1（`npm i -g @larksuite/cli@latest`）
3. 在飞书开发者后台开通 `drive:drive` scope 并审批通过
4. `lark-cli auth login --scope "drive:drive"`

## 使用

```bash
# 整理 Drive 文件到项目文件夹
/feishu-drive 整理文件，按项目分类

# 创建文件夹
/feishu-drive 在根目录创建"周报"文件夹

# 移动文件
/feishu-drive 把招募方案移到龙虾交易大赛文件夹
```

## 流程

1. 搜索 Drive 文件现状（`docs +search`）
2. 获取根目录 token
3. 向用户确认整理方案
4. 创建文件夹（支持嵌套）
5. 移动文件到对应文件夹
6. 返回目录结构和链接

## 关键经验

- **lark-cli >= v1.0.1**：v1.0.0 有 bug 静默吞错误（Issue #122）
- **`drive:drive` scope 需要两层**：应用后台开通 + 用户 auth login 授权
- **move API 需要 type 参数**：docx/sheet/doc，从 URL 格式判断
- **wiki 文件不能移动**：知识库文件不受 Drive API 管理

## 配合使用

- `lark-drive` skill：底层上传/下载/评论操作
- `lark-shared` skill：认证和权限管理
- `/feishu-doc`：创建文档
- `/feishu-sheet`：创建电子表格

## License

MIT
