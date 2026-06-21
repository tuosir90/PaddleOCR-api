# 本地大模型 API 配置

## 配置

- URL：`https://api3.wlai.vip/v1/chat/completions`
- 协议：OpenAI 兼容 Chat Completions
- 模型：`gpt-5.4-nano-2026-03-17`
- 请求头：`Authorization: Bearer <API_KEY>`
- 环境变量：`OCR_LLM_API_KEY`

不要把完整 API key 写入仓库。

PowerShell：

```powershell
$env:OCR_LLM_API_KEY = "<your-full-api-key>"
```

## 请求字段

```json
{
  "model": "gpt-5.4-nano-2026-03-17",
  "temperature": 0,
  "messages": []
}
```

## 系统提示词

```text
你是严格的中文门店信息抽取器，只返回合法 JSON。店铺名优先取截图顶部店铺标题。地址可能由多行组成，需要合并短后缀。低置信度孤立字符如果破坏地址结构，应视为 OCR 噪声。电话只输出连续数字。不要根据常识补全截图里没有出现的内容。
```

## 用户提示词模板

```text
图1 OCR：
{image1_ocr_lines}

图2 OCR：
{image2_ocr_lines}

请提取 shop_name、address、phone，只输出 JSON。
```

## 返回格式

```json
{
  "shop_name": "",
  "address": "",
  "phone": "",
  "confidence": "高/中/低",
  "notes": ""
}
```

## Python 调用

```python
import os
import requests

url = "https://api3.wlai.vip/v1/chat/completions"

payload = {
    "model": "gpt-5.4-nano-2026-03-17",
    "temperature": 0,
    "messages": [
        {
            "role": "system",
            "content": "你是严格的中文门店信息抽取器，只返回合法 JSON。店铺名优先取截图顶部店铺标题。地址可能由多行组成，需要合并短后缀。低置信度孤立字符如果破坏地址结构，应视为 OCR 噪声。电话只输出连续数字。不要根据常识补全截图里没有出现的内容。",
        },
        {
            "role": "user",
            "content": "图1 OCR：\n{image1_ocr_lines}\n\n图2 OCR：\n{image2_ocr_lines}\n\n请提取 shop_name、address、phone，只输出 JSON。",
        },
    ],
}

resp = requests.post(
    url,
    headers={
        "Authorization": f"Bearer {os.environ['OCR_LLM_API_KEY']}",
        "Content-Type": "application/json",
    },
    json=payload,
    timeout=45,
)
resp.raise_for_status()
print(resp.json()["choices"][0]["message"]["content"])
```

## 已验证

HTTP 状态：`200`

测试图片：

```text
D:\Users\ASUS\Desktop\ocr\3.jpeg
D:\Users\ASUS\Desktop\ocr\4.jpeg
```

模型返回：

```json
{
  "shop_name": "宜香姑娘·宜昌烧烤(融公馆店",
  "address": "湖北省宜昌市伍家岗区融创融公馆S1商业幢1层000109号房",
  "phone": "15997567650",
  "confidence": "中",
  "notes": "店铺名取顶部标题；地址按“幢1”与“层000109号房”合并；电话提取“商家电话”后的连续数字。图2地址中间疑似噪声未参与合并。"
}
```

用量：

```text
prompt_tokens: 1038
completion_tokens: 117
total_tokens: 1155
service total_duration_ms: 797
```
