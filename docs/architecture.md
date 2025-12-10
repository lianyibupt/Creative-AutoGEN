# 视频生成工作站 - 架构设计文档

## 1. 项目概览

### 1.1 项目简介
视频生成工作站是一个集内容策划、AI文案自动生成、TTS批量自动配音、AI图片素材合成、ASR自动提取语言字幕脚本、AI自由创作于一体的短视频生成工作站。该项目旨在方便管理每期视频项目，提供从文案创作到素材生成的完整工作流程。

### 1.2 核心功能
- **项目管理**: 以卡片形式管理批量项目，支持创建、删除、查看项目详情
- **文案生成**: 基于B站视频链接，AI自动生成TTS文案和图像提示词
- **TTS合成**: 支持单条与批量语音合成，集成情感提示功能
- **图片生成**: 基于Gemini API生成角色立绘和背景图片，支持参考图模式
- **ASR工具**: 集成第三方ASR工具自动提取字幕文件
- **自由创作**: 提供灵活的提示词管理和自定义绘图功能

### 1.3 技术栈
- **前端**: 原生HTML5 + CSS3 + JavaScript (ES6+)
- **后端**: Node.js + Express (内置HTTP服务器)
- **配置管理**: YAML配置文件
- **容器化**: Docker + Docker Compose
- **AI服务**: Gemini API (图像生成) + TTS API (语音合成)

## 2. 系统架构

### 2.1 整体架构图

```mermaid
graph TD
    A[用户浏览器] --> B[前端界面]
    B --> C[Node.js服务器]
    C --> D[文件系统]
    C --> E[外部AI服务]
    C --> F[ASR工具]
    
    subgraph "前端层"
        B1[HTML页面]
        B2[CSS样式]
        B3[JavaScript逻辑]
    end
    
    subgraph "服务层"
        C1[HTTP服务器]
        C2[API路由处理]
        C3[文件操作]
        C4[配置管理]
    end
    
    subgraph "数据层"
        D1[项目文件]
        D2[配置文件]
        D3[生成资源]
    end
    
    subgraph "AI服务层"
        E1[Gemini API]
        E2[TTS API]
    end
    
    A --> B
    B --> C1
    C1 --> C2
    C2 --> C3
    C2 --> C4
    C3 --> D
    C2 --> E
    C2 --> F
```

### 2.2 部署架构

```mermaid
graph TD
    A[Docker容器] --> B[Node.js应用]
    A --> C[配置文件]
    A --> D[数据卷]
    
    E[宿主机] --> F[端口映射:8765]
    E --> G[数据持久化]
    
    H[用户] --> I[浏览器访问]
    I --> F
    
    subgraph "容器内部"
        B
        C
        D
    end
    
    subgraph "宿主机"
        E
        F
        G
    end
```

## 3. 项目目录结构

```
Video-Materials-AutoGEN-Workstation/
├── asr/                              # ASR工具目录
│   ├── app/                         # ASR应用代码
│   │   ├── bk_asr/                  # ASR核心模块
│   │   │   ├── ASRData.py
│   │   │   ├── BaseASR.py
│   │   │   ├── BcutASR.py
│   │   │   ├── JianYingASR.py
│   │   │   ├── KuaiShouASR.py
│   │   │   └── WhisperASR.py
│   │   ├── asr_gui.py               # ASR GUI界面
│   │   └── check_update.py
│   ├── runtime/                     # Python运行时环境
│   ├── AsrTools.exe                 # Windows可执行文件
│   └── ffmpeg.exe                   # 音视频处理工具
├── css/                              # 前端样式文件
│   └── style.css                    # 主样式文件
├── img/                              # 图片资源
│   ├── 1.png - 6.png               # 界面截图
│   └── 数据.png                      # 数据统计图
├── js/                               # 前端JavaScript
│   └── app.js                       # 主应用逻辑
├── docs/                             # 文档目录
│   └── architecture.md              # 本架构文档
├── .dockerignore                     # Docker忽略文件
├── .gitignore                        # Git忽略文件
├── Dockerfile                        # Docker镜像定义
├── docker-compose.yml               # Docker Compose配置
├── env.example.yaml                 # 配置示例文件
├── index.html                        # 主页面
├── package.json                      # Node.js项目配置
├── package-lock.json                # 依赖锁文件
├── README.md                         # 项目说明
├── server.js                         # 后端服务器主文件
└── start.bat                        # Windows启动脚本
```

## 4. 模块设计

### 4.1 前端模块

#### 4.1.1 页面结构
- **主页**: 项目列表展示，支持项目创建和管理
- **工作区**: 多标签页设计，集成所有功能模块
- **模态框**: 项目创建、提示词管理等交互界面

#### 4.1.2 核心模块

```javascript
// 应用状态管理
const APP_STATE = {
    projects: [],              // 项目列表
    currentProject: null,     // 当前项目
    currentCopywriting: null, // 当前文案
    checkboxStates: {},       // 复选框状态
    generatingTasks: {},      // 生成任务状态
    ttsDefaults: null,       // TTS默认配置
    defaultProjectRoot: ''   // 默认项目根目录
};
```

#### 4.1.3 功能模块
- **项目管理**: 创建、加载、删除项目
- **文案生成**: B站视频链接解析和AI文案生成
- **TTS合成**: 语音合成和情感提示
- **图片生成**: 角色和背景图片生成
- **自由创作**: 自定义绘图和提示词管理

### 4.2 后端模块

#### 4.2.1 API路由设计

| 路由 | 方法 | 功能描述 |
|------|------|----------|
| `/api/save-copywriting` | POST | 保存文案文件 |
| `/api/generate-tts` | POST | 生成TTS语音 |
| `/api/open-tts-folder` | POST | 打开TTS文件夹 |
| `/api/open-project-folder` | POST | 打开项目目录 |
| `/api/default-tts-config` | GET | 获取默认TTS配置 |
| `/api/open-asr-tool` | POST | 启动ASR工具 |
| `/api/generate-image-text` | POST | 文本模式生成图片 |
| `/api/generate-image-reference` | POST | 参考图模式生成图片 |
| `/api/save-draft` | POST | 保存工作草稿 |
| `/api/load-draft` | POST | 加载工作草稿 |
| `/api/clear-draft` | POST | 清空草稿 |
| `/api/open-image-folder` | POST | 打开图片文件夹 |
| `/api/free-create-image` | POST | 自由创作图片 |
| `/api/save-free-create-image` | POST | 保存自由创作图片 |
| `/api/get-image` | GET | 获取图片预览 |

#### 4.2.2 核心服务
- **文件服务**: 静态文件服务和资源管理
- **配置管理**: YAML配置文件读取和解析
- **API代理**: 外部AI服务调用和结果处理
- **进程管理**: ASR工具启动和外部程序调用

### 4.3 数据模型

#### 4.3.1 项目结构
```
项目目录/
├── 文案/                    # 文案文件夹
│   ├── TTS文案.json        # TTS文案数据
│   ├── 图像文案.json        # 图像提示词数据
│   └── 完整数据.json        # 完整项目数据
├── tts/                     # TTS音频文件夹
│   ├── {编号}.wav          # 音频文件
│   └── text/               # 文本文件夹
│       └── {编号}.txt      # 对应文本
├── image/                   # 图片文件夹
│   ├── character/          # 角色图片
│   └── background/         # 背景图片
└── .draft/                  # 草稿文件夹
    └── workspace-draft.json # 工作草稿
```

#### 4.3.2 数据结构

**项目数据结构**
```javascript
{
    "id": "项目ID",
    "name": "项目名称",
    "path": "项目路径",
    "createdAt": "创建时间",
    "updatedAt": "更新时间"
}
```

**文案数据结构**
```javascript
{
    "TTS文案": [
        {
            "text": "文案内容",
            "scene": "场景描述",
            "emotion": "情感提示"
        }
    ],
    "图像文案": [
        {
            "type": "character|background",
            "prompt": "提示词内容",
            "description": "图片描述"
        }
    ]
}
```

## 5. 数据流设计

### 5.1 文案生成流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant F as 前端
    participant S as 服务器
    participant E as 外部服务
    
    U->>F: 输入视频链接
    F->>S: 请求文案生成
    S->>E: 调用AI服务
    E-->>S: 返回文案数据
    S-->>F: 返回处理结果
    F->>S: 保存文案文件
    S->>D: 写入文件系统
    S-->>F: 保存成功
    F-->>U: 显示结果
```

### 5.2 TTS合成流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant F as 前端
    participant S as 服务器
    participant T as TTS服务
    
    U->>F: 输入合成文本
    F->>S: 请求TTS合成
    S->>T: 调用TTS API
    T-->>S: 返回音频数据
    S->>D: 保存音频文件
    S-->>F: 返回文件信息
    F-->>U: 显示成功信息
```

### 5.3 图片生成流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant F as 前端
    participant S as 服务器
    participant G as Gemini API
    
    U->>F: 输入提示词
    F->>S: 请求图片生成
    S->>G: 调用Gemini API
    G-->>S: 返回图片数据
    S->>D: 保存图片文件
    S-->>F: 返回文件路径
    F-->>U: 显示预览
```

## 6. API详细设计

### 6.1 文案保存API

**请求格式**
```http
POST /api/save-copywriting
Content-Type: application/json

{
    "projectPath": "项目路径",
    "ttsData": [...],
    "imageData": [...]
}
```

**响应格式**
```json
{
    "success": true,
    "message": "文案保存成功",
    "path": "保存路径"
}
```

### 6.2 TTS生成API

**请求格式**
```http
POST /api/generate-tts
Content-Type: application/json

{
    "projectPath": "项目路径",
    "apiKey": "API密钥",
    "promptAudioUrl": "提示音频URL",
    "promptText": "提示文本",
    "inputs": "合成文本",
    "emoText": "情感文本",
    "useEmoText": true
}
```

**响应格式**
```json
{
    "success": true,
    "filename": "1.wav",
    "message": "语音生成成功"
}
```

### 6.3 图片生成API

**请求格式（文本模式）**
```http
POST /api/generate-image-text
Content-Type: application/json

{
    "projectPath": "项目路径",
    "imageType": "character|background",
    "prompt": "生成提示词",
    "aspectRatio": "16:9",
    "characterName": "角色名称",
    "backgroundName": "背景名称"
}
```

**响应格式**
```json
{
    "success": true,
    "file_path": "图片路径",
    "file_size": 123456,
    "message": "图片生成成功"
}
```

## 7. 部署架构

### 7.1 Docker部署

**Dockerfile配置**
```dockerfile
FROM node:20-alpine AS base
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY . .
ENV NODE_ENV=production
EXPOSE 8765
CMD ["npm", "start"]
```

**Docker Compose配置**
```yaml
version: "3.9"
services:
  video-workstation:
    build: .
    container_name: video-workstation
    ports:
      - "8765:8765"
    environment:
      - NODE_ENV=production
    volumes:
      - ./env.yaml:/app/env.yaml:ro
      - ./data:/data
    restart: unless-stopped
```

### 7.2 环境配置

**配置文件结构（env.yaml）**
```yaml
# Gemini API配置
Gemini-API-KEY: 123456
Gemini-BASE-URL: http://127.0.0.1:5345
Gemini-MODEL: gemini-2.5-flash-image

# TTS API配置
TTS-API-KEY: 
TTS-Prompt-Audio-URL: 
TTS-Prompt-Text:

# 默认项目保存根目录
Default-Project-Root: /data/projects
```

### 7.3 部署步骤

1. **源码部署**
   ```bash
   # 复制配置文件
   cp env.example.yaml env.yaml
   
   # 填写API密钥和配置
   # 安装依赖
   npm install
   
   # 启动服务
   npm start
   ```

2. **Docker部署**
   ```bash
   # 构建镜像
   docker build -t video-workstation .
   
   # 运行容器
   docker-compose up -d
   ```

## 8. 安全设计

### 8.1 配置安全
- **API密钥管理**: 通过环境变量和配置文件分离敏感信息
- **文件访问控制**: 严格的路径验证和文件操作权限
- **输入验证**: 对所有用户输入进行验证和清理

### 8.2 网络安全
- **CORS配置**: 跨域请求控制和来源验证
- **请求限流**: 防止API滥用和DDoS攻击
- **错误处理**: 避免泄露敏感的错误信息

### 8.3 数据安全
- **文件路径安全**: 防止目录遍历攻击
- **数据验证**: 对所有输入数据进行严格验证
- **访问日志**: 记录关键操作和异常行为

## 9. 测试策略

### 9.1 单元测试
- **前端测试**: JavaScript函数和UI组件测试
- **后端测试**: API接口和业务逻辑测试
- **配置测试**: 配置文件解析和验证测试

### 9.2 集成测试
- **API集成**: 前后端接口集成测试
- **外部服务**: AI服务调用和响应处理测试
- **文件操作**: 文件读写和路径处理测试

### 9.3 端到端测试
- **用户流程**: 完整的文案生成和素材制作流程
- **异常处理**: 错误情况和边界条件测试
- **性能测试**: 大文件处理和高并发场景测试

## 10. 性能优化

### 10.1 前端优化
- **资源压缩**: CSS和JavaScript文件压缩
- **图片优化**: 图片懒加载和压缩处理
- **缓存策略**: 浏览器缓存和本地存储优化

### 10.2 后端优化
- **异步处理**: 文件操作和API调用的异步处理
- **内存管理**: 大文件处理的内存优化
- **连接池**: 外部服务连接的管理和复用

### 10.3 存储优化
- **文件组织**: 合理的目录结构和文件命名
- **数据压缩**: 配置数据和临时文件的压缩
- **清理策略**: 临时文件和历史数据的自动清理

## 11. 扩展性设计

### 11.1 模块化架构
- **插件系统**: 支持自定义功能模块的插件机制
- **API扩展**: 易于添加新的API接口和功能
- **配置扩展**: 灵活的配置项和参数管理

### 11.2 服务扩展
- **多AI服务**: 支持集成多个AI服务提供商
- **存储后端**: 支持本地存储和云存储后端
- **处理引擎**: 可扩展的媒体处理引擎架构

### 11.3 水平扩展
- **容器化**: 基于Docker的容器化部署
- **负载均衡**: 支持多实例部署和负载均衡
- **数据分片**: 大规模数据的分布式处理

## 12. 维护与监控

### 12.1 日志管理
- **操作日志**: 记录用户操作和系统行为
- **错误日志**: 详细的错误信息和堆栈跟踪
- **性能日志**: 关键操作的性能指标记录

### 12.2 监控指标
- **系统指标**: CPU、内存、磁盘使用率监控
- **应用指标**: API响应时间、错误率统计
- **业务指标**: 项目创建数、素材生成量统计

### 12.3 健康检查
- **服务状态**: 应用服务的健康状态检查
- **依赖检查**: 外部服务的可用性验证
- **资源监控**: 文件系统和存储空间的监控

## 13. 路线图

### 13.1 近期目标（1-3个月）
- [ ] **架构重构**: 基于LangGraph架构重新设计系统
- [ ] **性能优化**: 提升大文件处理和多任务并发性能
- [ ] **用户体验**: 改进界面交互和响应速度

### 13.2 中期目标（3-6个月）
- [ ] **多语言支持**: 支持英文和其他语言界面
- [ ] **云存储集成**: 集成阿里云OSS、AWS S3等云存储
- [ ] **协作功能**: 支持多用户协作和项目管理

### 13.3 长期目标（6-12个月）
- [ ] **AI模型集成**: 支持更多AI模型和服务提供商
- [ ] **移动端**: 开发移动端应用和PWA支持
- [ ] **企业版**: 推出企业级版本和SaaS服务

### 13.4 技术债务
- [ ] **代码重构**: 优化代码结构和模块化设计
- [ ] **测试覆盖**: 提高单元测试和集成测试覆盖率
- [ ] **文档完善**: 完善API文档和开发指南

## 14. 总结

视频生成工作站采用前后端分离的架构设计，通过模块化的方式集成了AI文案生成、TTS语音合成、图像生成等核心功能。系统具有良好的扩展性和可维护性，支持Docker容器化部署，为用户提供了完整的视频素材生成解决方案。

未来的发展方向将聚焦于架构优化、性能提升和功能扩展，通过引入更先进的AI技术和架构模式，为用户提供更加智能和高效的视频创作工具。