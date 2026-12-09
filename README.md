# 视频语音识别工具

未完全完成
基于 Vue 3 + TypeScript + AssemblyAI 的视频语音识别应用。

## 功能特性

- 🎥 支持视频文件上传（拖拽或点击上传）
- 🎤 使用 AssemblyAI 识别视频中的语音内容
- 📝 自动生成转录文本、摘要和章节信息
- 💾 本地缓存机制，避免重复处理相同视频
- 🎨 现代化的用户界面
- 📱 响应式设计

## 环境要求

- Node.js ^20.19.0 或 >=22.12.0
- npm 或 yarn

## 快速开始

### 1. 安装依赖

```sh
npm install
```

### 2. 配置 AssemblyAI API Key

1. 访问 [AssemblyAI](https://www.assemblyai.com/) 注册账号并获取 API Key
2. 在项目根目录创建 `.env` 文件，内容如下：

```env
VITE_ASSEMBLYAI_API_KEY=your_api_key_here
```

3. 将 `your_api_key_here` 替换为您的实际 API Key

**完整示例**：
```env
# AssemblyAI API 配置
VITE_ASSEMBLYAI_API_KEY=a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6
```

**重要提示**：
- AssemblyAI 提供免费试用额度，无需绑定信用卡
- 请确保 `.env` 文件已添加到 `.gitignore`，避免泄露 API Key
- `.env` 文件不会被提交到版本控制系统

### 3. 启动开发服务器

```sh
npm run dev
```

### 4. 构建生产版本

```sh
npm run build
```

## 使用说明

1. **上传视频**：点击或拖拽视频文件到上传区域（支持 MP4、MOV、AVI 等格式，最大 100MB）
   - **注意**：AssemblyAI 会自动提取视频中的音频进行转录
2. **开始识别**：点击"开始识别视频"按钮
3. **查看结果**：识别完成后，结果会显示在下方的结果区域，包括：
   - **视频转录内容**：完整的语音转录文本（基本功能，所有计划都支持）
   - **内容摘要**：视频内容的简要总结（如果您的计划支持）
   - **视频章节**：自动识别的时间点和章节标题（如果您的计划支持）

**重要提示**：
- AssemblyAI 免费计划仅支持基本转录功能
- 章节和摘要功能可能需要付费计划
- 如果您的计划不支持高级功能，系统会自动降级到基本转录功能

## 技术栈

- **前端框架**：Vue 3 (Composition API)
- **构建工具**：Vite
- **类型系统**：TypeScript
- **AI 服务**：AssemblyAI（语音识别和转录）
- **样式**：CSS（Scoped Styles）

## 优化特性

### 减少 API 调用

- **本地缓存**：已处理的视频结果会保存在浏览器本地存储中（24小时有效期）
- **智能检测**：相同文件（相同名称、大小和修改时间）会直接使用缓存结果
- **自动降级**：如果高级功能不支持，自动降级到基本转录功能，避免额外错误

### 功能说明

- **基本转录**：所有计划都支持，提供完整的语音转文字功能
- **高级功能**（需付费计划）：
  - 自动章节生成
  - 内容摘要生成

## 项目结构

```
src/
├── components/
│   └── VideoAnalyzer.vue       # 视频识别组件
├── services/
│   └── assemblyAiService.ts    # AssemblyAI 服务封装
├── types/
│   └── index.ts                # TypeScript 类型定义
├── App.vue                     # 根组件
└── main.ts                     # 应用入口
```

## 注意事项

1. **API Key 安全**：
   - 确保 `.env` 文件已添加到 `.gitignore`
   - 不要将 API Key 提交到版本控制系统
   - 在生产环境中考虑使用后端代理来保护 API Key

2. **视频大小限制**：
   - 前端限制：100MB
   - AssemblyAI API 可能有其他限制，请参考官方文档

3. **浏览器兼容性**：
   - 推荐使用现代浏览器（Chrome、Edge、Firefox 等）
   - 需要支持 File API、Fetch API 和 LocalStorage

4. **处理时间**：
   - 视频处理是异步的，可能需要几分钟时间
   - 处理进度会实时显示

5. **缓存机制**：
   - 缓存基于文件名、大小和修改时间
   - 缓存有效期为24小时
   - 清除浏览器缓存会删除所有本地缓存

## 推荐开发工具

- **IDE**：[VS Code](https://code.visualstudio.com/) + [Vue Language Features (Volar)](https://marketplace.visualstudio.com/items?itemName=Vue.volar)
- **浏览器扩展**：[Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)

## 参考文档

- [Vue 3 文档](https://vuejs.org/)
- [Vite 文档](https://vite.dev/)
- [AssemblyAI 文档](https://www.assemblyai.com/docs)
- [AssemblyAI API 参考](https://www.assemblyai.com/docs/api-reference)

## 许可证

MIT
