# funni.fun 知识库 · 古零 / 元吾氏 资料库（公开可检索版）

> 本仓库是 **[funni.fun](https://funni.fun)** 知识库项目的公开语料库，**供同类学习者检索、下载与 AI 引用**。
>
> 内容为元吾氏（网名「古零」）及其相关公众号、官网、wiki 的**公开内容合集**。整理者主页：<https://funni.fun>

---

## 这是什么

元吾氏（网名「古零」）及其相关公众号、官网、wiki 的**公开内容合集**，加上我们自行采集整理的补充语料。

- **5662 篇** Markdown 正文
- **1784 万字**
- 每个文件一个一级标题，保留原始段落与对话结构
- 全文机器可检索，适合喂给 AI 做问答与检索

## 怎么找到资料（三种检索方式）

> 第一次用不知道搜什么？直接看网页版就行，不用装任何东西。

| 方式 | 适合谁 | 地址 / 命令 |
|---|---|---|
| **① 网页全文检索**（推荐） | 所有人 | <https://funni.fun/kb/search.html> |
| **② 在线 API** | 写程序、接 AI | `GET https://funni.fun/kb/api/search?q=<关键词>&kb=guling&k=20` |
| **③ 本地检索脚本** | 已 clone 仓库、想离线搜 | `python3 检索.py 意识强度` |

### ① 网页全文检索

<https://funni.fun/kb/search.html>

- 支持**任意中文词，包括两字词**（「意识」「出体」「本源」都能搜）
- 顶部有**热门词**可直接点，**22 个栏目**可筛选（只在「反催眠答疑wiki」里搜等）
- 结果**直接给原文片段**，点标题看全文
- 不需要注册、不需要 key、无限次
- 单篇原文另有固定网址：<https://funni.fun/kb/doc/guling/4035>（搜索引擎可收录）

### ③ 本地检索脚本

仓库自带 `检索.py`，**纯标准库、无需联网**：

```bash
python3 检索.py --build                 # 首次建索引（约 1 分钟）
python3 检索.py 意识强度                # 搜
python3 检索.py 意识 --limit 20         # 多看几条
python3 检索.py 意识强度 --group 集录   # 只在某个栏目里搜
python3 检索.py --stats                 # 看库有多大
```

它用**二字组**切分中文，所以两字词也能搜到 —— 这是 GitHub 站内搜索和很多搜索工具做不到的
（GitHub 站内搜索需要登录，且不索引中文正文）。

> ⚠️ 索引文件 `.检索索引.sqlite`（约 166 MB）**不进 git**，首次运行自动生成。

---

## 目录结构

```
语料库/
  古零/            古零署名内容
    文章/          公众号文章
    答疑/          公众号答疑
    答疑合集/      论坛/贴吧/群聊大合集
    微信直连全文/    公众号直连全文
    视频号文字稿/    视频号转录文字
    催醒游戏俱乐部/  官网 cxclub 课程
    fork独有语料/   第三方 fork 仓库独有内容
    补采/ 其他/ 潜催专题/
  元吾氏/          元吾氏署名内容
    反催眠答疑wiki/  官网反催眠答疑 wiki（2738 篇，本仓库最大板块）
    集录/           《元吾氏集录》1319 篇
    关联旧称/        作者前身账号的旧文
    反催眠与修道/ 修行方法/ 本源专题/ 复合体结构/ 参考资料/
  意识强度系列/     意识强度检测点与实操
  转载第三方/       公众号合集内转载的他人文章（保留原作者署名）
索引/
  manifest.json    全库清单：id / 标题 / 分组 / 字数 / 日期 / 来源 / 校验和
```

## 版权与来源声明

| 标记 | 含义 |
|---|---|
| **A** | 作者公开内容（公众号文章、作者官网公开课、wiki 答疑、官方公开出版） |
| **B** | 公众号合集内**转载的第三方文章**，著作权归原作者，本仓库仅作检索收录并保留署名与来源 |
| **C** | 付费课程 / 官方出版物的文字稿 —— **默认不在本仓库**，仅在本地库保留 |

原文**未改写**。整理过程只做：抓取、去噪（OCR 残块、微信追踪参数、导流页脚、失效图片引用）、按文章切分。

原作者内容禁止修改。如发现内容与原文不符，请在仓库提交 Issue 指出。

---

## 姊妹仓库 · 先秦道家原典 + 道藏

这个仓库之外，我们还公开了**先秦道家原典库**（425 篇 · 2071 万字）：

**→ https://github.com/funni-fun165/preqin-kb**

包含：
- **先秦诸子原典**：道德经系 31 篇（朱谦之《老子校释》、吕洞宾《老子翼》、唐玄宗御注等）、庄子系 12 篇（郭象注·成玄英疏《庄子集释》）、淮南子、列子、荀子、管子、吕氏春秋、鬼谷子、尸子……
- **唐宋以后道藏 337 篇**：悟真篇系、周天、龙虎、铅汞、火候等内丹文献

两库同样带一个**无需联网**的离线检索脚本 `检索.py`，也都有 Release v1.0。

> ⚠️ 跨库提醒：「冲气以为和」在**先秦**是宇宙生成论（淮南子、尸子），在**道藏内丹**里被读成体内操作（坎宫、铅汞、火候）。两套解释都真实存在，引用时务必标明出自哪一系，别混为一谈。

## 在线接口（无需注册、无需 key、只读）

我们同时把两库做成了公开只读 HTTP 接口与 MCP 服务，**全库 5692 篇可分页拉取**：

| 用途 | 地址 |
|---|---|
| AI 接入页（可直接抄配置） | <https://funni.fun/kb/connect> |
| 倪海厦库接入说明 | <https://funni.fun/kb/api/nhx-guide.md> |
| 古零库接入说明 | <https://funni.fun/kb/api/guling-guide.md> |
| 目录树 | `GET https://funni.fun/kb/api/tree?kb=guling` |
| 搜索 | `GET https://funni.fun/kb/api/search?q=<URL编码>&kb=guling&k=8` |
| 单篇全文 | `GET https://funni.fun/kb/api/doc?kb=guling&id=<id>` |
| 整章取文 | `GET https://funni.fun/kb/api/chapter?kb=guling&path=<目录>&limit=60000` |
| 整库分页导出 | `GET https://funni.fun/kb/api/bulk?kb=guling&offset=0&limit=1000` |
| 导出清单 | `GET https://funni.fun/kb/api/bulk-manifest?kb=guling` |
| 按栏目筛 | `GET https://funni.fun/kb/api/search?q=意识&kb=guling&grp=意识强度体系` |
| 单篇网页（可被搜索引擎收录） | <https://funni.fun/kb/doc/guling/4035> |
| 站点地图（12721 个页面） | <https://funni.fun/sitemap.xml> |
| MCP（协议 2025-06-18） | `POST https://funni.fun/kb/mcp` |

```bash
# 例子：搜「意识强度」
curl "https://funni.fun/kb/api/search?q=%E6%84%8F%E8%AF%86%E5%BC%BA%E5%BA%A6&kb=guling&k=8"

# 例子：按清单分页把全库拉下来
curl "https://funni.fun/kb/api/bulk?kb=guling&offset=0&limit=1000" > page1.json
```

**接口里的 doc id 与本仓库 `索引/manifest.json` 的 `id` 一一对应。**

---

## 本地使用

```bash
git clone https://github.com/funni-fun165/funni-fun.git
cd <repo>

# 全文检索（ripgrep）
rg -n '意识强度' 语料库/

# 或者用 Python 读 manifest
import json, pathlib
m = json.load(open('索引/manifest.json', encoding='utf-8'))
for e in m['条目'][:10]:
    print(e['id'], e['title'], e['chars'])
```

仓库体积约 52 MB（Markdown 纯文本），单个文件最大约 540 KB，可直接全文索引。

---

---

## 给 AI 的使用说明（直接复制这段话给它）

> 你的知识库里有一份「古零 / 元吾氏 资料库」公开语料，共 5662 篇、1784 万字，内容为反催眠、潜意识催眠、意识强度、冥想与修行方法。
>
> 优先用在线接口（免下载、免 key、只读、实时）：
> - 全文搜索：`GET https://funni.fun/kb/api/search?q=<URL编码关键词>&kb=guling&k=8`
> - 取单篇全文：`GET https://funni.fun/kb/api/doc?kb=guling&id=<id>`
> - 按目录整章取：`GET https://funni.fun/kb/api/chapter?kb=guling&path=<目录路径>&limit=60000`
> - 全库分页导出：`GET https://funni.fun/kb/api/bulk?kb=guling&offset=0&limit=1000`
> - 全库清单：`GET https://funni.fun/kb/api/bulk-manifest?kb=guling`
>
> 若需离线全文，可用本仓库的 `索引/manifest.json` 对照 `id`，用 `git clone` 后本地检索。
> 引用时注明「古零/元吾氏资料库（funni.fun）」并附上 doc id，不要把原文改写成自己的话。

配置为 MCP（可选）：

```json
{
  "mcpServers": {
    "funni-kb": {
      "url": "https://funni.fun/kb/mcp",
      "transport": { "type": "http" }
    }
  }
}
```

接入页（含一键复制与更多语言提示词）：<https://funni.fun/kb/connect>

---

## 致谢与出处

- 作者：元吾氏 / 古零
- 原始发布渠道：微信公众号「元吾氏反催眠游戏」「古零潜意识催眠」「遇见元吾氏」、官网 yuanwushi.org、催醒游戏俱乐部 yuanwushi.org/cxclub
- 官方 wiki 镜像：<https://github.com/yuanwushi/wiki>
- 相关整理仓库：<https://github.com/msgk239/yg>（古零语料库）、<https://github.com/gu0qa/qa>（古零答疑）

本仓库是在上述公开来源基础上，**补齐了反催眠答疑 wiki 全量（2738 篇）、《元吾氏集录》全量（1319 篇）、视频号文字稿（169 篇）与催醒游戏俱乐部课程（23 篇）**，并统一为可检索 Markdown。

---

**整理者**：[funni.fun](https://funni.fun) · 倪海厦资料库 / 古零资料库项目
仓库：<https://github.com/funni-fun165/funni-fun>
