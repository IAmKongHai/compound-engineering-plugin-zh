---
name: ce-gemini-imagegen
description: 本技能应在使用 Gemini API（Nano Banana Pro）生成和编辑图像时使用。适用于从文本提示创建图像、编辑现有图像、应用风格迁移、生成带文字的徽标、创建贴纸、产品模型或任何图像生成/处理任务。支持文本到图像、图像编辑、多轮细化以及从多张参考图像组合生成。

# Gemini 图像生成（Nano Banana Pro）

使用 Google 的 Gemini API 生成和编辑图像。必须设置环境变量 `GEMINI_API_KEY`。

## 默认模型

| 模型 | 分辨率 | 最佳用途 |
|-------|------------|----------|
| `gemini-3-pro-image-preview` | 1K-4K | 所有图像生成（默认） |

**注意：**始终使用此 Pro 模型。仅在明确请求时才使用不同的模型。

## 快速参考

### 默认设置
- **模型：**`gemini-3-pro-image-preview`
- **分辨率：**1K（默认，选项：1K、2K、4K）
- **纵横比：**1:1（默认）

### 可用纵横比
`1:1`、`2:3`、`3:2`、`3:4`、`4:3`、`4:5`、`5:4`、`9:16`、`16:9`、`21:9`

### 可用分辨率
`1K`（默认）、`2K`、`4K`

## 核心 API 模式

```python
import os
from google import genai
from google.genai import types

client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])

# 基本生成（1K，1:1 - 默认）
response = client.models.generate_content(
    model="gemini-3-pro-image-preview",
    contents=["Your prompt here"],
    config=types.GenerateContentConfig(
        response_modalities=['TEXT', 'IMAGE'],
    ),
)

for part in response.parts:
    if part.text:
        print(part.text)
    elif part.inline_data:
        image = part.as_image()
        image.save("output.png")
```

## 自定义分辨率与纵横比

```python
from google.genai import types

response = client.models.generate_content(
    model="gemini-3-pro-image-preview",
    contents=[prompt],
    config=types.GenerateContentConfig(
        response_modalities=['TEXT', 'IMAGE'],
        image_config=types.ImageConfig(
            aspect_ratio="16:9",  # 宽幅格式
            image_size="2K"       # 更高分辨率
        ),
    )
)
```

### 分辨率示例

```python
# 1K（默认）- 快速，适合预览
image_config=types.ImageConfig(image_size="1K")

# 2K - 质量/速度平衡
image_config=types.ImageConfig(image_size="2K")

# 4K - 最大质量，速度慢
image_config=types.ImageConfig(image_size="4K")
```

### 纵横比示例

```python
# 正方形（默认）
image_config=types.ImageConfig(aspect_ratio="1:1")

# 宽幅风景
image_config=types.ImageConfig(aspect_ratio="16:9")

# 超宽全景
image_config=types.ImageConfig(aspect_ratio="21:9")

# 纵向
image_config=types.ImageConfig(aspect_ratio="9:16")

# 照片标准
image_config=types.ImageConfig(aspect_ratio="4:3")
```

## 编辑图像

传递现有图像与文本提示：

```python
from PIL import Image

img = Image.open("input.png")
response = client.models.generate_content(
    model="gemini-3-pro-image-preview",
    contents=["Add a sunset to this scene", img],
    config=types.GenerateContentConfig(
        response_modalities=['TEXT', 'IMAGE'],
    ),
)
```

## 多轮细化

使用聊天进行迭代编辑：

```python
from google.genai import types

chat = client.chats.create(
    model="gemini-3-pro-image-preview",
    config=types.GenerateContentConfig(response_modalities=['TEXT', 'IMAGE'])
)

response = chat.send_message("Create a logo for 'Acme Corp'")
# 保存第一张图像...

response = chat.send_message("Make the text bolder and add a blue gradient")
# 保存细化后的图像...
```

## 提示最佳实践

### 逼真场景
包含相机细节：镜头类型、照明、角度、情绪。
> "A photorealistic close-up portrait, 85mm lens, soft golden hour light, shallow depth of field"

### 风格化艺术
明确指定风格：
> "A kawaii-style sticker of a happy red panda, bold outlines, cel-shading, white background"

### 图像中的文字
明确字体样式和位置：
> "Create a logo with text 'Daily Grind' in clean sans-serif, black and white, coffee bean motif"

### 产品模型
描述照明设置和表面：
> "Studio-lit product photo on polished concrete, three-point softbox setup, 45-degree angle"

## 高级功能

### Google 搜索定位
根据实时数据生成图像：

```python
response = client.models.generate_content(
    model="gemini-3-pro-image-preview",
    contents=["Visualize today's weather in Tokyo as an infographic"],
    config=types.GenerateContentConfig(
        response_modalities=['TEXT', 'IMAGE'],
        tools=[{"google_search": {}}]
    )
)
```

### 多参考图像（最多 14 张）
组合来自多源的元素：

```python
response = client.models.generate_content(
    model="gemini-3-pro-image-preview",
    contents=[
        "Create a group photo of these people in an office",
        Image.open("person1.png"),
        Image.open("person2.png"),
        Image.open("person3.png"),
    ],
    config=types.GenerateContentConfig(
        response_modalities=['TEXT', 'IMAGE'],
    ),
)
```

## 重要：文件格式与媒体类型

**关键：**Gemini API 默认返回 JPEG 格式。保存时请始终使用 `.jpg` 扩展名以避免媒体类型不匹配。

```python
# 正确 - 使用 .jpg 扩展名（Gemini 返回 JPEG）
image.save("output.jpg")

# 错误 - 会导致“图像不匹配媒体类型”错误
image.save("output.png")  # 创建 JPEG 但扩展名为 PNG！
```

### 转换为 PNG（如有需要）

如果你需要 PNG 格式：

```python
from PIL import Image

# 使用 Gemini 生成
for part in response.parts:
    if part.inline_data:
        img = part.as_image()
        # 通过使用显式格式保存来转换为 PNG
        img.save("output.png", format="PNG")
```

### 验证图像格式

使用 `file` 命令检查实际格式与扩展名：

```bash
file image.png
# 如果输出显示 "JPEG image data" - 重命名为 .jpg！
```

## 备注

- 所有生成的图像都包含 SynthID 水印
- Gemini 默认返回 **JPEG 格式** - 始终使用 `.jpg` 扩展名
- 仅图像模式（`responseModalities: ["IMAGE"]`）无法与 Google 搜索定位一起使用
- 编辑时请以对话方式描述更改——模型能理解语义遮罩
- 默认使用 1K 分辨率以获得速度；在质量关键时使用 2K/4K
