```markdown
---
title: 爬虫开发学习经验
author: EricYangXD
date: "2026-11-30"
meta:
  - name: keywords
    content: 爬虫,Crawler,Scrapy,Playwright,Crawl4AI,数据采集
---

# 爬虫开发学习经验

> 本文记录网络爬虫、网页数据采集、离线解析和 AI 辅助数据提取方面的学习经验。
>
> 爬虫开发必须建立在合法授权、合理使用和尊重网站规则的基础上。不得绕过登录、权限控制、验证码、付费墙、风控或其他安全机制，不得进行高并发骚扰、拒绝服务、隐私数据窃取或未经授权的大规模采集。

---

## 一、爬虫是什么

爬虫，也叫网络爬虫、Web Crawler、Spider，是一种按照指定规则自动访问数据源、获取内容、解析数据并保存结果的程序。

一个完整的爬虫通常包含以下环节：

```text
数据源
  ↓
请求或读取
  ↓
获取原始数据
  ↓
解析
  ↓
清洗和校验
  ↓
去重
  ↓
存储
  ↓
日志、监控和失败重试
```

常见的数据来源包括：

- HTML 页面；
- JSON 或 XML 接口；
- CSV、Excel 等公开文件；
- RSS、Atom 等订阅源；
- 用户拥有或获得授权的内部系统；
- 本地网页快照；
- 数据库中的原始网页；
- 官方公开 API。

---

# 二、爬虫开发的常规步骤

## 1. 明确目标和授权范围

首先明确：

1. 需要采集什么数据；
2. 数据来源是什么；
3. 是否拥有网站或接口的授权；
4. 是否允许自动化访问；
5. 数据用途是什么；
6. 采集频率和数据量是多少；
7. 是否包含个人信息、敏感信息或受版权保护的内容；
8. 是否有官方 API 或公开下载方式。

推荐优先级：

```text
官方 API
  >
公开数据下载
  >
允许自动化访问的公开网页
  >
经过授权的内部系统
```

如果存在官方 API，通常应优先使用官方 API，而不是解析网页。

---

## 2. 拆分需要获取的资源

根据业务目标拆分数据资源，例如：

- 文字；
- 图片；
- 视频；
- 音频；
- 商品信息；
- 新闻文章；
- 公告；
- 评论；
- 附件；
- 文件；
- API 返回的结构化数据。

需要明确每类资源的：

- 来源 URL；
- 资源格式；
- 数据字段；
- 关联关系；
- 下载方式；
- 保存方式；
- 是否需要去重；
- 是否需要增量更新。

---

## 3. 分析数据来源和页面结构

需要判断：

- 页面是静态 HTML 还是动态渲染；
- 数据是否直接存在于 HTML；
- 是否存在公开 JSON 或 GraphQL 接口；
- 是否存在分页；
- 是否存在详情页；
- 是否存在嵌套资源；
- 是否需要执行 JavaScript；
- 是否需要登录或权限；
- 是否有下载链接；
- 页面是否存在多种模板。

建议按以下顺序分析：

```text
查看页面源代码
  ↓
检查 HTML 中是否已有数据
  ↓
检查页面中的 JSON-LD 或内嵌 JSON
  ↓
检查公开的 Fetch/XHR 请求
  ↓
确认分页和详情页规则
  ↓
最后再考虑浏览器自动化
```

不要因为页面使用了 JavaScript，就默认必须使用 Playwright。很多动态页面的数据实际上来自公开接口，直接请求接口通常更简单、性能更高。

---

## 4. 选择合适的技术方案

### 静态页面或公开 API

优先考虑：

- `requests`
- `httpx`
- `aiohttp`
- `BeautifulSoup`
- `lxml`
- `parsel`
- `Scrapy`
- `Scraping`

### 动态页面

在合法授权的前提下，可以考虑：

- `Playwright`
- `Selenium`
- `scrapy-playwright`
- `Crawlee`

### AI 内容提取

可以考虑：

- `Crawl4AI`
- `Firecrawl`
- `ScrapeGraphAI`
- Playwright/Scrapy + 大语言模型
- LLM Structured Output
- Pydantic 或 Zod 数据校验

### 大规模任务

可以考虑：

- Scrapy；
- Crawlee；
- Redis；
- PostgreSQL/MySQL；
- 消息队列；
- Docker；
- 定时任务；
- Prometheus、Grafana 或日志平台。

不要为了追求“高级”而引入不必要的框架和中间件。应根据数据量、访问频率、页面类型和维护成本进行选择。

---

## 5. 获取原始数据

根据数据源类型，采用不同方式：

### 直接请求 HTML

```python
import requests

response = requests.get(
    "https://example.com",
    timeout=10,
    headers={
        "User-Agent": "AuthorizedCrawler/1.0"
    }
)

response.raise_for_status()

html = response.text
```

### 请求 JSON 接口

```python
import requests

response = requests.get(
    "https://api.example.com/items",
    params={
        "page": 1,
        "page_size": 20,
    },
    timeout=10,
)

response.raise_for_status()

data = response.json()
```

### 使用 HTTPX 异步请求

```python
import asyncio

import httpx


async def fetch(url: str) -> str:
    async with httpx.AsyncClient(
        timeout=10
    ) as client:
        response = await client.get(url)
        response.raise_for_status()
        return response.text


async def main():
    html = await fetch("https://example.com")
    print(len(html))


asyncio.run(main())
```

### 使用 Playwright 获取动态页面

```python
import asyncio

from playwright.async_api import async_playwright


async def main():
    async with async_playwright() as p:
        browser = await p.chromium.launch(
            headless=True
        )

        page = await browser.new_page()

        await page.goto(
            "https://example.com",
            wait_until="domcontentloaded",
        )

        title = await page.locator("h1").inner_text()
        print(title)

        await browser.close()


asyncio.run(main())
```

使用浏览器自动化时应注意：

- 控制并发数量；
- 设置超时时间；
- 合理等待页面加载；
- 不进行无限重试；
- 不绕过验证码、登录和权限控制；
- 不通过修改指纹、规避封禁等方式突破网站限制；
- 优先使用合法公开接口。

---

## 6. 解析数据

常见的解析方式包括：

- CSS Selector；
- XPath；
- JSON 路径；
- 正则表达式；
- JSON-LD；
- AI 结构化抽取。

### 使用 BeautifulSoup

```python
from bs4 import BeautifulSoup

html = """
<div class="article">
    <h1>文章标题</h1>
    <p class="author">作者名称</p>
</div>
"""

soup = BeautifulSoup(html, "html.parser")

title = soup.select_one("h1")
author = soup.select_one(".author")

result = {
    "title": title.get_text(strip=True) if title else None,
    "author": author.get_text(strip=True) if author else None,
}

print(result)
```

### 使用 XPath

XPath 适合结构较明确、层级关系较复杂的 HTML。

```python
from lxml import html

document = html.fromstring("""
<div class="article">
    <h1>文章标题</h1>
</div>
""")

title = document.xpath(
    "string(//div[@class='article']/h1)"
).strip()

print(title)
```

### 使用 Parsel

`parsel` 是 Scrapy 生态中常用的解析库，支持 CSS 和 XPath：

```python
from parsel import Selector

selector = Selector(text="""
<div class="article">
    <h1>文章标题</h1>
</div>
""")

title = selector.css("h1::text").get()
print(title)
```

解析时应注意：

- 选择器可能匹配不到元素；
- 字段可能为空；
- 页面结构可能变化；
- 同一字段可能存在多个位置；
- 内容可能包含 HTML 标签；
- 字符编码可能不一致；
- 不要完全依赖不稳定的 CSS 类名；
- 重要字段应进行校验。

---

## 7. 清洗和标准化

常见的数据清洗工作包括：

- 去除 HTML 标签；
- 去除多余空格和换行；
- 统一日期格式；
- 统一金额和数字格式；
- 标准化 URL；
- 处理相对路径；
- 清除无意义字符；
- 统一编码；
- 去除重复内容；
- 处理空值；
- 截断超长字段；
- 校验字段类型。

示例：

```python
from urllib.parse import urljoin


def clean_text(value: str | None) -> str | None:
    if value is None:
        return None

    value = " ".join(value.split())
    return value or None


def normalize_url(base_url: str, value: str | None) -> str | None:
    if not value:
        return None

    return urljoin(base_url, value)
```

建议保留以下通用字段：

```text
source_url
source_site
crawled_at
updated_at
content_hash
```

---

## 8. 数据校验

不要将解析结果未经校验直接写入生产数据库。

可以使用 Pydantic 校验结构化数据：

```python
from pydantic import BaseModel


class Article(BaseModel):
    title: str
    url: str
    author: str | None = None
    publish_time: str | None = None
    summary: str | None = None
```

校验内容包括：

- 必填字段；
- 字段类型；
- 字段长度；
- URL 格式；
- 日期格式；
- 数字范围；
- 唯一性；
- 数据关联关系。

---

## 9. 去重和增量采集

常见去重方式：

- URL 去重；
- 数据库唯一键；
- 内容哈希；
- 外部业务 ID；
- 时间戳；
- 版本号。

示例：

```python
import hashlib


def content_hash(text: str) -> str:
    return hashlib.sha256(
        text.encode("utf-8")
    ).hexdigest()
```

增量采集可以根据以下条件判断：

- 上次采集时间；
- 页面更新时间；
- 内容哈希；
- 数据版本；
- 最大 ID；
- `ETag`；
- `Last-Modified`；
- 数据库中的已有记录。

---

## 10. 保存数据

常见存储方式：

| 存储方式 | 适合场景 |
|---|---|
| JSON | 小规模、结构灵活、调试 |
| CSV | 表格数据、数据交换 |
| Excel | 人工查看和简单分析 |
| SQLite | 本地项目和小型任务 |
| MySQL | 业务系统和结构化数据 |
| PostgreSQL | 复杂查询、可靠性和扩展 |
| MongoDB | 半结构化数据 |
| Elasticsearch | 全文检索 |
| 对象存储 | 图片、音频、视频和原始文件 |
| 向量数据库 | AI 知识库和语义检索 |

建议将原始数据和结构化数据分开保存：

```text
raw/
├── 2026-01-01/
│   ├── page_001.html
│   └── page_002.json

processed/
├── articles.jsonl
└── articles.csv

database/
└── crawler.db
```

---

# 三、在线爬虫和离线爬虫

## 1. 在线爬虫

在线爬虫直接访问网站或在线 API，实时或定期获取数据。

```text
网站/API → 爬虫 → 数据
```

适合：

- 获取最新内容；
- 定时同步；
- 监控公开公告；
- 调用官方 API；
- 实时或准实时数据处理。

在线爬虫不一定需要 Playwright。可以根据页面类型选择：

```text
静态 HTML/API → requests/httpx/Scrapy
动态页面 → Playwright/Selenium
```

网站使用 JavaScript 也不代表必须使用浏览器。应先确认是否存在合法、公开、稳定的数据接口。

---

## 2. 离线爬虫

离线爬虫不直接访问目标网站，而是处理已经下载到本地的网页、JSON、文件或数据快照。

```text
本地网页/数据 → 解析程序 → 数据
```

适合：

- 处理历史网页；
- 批量清洗本地数据；
- 反复调试解析规则；
- 构建解析测试；
- 进行离线数据分析；
- 网络不可用时处理数据；
- 对网页存档进行结构化提取。

示例：

```python
from pathlib import Path
from bs4 import BeautifulSoup

for path in Path("html_data").glob("*.html"):
    html = path.read_text(encoding="utf-8")
    soup = BeautifulSoup(html, "html.parser")

    title_node = soup.select_one("h1")
    title = (
        title_node.get_text(strip=True)
        if title_node
        else None
    )

    print({
        "file": path.name,
        "title": title,
    })
```

---

## 3. 在线爬虫和离线爬虫的区别

| 对比项 | 在线爬虫 | 离线爬虫 |
|---|---|---|
| 数据来源 | 网站、在线 API | 本地文件、数据库、数据快照 |
| 是否依赖网络 | 是 | 通常不依赖 |
| 数据时效性 | 较高 | 取决于本地数据时间 |
| 是否受网站实时限制 | 会受到 | 通常不会 |
| 结果可重复性 | 受页面变化影响 | 较好 |
| 处理速度 | 受网络影响 | 通常较快 |
| 调试难度 | 较高 | 较低 |
| 适合场景 | 实时采集、定时同步 | 历史处理、规则调试、批量解析 |

---

## 4. 推荐的在线和离线组合模式

实际生产项目中，推荐采用“两阶段”架构：

```text
第一阶段：在线采集原始数据
网站/API → 下载 HTML/JSON → 保存本地或对象存储

第二阶段：离线解析和清洗
HTML/JSON → 解析 → 校验 → 去重 → 数据库
```

优点：

- 网络采集和数据解析解耦；
- 方便失败重跑；
- 便于调试；
- 降低对目标网站的重复访问；
- 可以保存原始数据；
- 便于审计和问题追踪。

---

# 四、常用框架和库

## 1. Requests

适合：

- 简单网页；
- 简单 API；
- 小规模任务；
- 同步程序。

优点：

- 简单易学；
- 资料丰富；
- 生态成熟。

不足：

- 本身不负责调度、去重和数据管道；
- 同步请求性能有限；
- 不执行 JavaScript。

---

## 2. HTTPX

适合：

- 同步或异步 HTTP 请求；
- API 采集；
- 高并发请求；
- 与 asyncio 配合。

特点：

- 支持同步和异步；
- 支持连接池；
- 支持 HTTP/2；
- 适合构建自定义采集程序。

---

## 3. aiohttp

适合：

- 异步 HTTP 请求；
- 高并发 API 调用；
- 长连接和自定义网络控制。

使用异步请求时，应合理设置：

- 并发上限；
- 每域名并发；
- 超时；
- 重试次数；
- 请求间隔；
- 失败记录。

---

## 4. BeautifulSoup

BeautifulSoup 是一个 HTML/XML 解析库，不是完整的爬虫框架。

适合：

- HTML 结构简单；
- 小规模项目；
- 快速验证选择器；
- 离线 HTML 解析。

优点：

- 语法简单；
- 学习成本低；
- 适合快速开发。

不足：

- 不负责请求、调度、重试和存储；
- 大规模任务需要配合其他工具。

---

## 5. lxml

`lxml` 速度较快，支持 XPath，适合：

- 大量 HTML/XML 解析；
- 复杂 XPath；
- 对解析性能要求较高的任务；
- 离线批量处理。

---

## 6. Parsel

`parsel` 是 Scrapy 生态常用的解析库，支持：

- CSS Selector；
- XPath；
- HTML；
- XML；
- 文本提取。

适合希望使用 Scrapy 风格选择器，但不需要完整 Scrapy 框架的场景。

---

## 7. Scrapy

Scrapy 是 Python 生态中成熟的生产级爬虫框架。

适合：

- 多页面；
- 分页；
- 列表页和详情页；
- URL 去重；
- 请求调度；
- 并发控制；
- 失败重试；
- 数据管道；
- 大规模任务；
- 长期运行的采集系统。

典型结构：

```text
Scrapy Spider
  ↓
Request Scheduler
  ↓
Downloader
  ↓
Response Parser
  ↓
Item Pipeline
  ↓
Database/File
```

示例：

```python
import scrapy


class ArticleSpider(scrapy.Spider):
    name = "articles"
    allowed_domains = ["example.com"]
    start_urls = [
        "https://example.com/articles"
    ]

    def parse(self, response):
        for article in response.css(".article"):
            yield {
                "title": article.css(
                    ".title::text"
                ).get(),
                "url": response.url,
            }

        next_url = response.css(
            "a.next::attr(href)"
        ).get()

        if next_url:
            yield response.follow(
                next_url,
                callback=self.parse,
            )
```

运行：

```bash
scrapy crawl articles -O articles.json
```

---

## 8. Playwright

Playwright 是现代浏览器自动化工具，支持：

- Chromium；
- Firefox；
- WebKit；
- 页面点击；
- 表单输入；
- 滚动；
- 截图；
- 文件下载；
- 网络监听；
- 多浏览器上下文。

适合：

- JavaScript 动态页面；
- 复杂交互；
- 需要执行浏览器脚本；
- 需要进行页面级测试；
- 需要与 AI Agent 结合。

注意：

- 浏览器资源消耗高于 HTTP 请求；
- 不适合无上限地启动浏览器；
- 应合理控制并发和上下文数量；
- 不应将其用于绕过安全控制。

---

## 9. Selenium

Selenium 是经典浏览器自动化工具，适合：

- 已有 Selenium 项目；
- 企业传统自动化体系；
- Java 等语言生态；
- 浏览器测试和自动化。

优点：

- 历史悠久；
- 文档和资料丰富；
- 支持多种编程语言；
- 企业存量项目较多。

如果是新建动态网页采集项目，通常可以优先评估 Playwright；如果已有 Selenium 体系，则没有必要为了替换而替换。

---

## 10. scrapy-playwright

`scrapy-playwright` 用于将 Scrapy 的调度能力和 Playwright 的浏览器能力结合起来。

适合：

```text
Scrapy：调度、去重、重试、Pipeline
Playwright：动态渲染和浏览器交互
```

适用于既需要大规模任务管理，又需要处理部分动态页面的项目。

---

## 11. Crawlee

Crawlee 是现代化的 Web 爬取框架，Node.js/TypeScript 生态更常见，也支持 HTTP 请求和浏览器爬取。

适合：

- Node.js/TypeScript 项目；
- Playwright 或 Puppeteer；
- URL 队列；
- 请求重试；
- 代理和会话管理；
- 云端任务；
- 动态网页。

常见组合：

```text
Crawlee + Playwright + TypeScript
```

---

## 12. Crawl4AI

Crawl4AI 更偏向 AI 友好的网页抓取，常用于：

- 网页转 Markdown；
- 正文提取；
- RAG 知识库；
- 结构化数据提取；
- 给大语言模型准备上下文。

典型流程：

```text
网页
  ↓
浏览器抓取
  ↓
正文清洗
  ↓
Markdown
  ↓
LLM
  ↓
结构化数据
```

它适合 AI 数据处理，但不一定能完全替代 Scrapy 的大规模任务调度、重试和数据管道能力。

---

## 13. Firecrawl

Firecrawl 主要用于：

- 网页转 Markdown；
- 网站内容抓取；
- AI 知识库；
- RAG；
- 结构化信息抽取。

使用第三方服务时，需要考虑：

- 数据是否发送给第三方；
- 是否包含敏感信息；
- 数据保存位置；
- 服务费用和额度；
- 服务可用性；
- 是否支持私有化部署；
- 是否满足企业合规要求。

---

## 14. ScrapeGraphAI

ScrapeGraphAI 通过自然语言描述目标字段，让 AI 协助从网页中提取结构化数据。

适合：

- 页面模板不统一；
- 快速验证抽取方案；
- 复杂语义字段；
- 原型开发。

不足：

- 调用模型有成本和延迟；
- 输出存在不确定性；
- 需要使用 JSON Schema、Pydantic 等进行校验；
- 不适合把所有基础采集逻辑都交给 AI。

---

# 五、AI 与爬虫结合

## 1. AI 适合做什么

AI 更适合处理语义理解和非结构化数据：

- 文章摘要；
- 文本分类；
- 实体抽取；
- 人物、地点、组织识别；
- 商品属性抽取；
- 内容标签生成；
- 多种页面模板归一化；
- 非结构化正文转结构化 JSON；
- 文本质量判断；
- 内容去重辅助。

## 2. 不建议让 AI 负责什么

以下任务应尽量使用确定性程序实现：

- URL 去重；
- 基础分页；
- HTTP 请求；
- 超时；
- 重试；
- 任务调度；
- 数据库事务；
- 主键生成；
- 权限判断；
- 基础 CSS/XPath 解析；
- 资源下载。

推荐分工：

```text
传统爬虫负责：
- 请求
- 调度
- 分页
- 去重
- 重试
- 限速
- 基础字段解析
- 数据存储

AI 负责：
- 复杂文本理解
- 语义分类
- 实体抽取
- 摘要
- 非结构化内容结构化
```

---

## 3. 推荐的 AI 爬虫架构

```text
Scrapy/Playwright/Crawlee
  ↓
获取网页或接口响应
  ↓
正文提取和基础清洗
  ↓
LLM 结构化抽取
  ↓
Pydantic/Zod 校验
  ↓
人工抽检或置信度判断
  ↓
数据库/知识库
```

## 4. AI 抽取示例

```python
from pydantic import BaseModel


class ArticleData(BaseModel):
    title: str
    author: str | None = None
    publish_time: str | None = None
    category: str | None = None
    summary: str | None = None
```

模型返回数据后，需要进行：

- JSON 解析；
- Schema 校验；
- 字段类型检查；
- 必填字段检查；
- 长度限制；
- 内容安全检查；
- 失败重试；
- 原文保存；
- 必要时人工复核。

不要将模型输出未经验证地直接写入生产数据库。

---

# 六、性能优化经验

## 1. 优先使用合适的数据来源

一般性能优先级如下：

```text
公开 API
  >
直接 HTTP 请求
  >
浏览器自动化
  >
AI 驱动的浏览器操作
```

浏览器和 AI 都会增加资源消耗、延迟和不确定性。

---

## 2. 合理控制并发

不要一味追求高并发。应结合：

- 网站规则；
- 授权范围；
- 服务器承受能力；
- 网络带宽；
- 本地 CPU 和内存；
- 数据库写入能力。

示例保守配置：

```python
CONCURRENT_REQUESTS = 4
CONCURRENT_REQUESTS_PER_DOMAIN = 2
DOWNLOAD_DELAY = 1
DOWNLOAD_TIMEOUT = 30
RETRY_TIMES = 2
```

实际配置应通过测试和监控逐步调整。

---

## 3. 设置超时和有限重试

应区分：

- 网络连接失败；
- 连接超时；
- 读取超时；
- 服务器临时错误；
- 客户端参数错误；
- 权限错误；
- 页面解析错误。

可重试错误不应无限重试。推荐使用有限次数的指数退避。

---

## 4. 使用缓存和增量采集

可以通过以下方式减少重复请求：

- URL 去重；
- 本地缓存；
- Redis；
- HTTP 缓存头；
- 内容哈希；
- 更新时间判断；
- 数据库唯一索引；
- 断点续爬。

---

## 5. 优化数据存储

常见优化：

- 批量写入；
- 数据库连接池；
- 合理索引；
- 避免 N+1 查询；
- 大文件流式写入；
- 原始数据与结构化数据分层；
- 将图片、音频和视频保存到对象存储；
- 对数据进行分区或归档。

---

## 6. 控制浏览器资源

使用 Playwright 或 Selenium 时：

- 复用浏览器实例；
- 使用 Browser Context 隔离任务；
- 限制页面并发；
- 及时关闭页面；
- 清理监听器；
- 限制截图和日志大小；
- 不加载不必要的资源；
- 避免为每个 URL 创建新的浏览器进程。

---

# 七、测试和调试

## 1. 单元测试

适合测试：

- CSS/XPath 解析；
- 文本清洗；
- 日期和金额转换；
- URL 处理；
- 数据校验；
- 去重逻辑；
- 错误处理。

建议使用固定 HTML 文件作为测试样本：

```python
from pathlib import Path

from parsel import Selector


def test_parse_article():
    html = Path(
        "tests/fixtures/article.html"
    ).read_text(encoding="utf-8")

    selector = Selector(text=html)

    title = selector.css("h1::text").get()

    assert title is not None
```

---

## 2. 集成测试

测试：

- 请求是否正常；
- 分页是否完整；
- 详情页是否正确关联；
- 数据是否正确保存；
- 失败重试是否生效；
- 数据库事务是否正常；
- 消息队列是否正常。

---

## 3. 回归测试

网页结构变化是爬虫常见问题。可以保存固定页面快照，页面规则修改后重新执行测试。

```text
tests/
├── fixtures/
│   ├── list.html
│   ├── detail.html
│   └── api_response.json
├── test_parser.py
└── test_pipeline.py
```

不要在单元测试中高频请求真实网站。应优先使用：

- 本地 HTML；
- Mock 响应；
- 测试环境；
- 固定 JSON；
- Mock Server。

---

## 4. 调试顺序

遇到问题时，建议按以下顺序排查：

1. 检查 Python、Node.js 和依赖版本；
2. 检查请求 URL；
3. 检查响应状态码；
4. 检查最终响应 URL；
5. 检查响应编码；
6. 输出响应前一部分内容；
7. 检查是否返回了错误页；
8. 检查是否发生重定向；
9. 检查选择器；
10. 检查分页和去重逻辑；
11. 检查数据保存；
12. 检查超时、重试和并发；
13. 检查动态渲染；
14. 编写最小复现；
15. 增加回归测试。

不要只看到“没有抓到数据”就直接改选择器，可能实际拿到的是：

- 登录页；
- 权限错误页；
- 验证页；
- 服务器错误页；
- 空数据页；
- 编码异常内容。

---

# 八、推荐的项目结构

## 简单项目

```text
crawler-project/
├── crawler.py
├── parser.py
├── cleaner.py
├── storage.py
├── requirements.txt
├── data/
├── tests/
└── README.md
```

## Scrapy 项目

```text
crawler-project/
├── scrapy.cfg
├── requirements.txt
├── crawler_project/
│   ├── __init__.py
│   ├── items.py
│   ├── middlewares.py
│   ├── pipelines.py
│   ├── settings.py
│   └── spiders/
│       ├── __init__.py
│       └── article_spider.py
├── tests/
│   ├── fixtures/
│   └── test_parser.py
└── README.md
```

## 在线采集 + 离线解析项目

```text
crawler-project/
├── collectors/
│   ├── http_collector.py
│   └── browser_collector.py
├── parsers/
│   ├── html_parser.py
│   └── json_parser.py
├── cleaners/
│   └── article_cleaner.py
├── validators/
│   └── schemas.py
├── storage/
│   ├── file_storage.py
│   └── database.py
├── raw/
├── processed/
├── tests/
├── .env.example
├── requirements.txt
└── README.md
```

---

# 九、环境准备

## 1. Python

建议使用虚拟环境：

```bash
python -m venv .venv
```

Linux/macOS：

```bash
source .venv/bin/activate
```

Windows：

```bash
.venv\Scripts\activate
```

安装常用依赖：

```bash
pip install requests httpx beautifulsoup4 lxml parsel
```

安装 Scrapy：

```bash
pip install scrapy
```

安装 Playwright：

```bash
pip install playwright
playwright install
```

安装数据校验工具：

```bash
pip install pydantic
```

---

## 2. Node.js

如果使用 Crawlee、Playwright 或前端相关工具，需要安装 Node.js。

常见命令：

```bash
npm install
npm run dev
npm run test
npm run build
```

安装 Crawlee 和 Playwright：

```bash
npm install crawlee playwright
```

---

## 3. 环境变量

不要将密码、Token、数据库凭据写入代码。

使用：

```text
.env.example
```

示例：

```env
API_BASE_URL=https://api.example.com
DATABASE_URL=postgresql://user:password@localhost:5432/app
LLM_API_KEY=replace-me
```

注意：

- 不要提交真实 `.env` 文件；
- 前端暴露的环境变量不是真正的秘密；
- API Key 应放在后端或安全的密钥管理系统中；
- 生产环境应使用密钥管理服务或安全配置中心。

---

# 十、常见技术选型建议

| 使用场景 | 推荐方案 |
|---|---|
| 简单静态网页 | Requests + BeautifulSoup |
| 高性能 API 采集 | HTTPX/aiohttp |
| 大规模静态网页 | Scrapy |
| 动态网页 | Playwright |
| Scrapy + 动态页面 | Scrapy + scrapy-playwright |
| Node.js/TypeScript 项目 | Crawlee + Playwright |
| 离线 HTML 批量解析 | lxml/Parsel/BeautifulSoup |
| AI 网页正文提取 | Crawl4AI/Firecrawl |
| AI 结构化字段抽取 | Scrapy/Playwright + LLM |
| RAG 知识库 | Crawl4AI/Firecrawl + Embedding + 向量数据库 |
| 已有企业自动化项目 | Selenium |
| 高度不确定的网页操作 | Playwright + 受控 AI Agent |

---

# 十一、推荐的技术组合

## Python 生产级采集

```text
Scrapy
+ Playwright
+ Pydantic
+ PostgreSQL
+ Redis
+ LLM Structured Output
```

职责分工：

```text
Scrapy：
- URL 调度
- 去重
- 重试
- 并发控制
- 数据管道

Playwright：
- 动态渲染
- 页面交互
- 浏览器环境

Pydantic：
- 数据校验

PostgreSQL：
- 结构化数据存储

Redis：
- 缓存、任务状态、去重辅助

LLM：
- 复杂语义抽取和文本处理
```

## Node.js/TypeScript 方案

```text
Crawlee
+ Playwright
+ TypeScript
+ Zod
+ PostgreSQL
+ Redis
+ LLM Structured Output
```

## AI 知识库方案

```text
Crawl4AI 或 Firecrawl
+ Markdown
+ 文本切分
+ Embedding
+ pgvector/向量数据库
+ LLM
```

---

# 十二、常见误区

## 误区一：看到 JavaScript 就必须用 Playwright

不一定。

很多动态页面的数据来自公开 API，可以直接请求 API。应先分析数据来源，再决定是否需要浏览器。

---

## 误区二：并发越高越好

不正确。

并发过高可能造成：

- 目标网站压力过大；
- 请求失败；
- 触发限制；
- 本机资源耗尽；
- 数据库连接池耗尽；
- 任务重复和数据错乱。

应基于授权范围、访问规则和实际监控数据配置并发。

---

## 误区三：AI 可以替代全部爬虫逻辑

不正确。

AI 输出具有不确定性，且有成本和延迟。基础请求、调度、分页、去重、重试和存储应尽量使用确定性代码完成。

---

## 误区四：公开可访问的数据可以随意使用

不正确。

公开访问不等于可以任意采集、存储、传播或商业使用。还需要考虑：

- 网站服务条款；
- robots.txt；
- 版权；
- 隐私；
- 数据保护；
- 个人信息；
- 商业用途限制；
- 行业监管要求。

---

## 误区五：选择器能匹配到就算成功

不一定。

还需要验证：

- 字段是否完整；
- 内容是否来自正确页面；
- 是否重复；
- 是否存在错位；
- 是否发生编码错误；
- 是否被错误页替代；
- 是否符合业务规则。

---

## 误区六：把 Token 写在代码里最方便

不安全。

应使用：

- 环境变量；
- 密钥管理系统；
- Secret Manager；
- CI/CD 安全变量；
- 安全配置中心。

---

# 十三、合规和安全清单

在上线前，应逐项确认：

- [ ] 已确认数据来源和授权范围；
- [ ] 已阅读网站服务条款；
- [ ] 已检查 robots.txt 和采集说明；
- [ ] 已确认采集频率和并发限制；
- [ ] 已优先评估官方 API；
- [ ] 未绕过登录、权限、验证码或安全机制；
- [ ] 未采集不必要的个人敏感信息；
- [ ] 已进行数据脱敏和访问控制；
- [ ] 未将密钥写入代码；
- [ ] 已设置请求超时；
- [ ] 已设置有限重试；
- [ ] 已控制并发；
- [ ] 已实现 URL 或数据去重；
- [ ] 已处理空字段和异常响应；
- [ ] 已保存必要的来源信息；
- [ ] 已编写测试；
- [ ] 已设计失败恢复方案；
- [ ] 已配置日志和监控；
- [ ] 已评估版权和数据使用风险；
- [ ] 已确认数据保存周期和删除机制。

---

# 十四、总结

爬虫项目的核心不是简单地“把网页抓下来”，而是建立一套稳定、可维护、可测试和合规的数据采集系统。

推荐的思路是：

```text
先确认授权和数据来源
  ↓
优先使用官方 API
  ↓
分析静态 HTML、公开 JSON 和页面接口
  ↓
根据需要选择 Requests、Scrapy 或 Playwright
  ↓
使用规则解析稳定字段
  ↓
使用 AI 处理复杂语义内容
  ↓
使用 Pydantic/Zod 校验结果
  ↓
进行清洗、去重、增量更新和存储
  ↓
补充测试、日志、监控和失败恢复
```

总体建议：

```text
简单任务：
Requests + BeautifulSoup

大规模任务：
Scrapy

动态页面：
Playwright

Node.js/TypeScript：
Crawlee + Playwright

AI 内容采集：
Crawl4AI/Firecrawl + LLM

生产级综合方案：
Scrapy + Playwright + Pydantic + PostgreSQL + Redis + LLM
```

最重要的原则：

> 传统爬虫负责稳定地获取和管理数据，AI 负责理解和处理复杂内容。  
> 不要让 AI 替代所有基础设施，也不要为了追求速度而忽视合规、安全和目标网站的正常运行。
```
