# Legal Video Studio

律师视频内容制作 monorepo，两个项目分别保留自己的代码、依赖和素材：

- [`wechat-scene/`](./wechat-scene/)：基于 TypeScript、React 和 Remotion 的微信咨询聊天长图与视频生成。
- [`legal-story-image-video/`](./legal-story-image-video/)：基于 Python 的法律故事分镜、生图提示词、素材质检与视频渲染。

## 使用

两个项目独立安装和运行，不在仓库根目录安装统一依赖：

```powershell
cd wechat-scene
npm ci
npm run verify
```

```powershell
cd legal-story-image-video
pip install -r requirements.txt
```

各自的生产流程、质量要求和命令见对应目录中的 `README.md` 与 `AGENTS.md`。

## 自动化

微信咨询视频的 GitHub Actions 工作流位于根目录 `.github/workflows/`，只在微信项目相关文件变更时执行。法律故事项目保留独立的 Python 工具链。

## 项目边界

项目目录相互隔离；不要把依赖、输入数据、生成产物或发布流程混在一起。处理某个项目时，先阅读该目录的 `AGENTS.md`。
