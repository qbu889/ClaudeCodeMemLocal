# ChromaDB 故障排查文档

## 问题描述

claude-mem 的 ChromaDB 语义搜索功能无法正常工作，错误信息：

```
ImportError: cannot import name 'eval_type_backport' from 'pydantic._internal._typing_extra'
```

## 根本原因

**pydantic 和 mcp 版本不兼容**

- 当前 pydantic 版本: 2.13.4
- chroma-mcp 版本: 0.2.6
- 问题: chroma-mcp 依赖的 mcp 包使用了 pydantic 内部 API `eval_type_backport`，但该 API 在 pydantic 2.x 中已移除或移动

## 当前状态

✅ **ChromaDB 已禁用**，系统回退到 SQLite FTS5 全文搜索

- 设置: `CLAUDE_MEM_CHROMA_ENABLED=false`
- 搜索功能正常（使用 FTS5）
- 失去语义相似度搜索能力

## 已尝试的解决方案

### ❌ 方案 1: 安装独立的 eval_type_backport 包

**结果**: 无效

**原因**: 问题不是缺少包，而是 pydantic 内部结构变化导致导入路径错误

### ✅ 方案 2: 禁用 ChromaDB（当前方案）

**结果**: 有效

**影响**: 
- 优点: 系统稳定运行，FTS5 搜索功能正常
- 缺点: 失去语义搜索能力

## 潜在修复方案（未测试）

### 方案 A: 降级 pydantic 到 1.x

**风险**: 可能影响其他依赖 pydantic 2.x 的包

```bash
# 在 uv 环境中降级
uv pip install "pydantic<2.0"
```

### 方案 B: 更新 chroma-mcp 到兼容版本

**步骤**:
1. 检查 chroma-mcp 是否有更新版本
2. 查看是否有兼容 pydantic 2.x 的版本
3. 更新 chroma-mcp

```bash
# 检查可用版本
uv pip index versions chroma-mcp
```

### 方案 C: 等待官方修复

**说明**: 这是上游依赖问题，可能需要等待 chroma-mcp 或 mcp 包更新以兼容 pydantic 2.x

### 方案 D: 使用 Docker 隔离环境

**说明**: 在 Docker 容器中运行 ChromaDB，使用独立的 Python 环境避免依赖冲突

## 建议

1. **当前**: 保持 ChromaDB 禁用状态，使用 SQLite FTS5 搜索
2. **监控**: 关注 chroma-mcp 和 mcp 包的更新
3. **测试**: 如果有更新版本，在测试环境中验证后再应用
4. **备选**: 如果需要语义搜索，考虑方案 D（Docker 隔离）

## 相关文件

- 配置文件: `~/.claude-mem/settings.json`
- 日志文件: `~/.claude-mem/logs/claude-mem-2026-12-18.log`
- chroma-mcp 安装路径: `~/.cache/uv/archive-v0/e0kpTYH6aMSvXEgd/chroma_mcp`

## 参考信息

- 观察记录 #16-19: ChromaDB 问题诊断过程
- 观察记录 #21: claude-mem 搜索架构分析
- 观察记录 #22: ChromaDB 禁用决策

---

*最后更新: 2026-12-18 23:46*