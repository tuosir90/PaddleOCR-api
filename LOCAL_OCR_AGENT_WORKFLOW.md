# OCR + Agent API 提取店铺信息

## 目标

从两张截图提取：

```json
{
  "shop_name": "",
  "address": "",
  "phone": ""
}
```

- 图 1：店铺名、地址
- 图 2：联系电话

## 流程

1. 读取两张截图。
2. 先做保守裁剪，避免裁掉目标文字：
   - 图 1：保留全宽，纵向 `19% - 84%`
   - 图 2：保留全宽，纵向 `72% - 100%`
3. 用 PaddleOCR 识别裁剪图。
4. 如果图 1 没有识别到地址，回退整图 OCR。
5. 如果图 2 没有识别到手机号，回退整图 OCR。
6. 把 OCR 行和置信度发给大模型。
7. 大模型提取 `shop_name`、`address`、`phone`，只返回 JSON。

## OCR 参数

```python
PaddleOCR(
    text_detection_model_name="PP-OCRv6_tiny_det",
    text_recognition_model_name="PP-OCRv6_tiny_rec",
    use_doc_orientation_classify=False,
    use_doc_unwarping=False,
    use_textline_orientation=False,
    engine="paddle",
    device="cpu",
)
```

## API 参数

- URL：`https://api3.wlai.vip/v1/chat/completions`
- 模型：`gpt-5.4-nano-2026-03-17`
- Key：从环境变量 `OCR_LLM_API_KEY` 读取

PowerShell：

```powershell
$env:OCR_LLM_API_KEY = "<your-full-api-key>"
```

## 大模型规则

```text
你是严格的中文门店信息抽取器，只返回合法 JSON。

规则：
1. 店铺名优先取截图顶部店铺标题，不要取标签、榜单、评分、图片文字。
2. 地址可能被 OCR 拆成多行，必须合并地址后面的短后缀。
3. 如果地址中间出现低置信度孤立字符，且破坏常见地址结构，视为 OCR 噪声。
4. 电话输出连续数字。
5. 不要根据常识补全截图里没有出现的内容。
```

返回格式：

```json
{
  "shop_name": "",
  "address": "",
  "phone": "",
  "confidence": "高/中/低",
  "notes": ""
}
```

## 地址合并

示例 1：

```text
湖北省宜昌市伍家岗区伍临路13号16栋105
C
铺
```

候选：

```text
湖北省宜昌市伍家岗区伍临路13号16栋105
湖北省宜昌市伍家岗区伍临路13号16栋105C
湖北省宜昌市伍家岗区伍临路13号16栋105C铺
湖北省宜昌市伍家岗区伍临路13号16栋105铺
```

应选择：

```text
湖北省宜昌市伍家岗区伍临路13号16栋105铺
```

示例 2：

```text
湖北省宜昌市伍家岗区融创融公馆S1商业幢1
3
层000109号房
```

其中 `3` 置信度很低，且破坏地址结构，应忽略。

应选择：

```text
湖北省宜昌市伍家岗区融创融公馆S1商业幢1层000109号房
```

## 本次测试

图片：

- `D:\Users\ASUS\Desktop\ocr\3.jpeg`
- `D:\Users\ASUS\Desktop\ocr\4.jpeg`

裁剪：

```text
3.jpeg: 720x1558, crop_box = [0, 296, 720, 1308]
4.jpeg: 720x1558, crop_box = [0, 1121, 720, 1558]
```

关键 OCR：

```text
宜香姑娘·宜昌烧烤(融公馆店
湖北省宜昌市伍家岗区融创融公馆S1商业幢1
3
层000109号房
商家电话：15997567650
```

提取结果：

```json
{
  "shop_name": "宜香姑娘·宜昌烧烤(融公馆店",
  "address": "湖北省宜昌市伍家岗区融创融公馆S1商业幢1层000109号房",
  "phone": "15997567650",
  "confidence": "中",
  "notes": "店铺名按截图可见文字输出；地址忽略低置信度孤立字符 3；电话来自商家电话。"
}
```

准确度：

```text
地址：正确
电话：正确
店铺名：按截图可见文字输出，右括号截图未完整显示；可后处理补成“宜香姑娘·宜昌烧烤(融公馆店)”
```

耗时：

```text
OCR 初始化：3.155 秒
图 1 裁剪 OCR：1.957 秒
图 2 裁剪 OCR：1.108 秒
本地 OCR 合计：6.297 秒
API 本地等待：4.939 秒
端到端总耗时：11.237 秒
```

API 用量：

```text
prompt_tokens: 1038
completion_tokens: 117
total_tokens: 1155
service total_duration_ms: 797
```

## 结论

裁剪后 OCR 速度明显快于整图 OCR。当前流程对两张截图可正确提取地址和电话；店铺名需要按业务规则决定是否补全右括号。
