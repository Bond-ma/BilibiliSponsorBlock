# BilibiliSponsorBlock（Cloudflare Workers 适配版）

本分支/仓库基于原 [BilibiliSponsorBlock](https://github.com/hanydd/BilibiliSponsorBlock) 浏览器扩展，将默认服务端节点配置为指向自建的 **Cloudflare Workers + D1** 后端。

## 配置自己的 Worker 地址

1. 复制示例配置为本地构建配置：
   ```bash
   cp config.json.example config.json
   ```
2. 将 `config.json` 与 `ota/servers.json` 中的 `https://bilibili-sponsorblock-server.workers.dev` 替换为你自己部署的 Worker 域名（或绑定的自定义域名）。
3. 构建扩展：
   ```bash
   npm install
   npm run build:chrome   # 产物输出至 dist/，可在 Chrome 开发者模式加载
   ```

## 测试

```bash
npm run test-without-building   # 运行 Jest 单元测试
npm run lint                    # ESLint 检查
```

## 协议

本项目遵循 GPL-3.0 开源协议。
