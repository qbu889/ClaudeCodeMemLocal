# Memory Index

本索引文件用于快速定位项目中的关键记忆和决策。

## 项目概览

- **项目名称**: 借款
- **项目路径**: /Users/linziwang/PycharmProjects/借款
- **主要用途**: 个人贷款纠纷咨询和相关法律证据整理

## 关键主题

### claude-mem 系统配置
- Worker 服务运行在端口 37701
- 版本: 13.23.1
- ChromaDB 已禁用（pydantic/mcp 版本不兼容）
- 搜索回退到 SQLite FTS5 全文搜索

### 贷款纠纷咨询
- 涉及个人贷款纠纷法律问题
- 需要整理证据图片
- 非技术性咨询会话

## 重要观察记录

| ID | 时间 | 类型 | 标题 |
|----|------|------|------|
| #12 | 5:32 PM | ✓ | claude-mem worker 重启 |
| #21 | 11:26 PM | ○ | claude-mem 搜索架构分析 |
| #22 | 11:28 PM | ✓ | ChromaDB 已禁用 |
| #37 | 11:40 PM | ○ | Memory skills 测试验证 |

## 技术决策

### 2026-12-18: 禁用 ChromaDB
- **原因**: pydantic/mcp 版本不兼容导致 eval_type_backport 导入错误
- **影响**: 失去语义搜索能力，但 SQLite FTS5 全文搜索仍可用
- **解决方案**: 设置 `CLAUDE_MEM_CHROMA_ENABLED=false`

### 2026-12-18: Memory Skills 测试
- **测试结果**: 核心功能（search, timeline, get_observations, write_observation）全部正常
- **问题**: prime_corpus 超时，可能需要优化大 corpus 处理
- **建议**: 考虑分批处理或增加超时时间

## 相关文档

- [修复总结](FIXES_APPLIED.md) - Memory skills 测试后的所有修复和使用指南
- [ChromaDB 故障排查](CHROMADB_TROUBLESHOOTING.md) - ChromaDB 语义搜索问题详细分析和解决方案

## 待办事项

- [x] 创建 MEMORY.md 索引文件
- [x] 增加 API 超时时间（30s → 60s）
- [x] 记录 ChromaDB 故障排查文档
- [x] 重启 worker 服务以应用新配置
- [x] 创建修复总结文档
- [ ] 如需语义搜索，解决 ChromaDB 依赖问题（参考故障排查文档）
- [ ] 调查 prime_corpus 超时问题（可能是架构限制，非配置问题）
- [ ] 定期更新此索引文件

## 已知问题

### prime_corpus 超时

**现象**: 即使增加 API 超时时间到 60 秒并重启 worker，prime_corpus 仍在 30 秒后超时

**可能原因**: 
- knowledge-agent 操作可能有独立的超时控制
- 可能是架构限制而非配置问题
- corpus 大小（30 个观察记录）可能触发了性能瓶颈

**建议**: 
- 暂时使用 search + get_observations 替代 knowledge-agent
- 如需使用 knowledge-agent，考虑减小 corpus 大小
- 关注 claude-mem 更新，看是否有相关修复

---

*最后更新: 2026-12-18 23:41*