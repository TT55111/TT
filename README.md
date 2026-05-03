
## 📖 文档

- [部署指南](DEPLOY.md) - 完整的生产环境部署步骤
- [测试指南](TESTING.md) - 自动化测试和 CI/CD 流程
- [API 文档](docs/api.md) - 后端 API 接口说明

## 🧪 测试

```bash
# 运行所有测试
npm test

# 后端测试
cd backend && npm test

# 前端测试
cd frontend && npm test

# E2E 测试
npm run test:e2e
```

## 📝 开发指南

### 提交规范

我们使用 Conventional Commits 规范：

- `feat:` 新功能
- `fix:` Bug 修复
- `docs:` 文档更新
- `style:` 代码格式
- `refactor:` 重构
- `test:` 测试相关
- `chore:` 构建/工具链

### 分支策略

- `main` - 稳定版本
- `develop` - 开发分支
- `feature/*` - 功能分支
- `fix/*` - 修复分支

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'feat: add amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建 Pull Request

## 📄 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

## 🙏 致谢

- [智谱 AI](https://open.bigmodel.cn/) - 提供 AI 诊断能力
- [Express](https://expressjs.com/) - 后端框架
- [React](https://react.dev/) - 前端框架
- [Tailwind CSS](https://tailwindcss.com/) - CSS 框架

---

**Made with ❤️ by Bug Doctor Team**
