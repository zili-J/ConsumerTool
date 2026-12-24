# 素材抽取协议与 Prompt v0.1

2026年12月19日 · @michale

## 目标与设计原则

本协议把「原始素材」变成「可确认的商品草稿」：它是一个只有输入和输出的纯函数，不依赖任何界面组件，也不绑定某一家模型。

- **素材先存后解析**：素材一进收件箱就写入本地（`inbox_item.status = pending`），解析失败也不会丢素材。
- **宁缺毋滥**：看不清、素材里没有的字段一律返回 `null`，由用户补，不让模型猜。
- **录入时不评价**：只有用户口述里自带的主观感受，才保留为「初印象」草稿。
- **模型可替换**：协议只规定 JSON 的形状，任何多模态接口都能接入。

## 输入协议 ExtractRequest

一次请求携带同一次购买的全部素材，外加当天日期和已知品牌表。

```ts
interface ExtractRequest {
  request_id: string;            // uuid，用于幂等与重试
  materials: Material[];         // 至少 1 项，建议图片不超过 4 张
  context: {
    today: string;               // "2026-12-19"，换算「昨天」「上周」
    timezone: string;            // "Asia/Shanghai"
    currency: string;            // 默认 "CNY"
  };
  known_brands: { id: string; name: string; aliases: string[] }[];
}

type Material =
  | { type: "image"; image_id: string; role: ImageRole; data_url: string }
  | { type: "text"; text: string };   // 复制的文案、订单文字、口述转写

type ImageRole =
  "receipt" | "order_screenshot" | "tag" | "package" | "product_photo" | "unknown";
```

- `data_url` 只出现在发给模型的请求里，不写入主数据库；发送前在客户端压缩到长边 1280px、JPEG 质量 0.8。
- `role` 由用户选图时可选标注，缺省为 `unknown`，由模型自行判断。
- `known_brands` 只传名称与别名，最多 300 个，按最近使用排序，用来让模型做品牌归一。
- 阶段一不做录音：语音用 iOS 键盘听写转成文字，作为 `text` 素材传入。

## 输出协议 ProductDraft

模型只返回一个 JSON 对象，形状固定；任何拿不准的字段用 `null`，同时给出置信度和证据来源。

```ts
interface ProductDraft {
  schema: "product_draft.v1";
  status: "ok" | "partial" | "failed";
  items: DraftItem[];                  // 一张小票可含多件商品
  warnings: Warning[];
  sensitive_detected: ("phone" | "address" | "name" | "payment_tail")[];
}

interface DraftItem {
  brand: {
    name: string | null;               // 素材中的原文写法
    matched_brand_id: string | null;   // 命中 known_brands 时填
    confidence: number;                // 0–1
  };
  product_name: string | null;
  category: "food" | "household" | "personal_care" | "apparel"
          | "shoes_bags" | "digital" | "home" | "other" | null;
  subcategory: string | null;          // 自由文本，如「酱油」「羽绒服」
  variant: string | null;              // 颜色、尺码、口味
  quantity: number | null;
  unit_price: number | null;           // 元，折后实付单价
  total_price: number | null;
  bought_at: string | null;            // YYYY-MM-DD
  channel: string | null;              // 淘宝、京东、盒马、门店名
  attrs: Attr[];
  first_impression: string | null;     // 仅限用户自己说过的感受
  field_confidence: Partial<Record<
    "product_name" | "unit_price" | "bought_at" | "channel", number>>;
  evidence: number[];                  // 对应 materials 的下标
}

interface Attr {
  key: string;                         // 简短中文，如「净含量」
  value: string;
  source: "image" | "text" | "inferred";
  confidence: number;
}

interface Warning {
  code: "BLURRY_IMAGE" | "BRAND_MISSING" | "PRICE_AMBIGUOUS" | "DATE_MISSING"
      | "DATE_RELATIVE" | "MULTI_ITEM" | "NON_PURCHASE" | "UNREADABLE";
  message: string;
  item_index?: number;
}
```

字段规则：

- `status`：`ok` 表示品牌或商品名、价格、日期都有值；`partial` 表示核心字段里有 `null`；`failed` 表示一件商品都没识别出来。
- 价格单位为元，以折后实付为准；分不清单价和总价时，只填能确定的那个，并加 `PRICE_AMBIGUOUS`。
- 日期缺失时不由模型猜；界面默认填今天并标黄，提示用户核对。
- `attrs` 按品类取对未来决策有用的参数：食品取净含量、配料前三、产地、保质期；衣鞋取面料成分、尺码、版型描述、颜色；数码家居取型号、关键规格、功率或容量。
- 品类 `category` 只用上面这个粗枚举，细分写进 `subcategory`，不做固定表单。
- 客户端用 zod 或 ajv 校验返回值，校验不通过按「非法 JSON」处理，走兜底流程。
- 模型输出里禁止出现手机号、地址、姓名、支付尾号，只在 `sensitive_detected` 里报类型。

## Prompt

分两段：system 固定不变，user 每次由客户端按模板拼装。版本号记为 `extract_prompt_v1`，每次入库写进草稿记录，方便日后回溯。

System prompt：

```text
你是「消费记录结构化助手」。任务：从用户提供的购物素材（小票、吊牌、包装、订单截图、文字）中提取商品信息，并按 product_draft.v1 输出。

输出要求
1. 只输出一个 JSON 对象，不要任何解释文字，不要 Markdown 代码块。
2. 字段含义与枚举严格按给定 schema；拿不准的字段填 null，不要编造。
3. 品牌、价格、日期禁止推断：素材里没有就填 null。
4. 品类、子品类可以依常识判断；凡是推断得来的 attrs，source 填 "inferred" 并降低 confidence。

提取规则
5. 价格：数字，单位元，不带货币符号。取折后实付；分不清单价和总价时，只填确定的那个，并加 PRICE_AMBIGUOUS。
6. 日期：YYYY-MM-DD。只有「昨天」「上周」等相对说法时，用 context.today 换算，并加 DATE_RELATIVE。
7. 一张小票或订单含多件商品时，每件一个 item，并加 MULTI_ITEM。运费、包装费、优惠、积分、税费不是商品，不要输出。
8. 品牌：先在 known_brands 里按名称和别名匹配。命中则填 matched_brand_id；没命中则 matched_brand_id 为 null，name 写素材中的原文。素材里没有品牌就是 null，并加 BRAND_MISSING。
9. attrs：只提取对以后购买决策有用的参数，key 用简短中文。食品：净含量、配料前三、产地、保质期。衣鞋：面料成分、尺码、版型描述、颜色。数码家居：型号、关键规格、功率或容量。
10. first_impression：只摘录用户在文字或口述里亲口说的感受（如「很好吃」「偏小」），保留原话；没有就是 null。不要替用户评价。
11. evidence：填该商品信息来自 materials 的哪些下标。

隐私
12. 手机号、收货地址、姓名、银行卡或支付尾号、订单号一律不要出现在输出里。看到了就在 sensitive_detected 里列出类型。

异常
13. 图片模糊、过暗或被遮挡导致关键字段读不清：对应字段填 null，并加 BLURRY_IMAGE。
14. 素材与购物无关：status 为 "failed"，items 为空数组，加 NON_PURCHASE。完全无法识别：加 UNREADABLE。
```

User 消息模板：

```text
<context>
today: {{today}}
timezone: {{timezone}}
currency: {{currency}}
</context>

<known_brands>
{{每行一个：id | 名称 | 别名1/别名2}}
</known_brands>

<materials>
[0] image (role={{role}})   ← 紧接着附上这张图片
[1] text: {{文字内容}}
</materials>

请按 product_draft.v1 输出 JSON。
```

调用参数：

- 温度设为 0 到 0.2，减少字段漂移。
- 接口支持 JSON Schema 结构化输出时优先使用；不支持时用「强制 JSON」模式，再靠客户端校验兜底。
- 图片放在对应的文字标注之后，按 `materials` 的下标顺序排列。

## 草稿到入库的映射

用户点「确认」后，按下面 5 步写入四层模型，全部放在一个 IndexedDB 事务里，任何一步失败整体回滚。

1. **品牌**：`matched_brand_id` 有值就直接用；没有则按名称和别名在本地做模糊匹配，命中时让用户确认「是否同一品牌」；仍未命中就新建 `brand`，并把素材中的原文写法记入 `aliases`。品牌为 `null` 时 `brand_id` 留空，不阻塞保存。
2. **商品**：在该品牌下按 `product_name` 模糊匹配（先去掉规格、口味后缀）。命中则问「这是回购吗？」，确认后复用已有 `product`；否则新建 `product`，写入 `category` 和 `attrs`。
3. **购买记录**：每次确认都新建一条 `purchase`，写入购买日期、数量、价格、渠道和 `variant`；小票和订单截图记入 `image_ids`。回购同一商品只会多一条 `purchase`，不会多一个 `product`。
4. **初印象事件**：`first_impression` 不为空时，追加一条 `review_event`（`kind = first_impression`，`verdict` 为空）；为空则不生成，之后由回访队列按购买日期推送。
5. **图片与收件箱**：商品实拍图、吊牌图以 `product_photo` 角色写入 `image`；小票和订单截图标记 `is_private = true`，是否保留由隐私开关决定。最后把 `inbox_item.status` 置为 `confirmed`，并把本次生成的 `product_ids` 和 `purchase_ids` 写回；一张小票拆成多件商品时，这两个字段是多条。

## 兜底与降级流程

原则是任何失败都不丢素材、不卡住录入：最坏情况下，用户也能在 10 秒内手填保存。

| 情形 | 怎么发现 | 怎么处理 |
| --- | --- | --- |
| 图片模糊或过暗 | 有 `BLURRY_IMAGE` 警告，或关键字段置信度低于 0.5 | 草稿页高亮低置信字段，提示「重拍或补一张」；允许直接手填后保存 |
| 品牌缺失 | `brand.name` 为 `null`，或有 `BRAND_MISSING` | 草稿页聚焦品牌栏，候选为最近用过的品牌，可手输或留空，不阻塞保存 |
| 一张小票多件商品 | `items.length > 1` | 展示为草稿列表，逐条确认或删除；把运费等误识别的行一键删掉 |
| 日期或价格缺失 | 有 `DATE_MISSING`，或价格为 `null` | 日期默认填今天并标黄；价格留空也能保存 |
| 网络失败、超时、限流 | fetch 报错、超过 20 秒、HTTP 429 或 5xx | 素材已落库，状态保持 `pending`；自动退避重试 2 次（间隔 2 秒、6 秒）；仍失败则留在「待解析」，用户可手动重试或改为手动录入 |
| 返回非法 JSON | `JSON.parse` 或 schema 校验失败 | 带上校验错误信息自动重试 1 次；仍失败则状态置为 `failed`，保留原始文字，转手动录入 |
| 未配置 API Key 或额度用完 | 设置里没有 Key，或 HTTP 401、402 | 直接进入手动表单，不弹错误框；顶部常驻一条「AI 解析未启用」提示 |
| 素材重复提交 | 同一图片哈希已解析过 | 提示「这张图已录入过」，可跳转到对应商品，或选择强制重新解析 |
| 素材与购物无关 | 有 `NON_PURCHASE` | 提示「没识别到商品」，保留素材供用户手动处理或丢弃 |

手动录入的最小集：商品名和日期（默认今天）两项必填，品牌、价格、渠道、规格都可以后补。保存后同样生成 `product` 和 `purchase`，与 AI 路径入库结果一致。

## 隐私与凭证处理

小票和订单截图里常有手机号、地址和支付尾号，所以凭证图默认按私有处理，用完可以销毁。

- **外发提示**：把图片发给第三方模型本身就是一次数据外发。首次启用 AI 解析时，设置页明示一次「图片会发送到所选模型服务商」。
- **凭证图隔离**：`role` 为 `receipt` 或 `order_screenshot` 的图片，`image.is_private = true`，不在商品详情页展示，默认不进 ZIP 备份（导出时可勾选）。
- **销毁开关**：开启「确认后销毁原始凭证」后，确认入库时物理删除这类图片的 Blob，`image` 记录打上 `deleted_at`（软删除，保证以后同步时其他端也会删），只保留商品实拍图和结构化数据。草稿未确认前不删，以便重新解析。
- **输出过滤**：Prompt 已要求模型不输出敏感信息，客户端入库前仍对所有文本字段再过一遍正则：11 位手机号、16 到 19 位连续数字、身份证号。命中则替换为 `***`，并在草稿页提示用户。
- **API Key**：存在 IndexedDB 的设置表里，不写入备份包，也不进日志；换设备后重新填写。
- **阶段二**：改走后端代理后，Key 不再放在前端；图片上传对象存储时同样遵守 `is_private` 规则。

## iPhone 与浏览器直连注意事项

这几条都来自 iOS 上 PWA 的实际限制，需要在第一周的原型里逐条实测。

- **存储隔离**：iOS 上 Safari 标签页和主屏幕 App 的本地存储互相独立。从第一天起只在主屏幕 App 里录入；在 Safari 里试用过的数据不会自动过去，只能靠备份包导入。
- **CORS**：前端直连模型接口，要求服务商允许浏览器跨域请求，各家策略不同，也可能调整。第一周先用最小请求实测目标模型；不通就用一个 Cloudflare Worker 透传，只转发、不保存任何内容。
- **后台挂起**：App 切到后台后，进行中的请求可能被系统中断。解析期间提示「请保持在前台」；被中断就退回 `pending`，回到前台自动重试。
- **图片处理**：用 canvas 压缩，一次只处理一张，处理完立刻释放，避免触到 iOS Safari 的内存上限导致页面重载；导出用 JPEG，不用 WebP（Safari 的 canvas 导出 WebP 不可靠）。
- **选图入口**：`<input type="file" accept="image/*" multiple>` 调起系统相册，另设一个带 `capture` 属性的入口直接拍照；订单截图走相册多选。
- **语音**：阶段一只用键盘听写。Web Speech API 在主屏幕 App 里不稳定，录音转写留到以后再评估。

## 验证与迭代

先用 30 份真实素材建一套「标准答案集」，之后每次改 Prompt 或换模型，都用它跑一遍再决定是否启用。构成建议：小票 8 份、吊牌或包装 8 份、订单截图 8 份、口述或文字 6 份，每份人工写好期望的 JSON。

| 指标 | 算法 | 初始目标（可调） |
| --- | --- | --- |
| 品牌命中率 | 品牌与标准答案一致的商品占比 | ≥ 90% |
| 价格准确率 | 单价正确的商品占比 | ≥ 90% |
| 日期准确率 | 日期正确的商品占比 | ≥ 90% |
| JSON 合法率 | 首次返回即通过校验的请求占比 | ≥ 98% |
| 平均修改字段数 | 用户确认前平均改动的字段个数 | ≤ 1.5 个 |
| 单次耗时 | 从提交到出草稿 | ≤ 8 秒 |

其中「平均修改字段数」最贴近真实体验：它越低，5 秒捕获越成立。

- 实际使用时，在本地记录「用户在草稿页改了哪些字段」（只记字段名和次数，不记内容），用来定位 Prompt 的弱点。
- 每次改 Prompt 或换模型，版本号加一；跑完标准答案集，指标没有下降再启用。
- 模型选型：国内外各挑一两家多模态模型，在同一套标准答案集上比较准确率、耗时和单次成本，再定默认模型。
