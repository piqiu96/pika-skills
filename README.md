# 大神 Skills 合集

> 基于 @omarsar0 分享的 Claude Code Skills 整理的开源替代方案合集

## 目录结构

| 文件夹 | 功能 | 包含 Skills |
|--------|------|-------------|
| 01-pdf-extractor | PDF提取 | anthropic-pdf, brunoasm-extract_from_pdfs |
| 02-mcp-builder | MCP服务器构建 | anthropic-mcp-builder |
| 03-paper-visualizer | 论文可视化 | d3js-skill, mermaid-tools |
| 04-skill-builder | Skill创建 | anthropic-skill-creator, anthropic-template, daymade-skill-creator |
| 05-web-app-designer | Web应用设计 | anthropic-frontend-design, anthropic-web-artifacts-builder, daymade-ui-designer |
| 06-summarize-papers | 论文总结 | scientific-writing, content-research-writer |
| 07-transcribe | 转录 | youtube-transcript, video-processor, transcript-fixer, meeting-insights-analyzer |
| 08-deep-research | 深度研究 | brainstorming, content-research-writer |
| 09-study-on | 学习辅助 | ship-learn-next |
| 10-pulse | 新闻获取 | content-research-writer |
| 11-run-parallel | 并行操作 | dispatching-parallel-agents, subagent-driven-development |
| 12-twitter-scout | 推文研究 | marketing-skill |
| 13-zoom-assistant | 会议助手 | meeting-insights-analyzer |

## 使用方法

1. 将需要的 skill 文件夹复制到你的项目 `.claude/skills/` 目录下
2. 或者复制到全局 `~/.claude/skills/` 目录下
3. 重启 Claude Code 即可使用

## 来源仓库

- [anthropics/skills](https://github.com/anthropics/skills) - Anthropic 官方
- [daymade/claude-code-skills](https://github.com/daymade/claude-code-skills)
- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)
- [obra/superpowers](https://github.com/obra/superpowers)
- [brunoasm/my_claude_skills](https://github.com/brunoasm/my_claude_skills)
- [chrisvoncsefalvay/claude-d3js-skill](https://github.com/chrisvoncsefalvay/claude-d3js-skill)
- [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills)
- [michalparkola/tapestry-skills-for-claude-code](https://github.com/michalparkola/tapestry-skills-for-claude-code)
- [iamzhihuix/happy-claude-skills](https://github.com/iamzhihuix/happy-claude-skills)
- [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)

## 注意事项

- thinkific-assistant 和 zoom-assistant 完整功能需要 MCP 服务器配合
- 部分 skill 可能需要额外依赖（如 Python 包）
- 请遵守各仓库的开源协议

