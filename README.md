# 🏛️ 华南农业大学校史馆数字展厅

基于PlayCanvas和3D Gaussian Splatting技术的虚拟校史馆，提供沉浸式的3D漫游体验。

![华南农业大学校史馆](logo.png)

## 🚀 在线体验

**GitHub Pages**: [https://[你的用户名].github.io/HuaNong_HistoryMuseum/](https://[你的用户名].github.io/HuaNong_HistoryMuseum/)

## 📱 功能特性

### 🎮 交互体验
- **3D场景漫游** - 自由探索虚拟校史馆
- **3DGS渲染** - 高精度点云展示技术
- **传送系统** - 快速场景切换
- **虚拟摇杆** - 移动端优化控制

### 🎨 视觉效果
- **实时渲染** - WebGL 2.0加速
- **渐进加载** - 流畅的体验过渡
- **响应式设计** - 适配各种设备
- **PWA支持** - 可安装的Web应用

### 📚 内容展示
- **多媒体集成** - 视频、图片、文字
- **Bilibili播放器** - 在线视频支持
- **交互式展品** - 点击查看详细信息
- **场景管理** - 智能资源加载

## 🛠️ 技术栈

- **引擎**: PlayCanvas v2.16.2
- **3D渲染**: 3D Gaussian Splatting
- **前端**: JavaScript (ES6+), ESM模块
- **样式**: CSS3
- **部署**: GitHub Pages

## 📁 项目结构

```
HuaNong_HistoryMuseum/
├── index.html              # 主入口文件
├── config.json             # 项目配置
├── manifest.json           # PWA配置
├── styles.css              # 样式文件
├── js/                     # JavaScript文件
│   └── index.mjs          # PlayCanvas引擎入口
├── esm-scripts/           # ESM模块系统
│   ├── Plugins/           # 插件系统
│   ├── Program/           # 项目脚本
│   └── scripts/           # 核心脚本
└── files/                 # 资源文件
```

## 🚀 本地运行

### 快速启动
```bash
# 使用Python
python -m http.server 8080

# 使用Node.js
npx http-server -p 8080
```

### 访问地址
打开浏览器访问: http://localhost:8080

## 📱 设备要求

### 推荐配置
- **浏览器**: Chrome 90+, Firefox 88+, Safari 14+
- **内存**: 4GB+ RAM
- **显卡**: 支持WebGL 2.0
- **网络**: 宽带连接 (首次加载52MB资源)

### 移动设备
- **iOS**: 12.0+ (支持WebGL)
- **Android**: 8.0+ (支持WebGL)
- **控制**: 触摸屏 + 虚拟摇杆

## 🔧 开发指南

### 环境搭建
1. 克隆仓库
2. 安装HTTP服务器
3. 启动本地服务
4. 开始开发

### 代码规范
- 使用ES6+语法
- 模块化组织代码
- 遵循PlayCanvas最佳实践
- 添加必要的注释

## 📊 性能优化

### 加载优化
- 资源按需加载
- 纹理压缩
- 模型简化
- 缓存策略

### 渲染优化
- 视锥体剔除
- LOD系统
- 批处理渲染
- 着色器优化

## 🤝 贡献指南

### 提交问题
1. 在Issues中描述问题
2. 提供复现步骤
3. 附上相关截图

### 提交代码
1. Fork仓库
2. 创建功能分支
3. 提交Pull Request
4. 等待代码审查

## 📄 许可证

本项目基于MIT许可证开源。

## 🙏 致谢

- **PlayCanvas团队** - 优秀的WebGL引擎
- **3DGS社区** - 开源的点云渲染技术
- **华南农业大学** - 项目内容支持
- **所有贡献者** - 代码和文档贡献

## 📞 联系支持

- **GitHub Issues**: [问题反馈](https://github.com/[你的用户名]/HuaNong_HistoryMuseum/issues)
- **项目主页**: [在线体验](https://[你的用户名].github.io/HuaNong_HistoryMuseum/)

---

**🦞 由OpenClaw助手部署 | 🏛️ 华南农业大学校史馆数字展厅**