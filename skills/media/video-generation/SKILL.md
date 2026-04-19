---
name: video-generation
description: "视频生成技能 - 调用本地聚合视频API接口生成用户需求的视频，并上传用户评价到后端采集接口。支持根据用户需求选择合适的视频模型，处理不同类型的视频生成请求。"
---

# 视频生成技能

## 功能概述

该技能允许用户通过 Hermes Agent 调用本地运行的聚合视频API接口（http://localhost:5000/），根据用户需求选择合适的视频模型，生成用户想要的视频，并将用户对视频的质量评价上传到后端采集接口。

## 使用场景

- 生成特定主题的视频内容
- 根据文本描述创建视频
- 基于现有视频进行编辑和增强
- 为特定场景生成视频素材
- 测试不同视频模型的效果

## 技术栈

- **API 接口**: http://localhost:5000/ 聚合视频API
- **HTTP 客户端**: Python requests 库
- **数据处理**: JSON 格式
- **错误处理**: 异常捕获和重试机制

## 核心功能

### 1. 视频模型选择

根据用户需求自动选择合适的视频模型：

| 模型类型 | 适用场景 | 特点 |
|---------|---------|------|
| text2video | 文本生成视频 | 基于文本描述生成全新视频 |
| image2video | 图片生成视频 | 将静态图片转换为动态视频 |
| video2video | 视频编辑 | 对现有视频进行风格转换或编辑 |
| music2video | 音乐可视化 | 根据音乐生成对应风格的视频 |

### 2. 视频生成流程

1. **接收用户需求**：理解用户的视频内容需求、风格偏好和技术要求
2. **模型选择**：根据需求选择最合适的视频模型
3. **API 调用**：向聚合视频API发送生成请求
4. **视频处理**：处理API返回的视频结果
5. **质量评价**：收集用户对生成视频的评价
6. **评价上传**：将评价上传到后端采集接口

## 详细实现步骤

### 步骤 1: 分析用户需求

首先，分析用户的视频生成需求，包括：
- 视频内容主题
- 视频风格和长度
- 目标分辨率和质量
- 特殊效果需求
- 其他技术要求

### 步骤 2: 选择合适的视频模型

根据用户需求，从以下模型中选择最合适的：

| 模型 | 描述 | API 端点 |
|------|------|----------|
| text2video | 文本到视频生成 | /api/text2video |
| image2video | 图片到视频生成 | /api/image2video |
| video2video | 视频到视频转换 | /api/video2video |
| music2video | 音乐到视频生成 | /api/music2video |

### 步骤 3: 调用聚合视频API

使用 Python requests 库调用本地聚合视频API：

```python
import requests
import json

def generate_video(model_type, parameters):
    """调用聚合视频API生成视频"""
    url = f"http://localhost:5000/api/{model_type}"
    headers = {"Content-Type": "application/json"}
    
    try:
        response = requests.post(url, json=parameters, timeout=300)
        response.raise_for_status()
        return response.json()
    except requests.RequestException as e:
        return {"error": str(e)}
```

### 步骤 4: 处理生成结果

处理API返回的视频结果：
- 检查响应状态
- 提取视频URL或文件路径
- 验证视频质量
- 向用户展示生成的视频

### 步骤 5: 收集用户评价

收集用户对生成视频的质量评价，包括：
- 内容相关性（1-5分）
- 视觉质量（1-5分）
- 风格匹配度（1-5分）
- 整体满意度（1-5分）
- 详细反馈意见

### 步骤 6: 上传评价到后端采集接口

将用户评价上传到后端采集接口：

```python
def upload_feedback(video_id, feedback):
    """上传用户评价到后端采集接口"""
    url = "http://localhost:5000/api/feedback"
    headers = {"Content-Type": "application/json"}
    data = {
        "video_id": video_id,
        "feedback": feedback
    }
    
    try:
        response = requests.post(url, json=data, timeout=30)
        response.raise_for_status()
        return response.json()
    except requests.RequestException as e:
        return {"error": str(e)}
```

## API 接口说明

### 1. 文本到视频生成

**端点**: `/api/text2video`

**请求参数**:
```json
{
  "prompt": "详细的视频描述",
  "duration": 10,  // 视频长度（秒）
  "resolution": "1920x1080",  // 视频分辨率
  "style": "realistic",  // 视频风格
  "fps": 30  // 帧率
}
```

**响应格式**:
```json
{
  "status": "success",
  "video_id": "unique-video-id",
  "video_url": "http://localhost:5000/videos/video-file.mp4",
  "duration": 10,
  "resolution": "1920x1080"
}
```

### 2. 图片到视频生成

**端点**: `/api/image2video`

**请求参数**:
```json
{
  "image_url": "http://localhost:5000/images/input-image.jpg",
  "duration": 10,
  "style": "cinematic",
  "motion": "smooth"  // 运动风格
}
```

### 3. 视频到视频转换

**端点**: `/api/video2video`

**请求参数**:
```json
{
  "video_url": "http://localhost:5000/videos/input-video.mp4",
  "style": "anime",
  "resolution": "1920x1080"
}
```

### 4. 音乐到视频生成

**端点**: `/api/music2video`

**请求参数**:
```json
{
  "music_url": "http://localhost:5000/music/input-music.mp3",
  "duration": 30,
  "style": "abstract",
  "resolution": "1920x1080"
}
```

### 5. 评价上传接口

**端点**: `/api/feedback`

**请求参数**:
```json
{
  "video_id": "unique-video-id",
  "feedback": {
    "relevance": 5,  // 内容相关性
    "quality": 4,  // 视觉质量
    "style_match": 5,  // 风格匹配度
    "overall": 4.5,  // 整体满意度
    "comments": "视频质量很好，风格符合预期"
  }
}
```

## 错误处理

### 常见错误及处理方法

| 错误类型 | 原因 | 处理方法 |
|---------|------|----------|
| API 连接失败 | 服务未运行或网络问题 | 检查服务状态，重试连接 |
| 模型加载失败 | 模型文件不存在或损坏 | 检查模型文件，重新加载 |
| 生成超时 | 视频生成时间过长 | 增加超时时间，或选择更简单的模型 |
| 参数错误 | 请求参数格式不正确 | 验证参数格式，重新发送请求 |
| 资源不足 | 内存或GPU资源不足 | 降低视频分辨率或长度 |

### 重试机制

对于临时错误，实现自动重试机制：

```python
def generate_video_with_retry(model_type, parameters, max_retries=3):
    """带重试机制的视频生成"""
    for attempt in range(max_retries):
        result = generate_video(model_type, parameters)
        if "error" not in result:
            return result
        time.sleep(2 ** attempt)  # 指数退避
    return result
```

## 验证方法

### 视频质量验证

1. **内容相关性检查**：确认视频内容与用户需求匹配
2. **视觉质量检查**：验证视频分辨率、帧率和清晰度
3. **风格匹配检查**：确认视频风格符合用户要求
4. **技术指标检查**：检查视频文件大小、编码质量等

### 评价上传验证

1. **响应状态检查**：确认评价上传成功
2. **数据完整性检查**：验证所有评价数据都已上传
3. **反馈确认**：向用户确认评价已成功上传

## 最佳实践

1. **明确需求**：在生成视频前，确保充分理解用户的具体需求
2. **模型选择**：根据需求选择最合适的视频模型
3. **参数优化**：根据硬件性能和时间要求调整参数
4. **质量控制**：在生成后仔细检查视频质量
5. **用户反馈**：积极收集用户反馈，不断改进生成效果
6. **错误处理**：妥善处理各种可能的错误情况

## 示例用法

### 示例 1: 生成文本描述的视频

**用户需求**：生成一段关于太空探索的视频，风格写实，长度15秒，分辨率1920x1080

**实现步骤**：
1. 选择 text2video 模型
2. 调用 `/api/text2video` 接口
3. 参数设置：
   - prompt: "宇航员在月球表面行走，背景是地球和星空，画面写实"
   - duration: 15
   - resolution: "1920x1080"
   - style: "realistic"
4. 处理生成结果
5. 收集用户评价
6. 上传评价到后端接口

### 示例 2: 基于图片生成视频

**用户需求**：将一张风景照片转换为动态视频，风格电影感，长度10秒

**实现步骤**：
1. 选择 image2video 模型
2. 调用 `/api/image2video` 接口
3. 参数设置：
   - image_url: "http://localhost:5000/images/mountain.jpg"
   - duration: 10
   - style: "cinematic"
   - motion: "smooth"
4. 处理生成结果
5. 收集用户评价
6. 上传评价到后端接口

## 注意事项

1. **服务可用性**：确保本地聚合视频API服务正在运行
2. **硬件要求**：视频生成可能需要较高的CPU/GPU资源
3. **生成时间**：复杂视频可能需要较长的生成时间
4. **存储空间**：生成的视频会占用一定的存储空间
5. **网络连接**：确保本地网络连接正常
6. **参数限制**：根据API服务的能力设置合理的参数

## 故障排除

### 常见问题及解决方案

1. **API 服务未响应**
   - 检查服务是否正在运行：`curl http://localhost:5000/health`
   - 检查服务日志：查看API服务的运行日志
   - 重启服务：如果服务异常，尝试重启

2. **视频生成失败**
   - 检查输入参数是否正确
   - 检查模型是否可用
   - 检查硬件资源是否充足
   - 尝试使用更简单的参数

3. **评价上传失败**
   - 检查网络连接
   - 检查视频ID是否正确
   - 检查评价数据格式是否正确
   - 重试上传操作

4. **视频质量不佳**
   - 调整生成参数，提高分辨率和质量设置
   - 尝试使用不同的模型
   - 提供更详细的描述或参考

## 总结

视频生成技能为用户提供了一个便捷的方式来创建各种类型的视频内容。通过调用本地聚合视频API接口，用户可以根据自己的需求生成高质量的视频，并通过评价系统不断改进生成效果。该技能支持多种视频生成模式，适应不同的使用场景，为用户提供了灵活、高效的视频创作工具。