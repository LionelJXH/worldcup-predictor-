# 比赛详情弹窗 — 新闻动态功能 Prompt

## 功能概述

在比赛详情弹窗中新增"新闻动态"版块，自动抓取当天有比赛的球队相关新闻（伤病、阵容变动、主帅发言等），纯前端展示，累计去重保留。

---

## 后端（`publish` 阶段新增新闻抓取）

**文件：** `skill/helpers/data_loader.py` & `cli.py`

### 1. 新增函数

```python
def fetch_team_news(team_name: str, max_items: int = 10) -> list[dict]:
    """
    用 Google News RSS 搜索一支球队的最新新闻。
    
    搜索词：
      - 英文："{team_name} World Cup 2026"
      - 英文："{team_name} World Cup 2026 injury/squad/lineup"
      - 中文："{球队名} 世界杯 2026"
    
    返回每条新闻：
      - title: str          ← 新闻标题
      - snippet: str        ← 新闻摘要（直接可点击的链接目标）
      - source: str         ← 来源媒体名（如 Kicker, ESPN, 虎扑）
      - url: str            ← 新闻原文链接
      - published: str      ← 发布时间（ISO 格式）
    """
```

**数据源：** Google News RSS（无需 API Key）

```
https://news.google.com/rss/search?q={urlencoded_query}&hl={lang}&gl={country}
```

- 英文搜索：`hl=en&gl=US`
- 中文搜索：`hl=zh-CN&gl=CN`

**RSS 解析：** 使用 `feedparser`（通过 `pip install feedparser` 安装）。标准 RSS 结构：

```python
import feedparser
feed = feedparser.parse(url)
for entry in feed.entries:
    # entry.title, entry.summary, entry.link, entry.source.title, entry.published
```

**注意：** Google News RSS 返回的摘要可能包含 HTML，需用 `BeautifulSoup` 或者简单正则 `<[^>]+>` 去除标签。

### 2. 爬取范围

- 取 `predictions.json` 中所有 **当天有比赛** 的球队（`date` 字段为当天日期）
- 每支球队搜索 **英文 × 2 条 + 中文 × 1 条** 查询
- 每条查询取前 10 条结果
- 合并去重（按 `url` 去重），按 `published` 倒序

### 3. 累积去重逻辑

在 `cli.py` 的 `_cmd_publish()` 中：

```python
# 加载历史新闻文件
news_file = paths.REPORTS / date_str / "team_news.json"
old_news = {}
if news_file.exists():
    old_news = json.loads(news_file.read_text())

# 抓取今天有比赛球队的新新闻
today_teams = set(...)
new_news = {}
for team in today_teams:
    items = fetch_team_news(team)
    # 与旧数据合并去重（按 url）
    existing_urls = {item["url"] for item in old_news.get(team, [])}
    deduped = old_news.get(team, []) + [item for item in items if item["url"] not in existing_urls]
    # 排序：按 published 倒序（最新的在前）
    deduped.sort(key=lambda x: x.get("published", ""), reverse=True)
    # 每个球队最多保留 20 条
    new_news[team] = deduped[:20]
```

**注意：**
- 第一次运行时，所有有比赛的球队都会抓取
- 后续每天只抓取当天有比赛的球队，不会对无比赛的队重复请求
- 新旧合并按 url 去重，不会丢失历史新闻

### 4. 写入 data.json

在 `publish` 的 data.json 生成中加入：

```json
{
  "team_news": {
    "Germany": [
      {
        "title": "卡尔因伤退出世界杯，韦德拉奥果替补入选",
        "snippet": "德国足协官方宣布，中卫卡尔因大腿肌肉撕裂确定无缘本届世界杯...",
        "source": "虎扑",
        "url": "https://...",
        "published": "2026-06-06T10:30:00"
      },
      ...
    ]
  }
}
```

---

## 前端（比赛详情弹窗 + 搜索弹窗）

**文件：** `site/index.html`

### 1. 获取比赛新闻

在弹窗中找到对应球队的新闻：

```javascript
function getMatchNews(home_team, away_team) {
  const all_news = DATA.team_news || {};
  const home_news = (all_news[home_team] || []).slice(0, 5);
  const away_news = (all_news[away_team] || []).slice(0, 5);
  // 合并两队新闻，按发布时间排序
  const merged = [...home_news, ...away_news]
    .sort((a,b) => (b.published||"").localeCompare(a.published||""))
    .slice(0, 20);
  return merged;
}
```

### 2. 展示逻辑

**布局（在弹窗的"新闻动态"版块中）：**

```
📰 新闻动态（共 8 条 · 展开全部 →）

🔥 [标题]
   摘要文字就是超链接 ...
   来源: ESPN · 3 小时前

🔥 [标题]
   摘要文字就是超链接 ...
   来源: 虎扑 · 5 小时前

...

+ 展开其他 3 条新闻 →
```

**具体实现：**

1. **新闻排序**：按 Google News RSS 返回的自然热度排序
2. **默认显示前 5 条**：每条包含：
   - 标题
   - 摘要（纯文本，整个摘要块作为超链接）
   - 来源 · 相对时间
3. **摘要可点击**：

   ```html
   <a href="{url}" target="_blank" rel="noopener" class="news-link">
     {snippet_text}
   </a>
   ```

   整个摘要用 `<a>` 包裹，点击直接跳到新闻原文页面（新标签页打开）

4. **"展开全部"按钮**：点击后展开到最多 20 条
5. **CSS 样式**：
   - 标题：13px，`font-weight: 500`，颜色用主题色
   - 摘要：13px，灰色，链接样式（下划线、hover 变色）
   - 来源+时间：12px，浅灰色
   - 条目之间 12px 间距
   - "展开"按钮：12px，灰色，hover 变色

### 3. 交互逻辑

```
[默认状态]
  📰 新闻动态
  1. 标题1   ← 5 条可见
     摘要 (可点击链接)
     来源 · 时间
  2. 标题2
     ...
  ...
  + 展开其他 3 条新闻 →

[点击"展开"后]
  📰 新闻动态  ▼ 收起
  1. 标题1   ← 全部可见
     ...
  2. 标题2
     ...
  ...
  8. 标题8

  ▲ 收起
```

用 `classList.toggle()` 控制显隐即可

### 4. Fallback（无新闻时）

如果没有新闻数据或该队没有新闻：

```
📰 新闻动态
暂无可用的队内新闻。
```

---

## 文件变更清单

| 文件 | 改动 |
|------|------|
| `skill/helpers/data_loader.py` | 新增 `fetch_team_news()` 函数 |
| `skill/helpers/cli.py` | `_cmd_publish()` 中新增新闻抓取 + 累积去重 + 写入 `team_news` |
| `site/index.html` | 弹窗新增"新闻动态"版块，含 5 条可见+展开逻辑 |
| `requirements.txt` | 新增 `feedparser`（如果不在列表中的话） |

---

## 注意事项

1. **pip 安装：** `feedparser` 可能未安装，需 `pip install feedparser`
2. **Google News RSS 可能返回空结果**——必须处理空列表情况，fallback 显示"暂无可用的队内新闻"
3. **爬虫频率**：每天 fetch 阶段只爬一次，不会高频请求，不需要担心被封
4. **比赛详情弹窗入口需要确认**：
   - 是在主页面"逐场预测"的比赛卡片上点击？
   - 还是在搜索弹窗每场比赛旁加一个"详情"按钮？
   - 或者其他入口？
