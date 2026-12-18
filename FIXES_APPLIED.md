# Memory Skills 修复总结

## 已完成的修复

### 1. ✅ 创建 MEMORY.md 索引文件

**位置**: `/Users/linziwang/.claude/projects/-Users-linziwang-PycharmProjects---/memory/MEMORY.md`

**作用**: 
- 提供项目关键记忆的快速索引
- 记录重要观察记录和决策
- 链接相关文档

**内容**:
- 项目概览
- 关键主题（claude-mem 配置、贷款纠纷咨询）
- 重要观察记录表格
- 技术决策记录
- 待办事项

### 2. ✅ 增加 API 超时时间

**修改**: `~/.claude-mem/settings.json`

**变更**: 
- 从: `"CLAUDE_MEM_API_TIMEOUT_MS": "30000"` (30秒)
- 到: `"CLAUDE_MEM_API_TIMEOUT_MS": "60000"` (60秒)

**目的**: 为 prime_corpus 等耗时操作提供更多时间

**注意**: 需要重启 worker 服务才能生效

### 3. ✅ 创建 ChromaDB 故障排查文档

**位置**: `/Users/linziwang/.claude/projects/-Users-linziwang-PycharmProjects---/memory/CHROMADB_TROUBLESHOOTING.md`

**内容**:
- 问题描述和根本原因
- 当前状态（已禁用，使用 FTS5 回退）
- 已尝试的解决方案
- 潜在修复方案（4个选项）
- 建议和参考信息

## 待完成的修复

### 1. ⚠️ 重启 Worker 服务以应用超时设置

**问题**: 修改了 settings.json 但 worker 需要重启才能加载新配置

**正确重启方法**:

```bash
# 方法 1: 使用 claude-mem 提供的脚本（推荐）
cd ~/.claude/plugins/cache/thedotmack/claude-mem/13.23.1
bun scripts/worker-service.cjs --restart

# 方法 2: 手动重启
# 1. 停止当前 worker
pkill -f "worker-service.cjs"

# 2. 启动新 worker
cd ~/.claude/plugins/cache/thedotmack/claude-mem/13.23.1
bun scripts/worker-service.cjs --daemon
```

**验证**: 重启后检查日志确认新超时设置已加载

### 2. ⚠️ 测试 prime_corpus 功能

**步骤**:
1. 重启 worker 服务
2. 重新测试 prime_corpus
3. 如果仍然超时，考虑：
   - 进一步增加超时时间
   - 减小 corpus 大小（使用更严格的过滤条件）
   - 检查是否有性能问题

### 3. ⚠️ ChromaDB 语义搜索（可选）

**当前状态**: 已禁用，使用 SQLite FTS5 全文搜索

**如需启用语义搜索**:
1. 阅读 `CHROMADB_TROUBLESHOOTING.md`
2. 选择一个修复方案（推荐方案 D: Docker 隔离）
3. 在测试环境中验证
4. 更新 `~/.claude-mem/settings.json` 设置 `CLAUDE_MEM_CHROMA_ENABLED=true`
5. 重启 worker 服务

## 使用指南

### 搜索历史记忆

```bash
# 使用 claude-mem MCP 工具
search(query="关键词", limit=20, project="借款")
```

### 查看时间线

```bash
# 获取某个观察点周围的上下文
timeline(anchor=观察ID, depth_before=3, depth_after=3)
```

### 获取完整观察详情

```bash
# 批量获取观察记录
get_observations(ids=[ID1, ID2, ID3])
```

### 写入新观察

```bash
# 记录重要发现或决策
write_observation(
  content="观察内容",
  type="discovery",
  title="标题",
  project="借款"
)
```

### 构建知识库

```bash
# 构建语料库
build_corpus(
  name="知识库名称",
  description="描述",
  project="借款",
  limit=50
)

# 激活知识库
prime_corpus(name="知识库名称")

# 查询知识库
query_corpus(
  name="知识库名称",
  question="问题"
)
```

## 故障排查

### Worker 无法启动

1. 检查端口占用: `lsof -i :37701`
2. 检查日志: `tail -f ~/.claude-mem/logs/claude-mem-$(date +%Y-%m-%d).log`
3. 确认使用 Bun 而不是 Node

### 搜索无结果

1. 检查 FTS5 索引: `sqlite3 ~/.claude-mem/claude-mem.db "SELECT COUNT(*) FROM observations_fts;"`
2. 尝试更简单的查询词
3. 使用 AND 或短语搜索: `"关键词1 AND 关键词2"`

### prime_corpus 超时

1. 确认 worker 已重启并加载新超时设置
2. 尝试减小 corpus 大小
3. 检查 worker 日志看是否有错误

## 相关文件

- **配置文件**: `~/.claude-mem/settings.json`
- **数据库**: `~/.claude-mem/claude-mem.db`
- **日志**: `~/.claude-mem/logs/`
- **Memory 目录**: `/Users/linziwang/.claude/projects/-Users-linziwang-PycharmProjects---/memory/`

## 参考文档

- [MEMORY.md](MEMORY.md) - 项目记忆索引
- [CHROMADB_TROUBLESHOOTING.md](CHROMADB_TROUBLESHOOTING.md) - ChromaDB 故障排查

---

*最后更新: 2026-12-18 23:50*