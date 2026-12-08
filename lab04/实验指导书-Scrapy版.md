# 实验四：古诗词采集（Scrapy版）

使用 Scrapy 采集教材练习网站中的前10首唐诗，完成“列表页 → 详情页 → 文件保存 → MySQL入库”的全过程。沿用教材的项目名 `shici`、爬虫名 `tangshi` 和三个业务字段，不增加分页、浏览器自动化或其他采集任务。

**实验总学时：4课时。** 分为四个连续阶段，每阶段安排1课时，使用同一个工程逐步完成。

| 阶段 | 课时 | 完成效果 |
|---|---|---|
| 1. 建立工程、分析列表 | 第1课时 | 自己建立Scrapy工程，找到10个诗词节点，打印名称和作者 |
| 2. 列表数据与CSV | 第2课时 | 使用Item输出10条列表数据，保存并回读CSV |
| 3. 详情请求与正文 | 第3课时 | 请求10个详情页，合并名称、作者、正文，保存并核对JSON |
| 4. MySQL入库与验证 | 第4课时 | 启用Pipeline，将完整诗词写入数据库，与JSON逐字段核对 |

课前确认课程Docker和MySQL能够正常启动，并通读手册。课堂按四阶段依次完成代码补全、运行和结果核对；每阶段及时保存关键截图，课后整理报告并统一提交。

## 使用方法

1. 自己新建工程和文件，不领取完整采集程序。**补全当前步骤的所有 `____` 后再运行。** 既有课程环境已经提供依赖，不在Windows本机安装另一套Scrapy。
2. 四阶段使用同一个 `shici` 工程。后文明确标注“替换整个文件”“只修改配置”或“新增单元”，不要把两个版本的 `parse()` 叠加在一起。
3. 第一、二、三阶段逐步完善同一个 `tangshi.py`；第四阶段保留第三阶段爬虫，只增加数据库配置和管道。
4. 新建一个 `实验核对.ipynb`，专门保存CSV、JSON和数据库核对代码。Scrapy爬虫始终在Terminal启动。
5. 四阶段填写同一份[实验报告](实验报告-Scrapy版.md)，最后统一提交到原GitHub作业仓库，再向学习通提交仓库链接。

### 先分清三个操作位置

| 手册标记 | 在哪里操作 | 放什么内容 |
|---|---|---|
| **Terminal** | JupyterLab → Launcher → Terminal | `cd`、`scrapy`等命令，不加 `!` |
| **编辑文件** | JupyterLab左侧文件区，双击对应 `.py` 文件 | Python类、函数和配置；保存后再运行爬虫 |
| **Notebook** | 自己新建的 `lab04/实验核对.ipynb` | pandas回读、数据库准备和结果核对代码 |

**不要把整个Spider类反复放进Notebook运行。** 本实验通过Terminal启动独立的Scrapy进程，避免Notebook中反复启动Twisted事件循环的问题。

### 最终目录

```text
workspace/
└── lab04/
    ├── 实验核对.ipynb
    ├── 实验报告-Scrapy版.md
    ├── images/
    └── shici/                    ← 运行scrapy命令的位置
        ├── scrapy.cfg
        ├── data/
        │   ├── tangshi_list.csv
        │   ├── tangshi_detail.json
        │   └── tangshi_mysql.json
        ├── logs/
        └── shici/                ← Python包，不是运行命令的位置
            ├── items.py
            ├── settings.py
            ├── pipelines.py
            └── spiders/
                └── tangshi.py
```

外层 `shici` 是工程目录，内层同名目录是Python包。`scrapy.cfg` 在外层；每次运行前先确认它存在。

## 第一阶段：建立工程、分析列表（第1课时）

### 本阶段目标

在课程Docker中建立自己的工程，解释列表页的诗名、作者和详情链接分别在哪里；运行爬虫后打印前10首诗的名称和作者。

### 单元1：启动环境，自己建立工程

**操作位置：Windows课程目录 → JupyterLab → Terminal。**

1. 打开Docker Desktop，等待引擎启动。
2. 在已经使用过的课程环境目录运行 `start-course.bat`，打开JupyterLab。本实验直接请求HTML，不需要启动visual浏览器。
3. 在JupyterLab新建Terminal，依次运行：

```bash
pwd
python --version
scrapy version
mkdir -p /home/pwuser/workspace/lab04
cd /home/pwuser/workspace/lab04
```

先执行 `ls`。如果已经有自己上次建立的 `shici`，直接进入并继续，不重复运行下一条建工程命令，也不覆盖已有文件。首次操作才执行：

```bash
scrapy startproject shici
cd shici
mkdir -p data logs
scrapy genspider tangshi www.bspider.top
ls
```

此时应能看到 `scrapy.cfg`、内层 `shici`、`data` 和 `logs`。以后新开Terminal，重新进入：

```bash
cd /home/pwuser/workspace/lab04/shici
```

在JupyterLab左侧进入 `workspace/lab04`，新建Python Notebook并重命名为 `实验核对.ipynb`；同时新建 `images` 文件夹。后续Notebook代码均放进这一份Notebook。

**检查点：** Terminal能输出Python和Scrapy版本；`ls` 能看到 `scrapy.cfg`。版本与教师演示不同，先记录实际版本，不自行升级依赖。

### 单元2：观察网页与源代码

**操作位置：Windows浏览器。**

打开教材列表页：<http://www.bspider.top/gushiwen/ts>。网站可能自动给地址补上末尾 `/`，这是正常跳转。

找到“行宫”，查看它的HTML。教师验证时的一条列表节点如下；仍须在自己的页面中核实：

```html
<span>
  <a href="/gushiwen/ts/shiwenv_45c396367f59" target="_blank">行宫</a>(元稹)
</span>
```

只给两条定位线索：列表分组容器是 `div.typecont`，一首诗占一个 `span`。在开发者工具中自己确认诗名、作者和链接，再填写报告中的页面分析表。

| 要找的内容 | 应观察什么 |
|---|---|
| 一首诗的节点 | `typecont`容器内的 `span` |
| 诗词名称 | 当前节点内哪个子标签的文字 |
| 作者 | 括号文字是否在 `a` 标签里面 |
| 详情链接 | 哪个属性保存链接；是否包含域名 |

`a` 内是诗名，作者是 `span` 的直接文本；两者位置不同。`@href` 表示读取属性，`text()` 表示读取文本。先理解这三个取值的区别，再填代码。

### 单元3：先关闭入库，只验证列表

**操作位置：编辑 `shici/settings.py`（内层包中的文件）。**

保留自动生成的 `BOT_NAME`、`SPIDER_MODULES`、`NEWSPIDER_MODULE` 等配置。找到同名配置再修改；没有的才新增。**每个配置只保留一份有效定义。**

```python
# 前三个阶段不连接MySQL，避免数据库问题影响页面分析。
ITEM_PIPELINES = {}
ROBOTSTXT_OBEY = False
LOG_LEVEL = "INFO"
FEED_EXPORT_ENCODING = "utf-8"
```

这里的 `ROBOTSTXT_OBEY=False` 沿用教材练习站配置，仅用于本次课堂指定站点，不作为其他网站采集的通用设置。第一阶段不需要配置数据库。

**操作位置：编辑 `shici/spiders/tangshi.py`。将生成的文件整体替换为下面框架，补全后保存。**

<!-- code:stage1-spider -->
```python
import scrapy


class TangshiSpider(scrapy.Spider):
    name = "tangshi"
    allowed_domains = ["www.bspider.top"]
    start_urls = ["http://www.bspider.top/gushiwen/ts"]

    def parse(self, response):
        # ① 定位列表中的诗词节点；本实验只处理前10首。
        rows = response.xpath("____")[:10]
        print("列表节点数：", len(rows))

        for row in rows:
            # ② 在当前row内部取值，不能重新从整张response中取第一条。
            name = row.xpath("____").get()
            author = row.xpath("____").get()
            if author is not None:
                author = author.replace("(", "").replace(")", "")
            print(name, author)
```

| 关键代码 | 用途 |
|---|---|
| `response.xpath(...)` | 在整张响应页面中定位 |
| `row.xpath(...)` | 在当前一首诗的节点内继续定位 |
| `.get()` | 取第一个匹配结果；没有匹配时返回 `None` |
| `[:10]` | 只保留前10个节点，控制本次采集范围 |
| `.replace("旧内容", "新内容")` | 替换字符；这里去掉作者两侧括号 |

**操作位置：Terminal。** 保存文件后运行：

```bash
scrapy list
scrapy crawl tangshi -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase1.log
```

第一条应列出 `tangshi`。第二条应打印“列表节点数：10”和10组名称、作者，例如“行宫 元稹”。本阶段只 `print()`，还没有输出Item，日志没有10条Item计数也正常。

`-s` 仅覆盖本次运行的设置；这里将Scrapy日志保存在文件，终端保留自己的打印输出。后续各阶段使用不同日志名，方便排查。

**完成证据：** 工程目录、版本、一个真实HTML节点、补全后的3个XPath，以及10组名称和作者的输出。解释为什么作者不能用 `a/text()` 提取。

## 第二阶段：列表数据与CSV（第2课时）

### 本阶段目标

把 `print()` 的列表信息改为结构化Item输出。用Scrapy导出CSV，再用pandas回读，验证10条数据和字段是否正确。

### 单元4：定义数据容器

**操作位置：编辑 `shici/items.py`。整体替换为下面框架，补全后保存。**

<!-- code:items -->
```python
import scrapy


class ShiciItem(scrapy.Item):
    # 补声明字段的类名。名称要与后面item中的键一致。
    name = scrapy.____()
    author = scrapy.____()
    content = scrapy.____()
    url = scrapy.____()
```

提示：Scrapy通过 `Field()` 声明一个字段。`content` 留给第三阶段；`url` 沿用教材的字段声明，本实验不要求填入或导出它。**声明字段不等于已经有值。**

### 单元5：生成并输出列表Item

**操作位置：编辑 `shici/spiders/tangshi.py`。整体替换第一阶段版本，复用自己已验证的XPath。**

<!-- code:stage2-spider -->
```python
import scrapy
from shici.items import ShiciItem


class TangshiSpider(scrapy.Spider):
    name = "tangshi"
    allowed_domains = ["www.bspider.top"]
    start_urls = ["http://www.bspider.top/gushiwen/ts"]

    def parse(self, response):
        rows = response.xpath("____")[:10]
        for row in rows:
            # 每首诗都要新建一个Item。
            item = ____()
            item["name"] = row.xpath("____").get()
            author = row.xpath("____").get()
            if author is not None:
                author = author.replace("(", "").replace(")", "")
            item["author"] = author

            # 补将结构化结果交给Scrapy的关键字。
            ____ item
```

`print(item)` 只是把内容显示出来；`yield item` 才会将这一条数据交给Scrapy，供导出器或管道处理。`yield` 写在循环里，每次输出一首诗，不会像 `return` 那样在第一首时结束整个函数。

### 单元6：保存CSV并回读

**操作位置：Terminal。**

```bash
scrapy crawl tangshi -O data/tangshi_list.csv -s FEED_EXPORT_FIELDS=name,author -s FEED_EXPORT_ENCODING=utf-8-sig -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase2.log
```

`-O` 指定保存路径，并覆盖同名文件。扩展名 `.csv` 决定导出格式；`FEED_EXPORT_FIELDS` 指定两列的顺序。父目录 `data` 已在单元1建立。**本阶段由Scrapy保存CSV，pandas只负责回读核对。**

`FEED_EXPORT_ENCODING=utf-8-sig` 只用于本次CSV导出，便于表格软件识别中文；settings.py仍保留 `utf-8`，供后续JSON使用。不要把全局编码改为 `utf-8-sig`，避免JSON导出中出现额外BOM而无法回读。

**操作位置：Notebook，新增“列表CSV核对”代码单元。**

<!-- code:check-csv -->
```python
from pathlib import Path
import pandas as pd

# 固定到外层工程目录，不受Notebook当前目录影响。
ROOT = Path("/home/pwuser/workspace/lab04/shici")
list_df = pd.____(ROOT / "data/tangshi_list.csv", encoding="utf-8-sig")
print(list_df)
print("记录数：", len(list_df))
print("各列缺失数：", list_df.isna().sum().to_dict())

assert len(list_df) == ____
assert list_df.columns.tolist() == ["name", "author"]
assert list_df[["name", "author"]].notna().all().all()
assert list_df["name"].nunique() == 10
```

提示：pandas读取CSV用 `read_csv()`；`nunique()` 统计不同值的数量。`assert 条件` 在条件不成立时抛出错误，提醒你停下来检查。

**验收标准：** CSV有10条数据，不含表头；两列顺序为 `name,author`；名称无重复、两列无缺失。日志 `phase2.log` 应包含 `item_scraped_count: 10`。不要只用“命令没报错”判断成功。

**完成证据：** Item定义、`yield`代码、CSV实际表头、回读统计；对照网页抽查第一条、中间一条、最后一条的名称和作者。

## 第三阶段：详情请求与正文（第3课时）

### 本阶段目标

列表页没有正文。对每首诗发起详情请求，把列表中取得的名称、作者传给详情回调；在详情页补齐正文后，再输出一条完整Item。

### 单元7：先看清请求与数据的流向

**操作位置：浏览器。** 点开“行宫”的详情页，对照列表中的 `href` 与实际地址。找到正文容器，观察 `<br>` 换行。教师验证时的片段如下：

```html
<div class="contson" id="contson45c396367f59">
寥落古行宫，宫花寂寞红。<br>白头宫女在，闲坐说玄宗。
</div>
```

本阶段代码按下面顺序连接：

```text
parse收到列表页
  → 创建当前诗词Item，填入name和author
  → 读取href，补上站点域名
  → yield Request：请求详情页，并携带当前Item
  → Scrapy收到详情响应，调用parse_detail
  → 从response.meta取回Item，补入content
  → yield item：输出完整的一首诗
```

| 关键代码 | 本实验中的作用 |
|---|---|
| `scrapy.Request(url, meta=..., callback=...)` | 生成交给Scrapy调度的详情请求 |
| `meta={"kk": item}` | 给这条请求附带当前Item，`kk`为自定义键名 |
| `response.meta["kk"]` | 在对应详情响应中取回Item；键名必须与发送时相同 |
| `callback=self.parse_detail` | 指定响应回来后调用哪个方法；这里不加括号 |
| `string(节点)` | 取得该节点及后代节点的文字，避免只读到 `<br>` 前半段 |

请求完成顺序可能与列表顺序不同，不能用一个全局变量保存“当前诗名”，再假定响应按顺序回来。应让每个请求携带它对应的Item。

### 单元8：补全详情请求与回调

**操作位置：编辑 `shici/spiders/tangshi.py`。整体替换第二阶段版本。`items.py`和 `settings.py`保持不变。**

<!-- code:stage3-spider -->
```python
import scrapy
from shici.items import ShiciItem


class TangshiSpider(scrapy.Spider):
    name = "tangshi"
    allowed_domains = ["www.bspider.top"]
    start_urls = ["http://www.bspider.top/gushiwen/ts"]

    def parse(self, response):
        rows = response.xpath("____")[:10]
        for row in rows:
            item = ____()
            item["name"] = row.xpath("____").get()
            author = row.xpath("____").get()
            if author is not None:
                author = author.replace("(", "").replace(")", "")
            item["author"] = author

            # ① 获取当前诗词的href，按教材方式补全站点域名。
            url = row.xpath("____").get()
            url = "http://www.bspider.top" + url

            # ② 这里输出Request，暂时不输出缺少正文的Item。
            yield scrapy.____(
                url,
                meta={"kk": ____},
                callback=self.____,
            )

    def parse_detail(self, response):
        # ③ 取回这条详情请求携带的Item。
        item = response.____["____"]

        # ④ 使用string(...)提取contson容器的完整正文。
        content = response.xpath("____").get()
        if content is not None:
            content = content.replace("\n", "").replace(" ", "")
            item["content"] = content

        # ⑤ 三个字段在这里合并完成，再交给Scrapy。
        ____ item
```

**特别检查：** 删除第二阶段列表回调末尾的 `yield item`，改为输出详情Request；完整Item只在 `parse_detail()` 末尾输出一次。否则会同时输出“只有名称作者”和“包含正文”的两组记录。

补全提示：`a/@href` 用于提取链接属性；正文XPath需包含 `string(...)` 和 `div[@class='contson']`。作者的括号清洗、正文的换行与空格清洗沿用教材写法；不要删去诗句标点和网站提供的异文注释。

### 单元9：导出JSON，核对完整诗词

**操作位置：Terminal。**

```bash
scrapy crawl tangshi -O data/tangshi_detail.json -s FEED_EXPORT_FIELDS=name,author,content -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase3.log
```

选择JSON便于检查每首诗的字段。没有设置“必须按原顺序完成请求”，因此输出顺序变化正常。仍需检查是否有10条完整诗词。

**操作位置：Notebook，新增“详情JSON核对”单元。重启内核后，先运行单元6中的导入和ROOT定义。**

<!-- code:check-json -->
```python
import json

with (ROOT / "data/tangshi_detail.json").open(encoding="utf-8-sig") as f:
    details = json.____(f)

detail_df = pd.DataFrame(details)
print(detail_df[["name", "author"]])
print("记录数：", len(detail_df))
print("各列缺失数：", detail_df.isna().sum().to_dict())

assert len(detail_df) == ____
assert {"name", "author", "content"}.issubset(detail_df.columns)
assert detail_df[["name", "author", "content"]].notna().all().all()
assert detail_df["content"].str.strip().ne("").all()
assert detail_df["name"].nunique() == 10
print(detail_df[["name", "content"]].to_string(index=False))
```

提示：`json.load()` 从已打开的文件读取JSON；`.str.strip()` 去掉首尾空白，`.ne("")` 检查是否不是空字符串。缺失检查与空字符串检查都要做。

**验收标准：** 10条完整数据，三个业务字段非空、10个名称无重复。抽查“行宫”等3首，确认正文包含 `<br>` 前后的诗句，不是页面标题、导航或一半正文。用名称对应页面，不按JSON行号猜测诗词身份。

**完成证据：** 详情页HTML、发出Request与接收meta的两处代码、正文XPath与清洗代码、JSON统计，以及3首诗的网页与结果对照。

## 第四阶段：MySQL入库与验证（第4课时）

### 本阶段目标

保留第三阶段已经验证的爬虫，启用教材的 `MySQLPipeline`。先建表并记录原有条数，再运行一次，最后核对新增条数及每首诗的三个字段。

### 单元10：启动MySQL，填写连接配置

**操作位置：Windows课程目录。** 运行课程已经提供的 `start-mysql.bat`。保持Jupyter环境运行。数据库未就绪时先处理环境问题，不急着运行爬虫。

**操作位置：编辑 `shici/settings.py`。新增以下连接配置；之前的 `ITEM_PIPELINES={}` 暂时保留，单元12才启用。**

<!-- code:db-settings -->
```python
# 补课程Docker网络中的数据库地址、教学账号和库名。
MYSQL_DB_HOST = "____"
MYSQL_DB_PORT = 3306
MYSQL_DB_USER = "____"
MYSQL_DB_PASSWORD = "123456"
MYSQL_DB_NAME = "____"
```

| 参数 | 本次应使用的值 | 含义 |
|---|---|---|
| host | `mysql` | 课程Docker网络中的MySQL服务名 |
| port | `3306` | 容器网络中的MySQL端口 |
| user | `student` | 已有教学账号 |
| password | `123456` | 当前课程教学账号密码 |
| database | `smartpark_lab` | 已有教学数据库 |

**Docker中 `localhost` 指当前工作区容器，MySQL在另一个容器里，所以要写 `mysql`。** 不使用Windows本机的root账号，也不要求在Windows开放3306端口。若教师给你的教学凭据不同，以教师实际分配为准；不要尝试重置数据库。

### 单元11：首次建表，并记录本轮入库前条数

**操作位置：Notebook，新增“数据库准备”单元。** 先完成并保存单元10的配置。

下面从刚保存的 `settings.py` 读取连接信息，让Notebook核对和Scrapy运行使用同一份配置。`runpy.run_path()` 每次读取文件，不依赖Python之前缓存的导入。

<!-- code:prepare-db -->
```python
import runpy
import pymysql

cfg = runpy.run_path(str(ROOT / "shici/settings.py"))
db_params = {
    "host": cfg["MYSQL_DB_HOST"],
    "port": cfg["MYSQL_DB_PORT"],
    "user": cfg["MYSQL_DB_USER"],
    "password": cfg["MYSQL_DB_PASSWORD"],
    "database": cfg["MYSQL_DB_NAME"],
    "charset": "utf8mb4",
}

conn = pymysql.____(**db_params)
try:
    with conn.cursor() as cur:
        # IF NOT EXISTS：已有表时保留它，不清空历史数据。
        cur.execute("""
            CREATE TABLE IF NOT EXISTS tangshi (
                id INT PRIMARY KEY AUTO_INCREMENT,
                name VARCHAR(100) NOT NULL,
                author VARCHAR(100) NOT NULL,
                content TEXT NOT NULL
            ) CHARACTER SET utf8mb4
        """)
        cur.execute("SELECT COUNT(*) FROM tangshi")
        before_count = cur.____()[0]
    conn.commit()
    print("本轮入库前条数：", before_count)
finally:
    conn.close()
```

提示：连接用 `pymysql.connect()`；取查询结果的一行用 `fetchone()`。`**db_params` 将字典中的连接参数传入函数。

表中的 `id` 自动递增，INSERT时不用自己填写。`name、author、content` 与Item字段相对应。**建表不会自动采集数据，也不会自动写入诗词。**

若已有同名表但结构不同，请教师检查，不删除旧表。已经有10条或更多记录也正常；本实验比较新增数量，不强求整张表总数恰好10条。

### 单元12：实现并启用入库管道

**操作位置：编辑 `shici/pipelines.py`。整体替换为下面框架，补全后保存。**

<!-- code:pipeline -->
```python
import pymysql


class MySQLPipeline:
    def open_spider(self, spider):
        # 爬虫启动时建立一次连接，不为每一首诗重新连接。
        host = spider.settings.get("MYSQL_DB_HOST")
        port = spider.settings.get("MYSQL_DB_PORT")
        dbname = spider.settings.get("MYSQL_DB_NAME")
        user = spider.settings.get("MYSQL_DB_USER")
        pwd = spider.settings.get("MYSQL_DB_PASSWORD")
        self.db_conn = pymysql.____(
            host=host, port=port, db=dbname, user=user, password=pwd
        )
        self.db_cur = self.db_conn.cursor()

    def process_item(self, item, spider):
        # 元组中的值与SQL列名、三个%s占位符一一对应。
        values = (item["____"], item["____"], item["____"])
        sql = "INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)"
        self.db_cur.____(sql, values)
        self.db_conn.____()
        # 把Item交还给Scrapy，后面的JSON导出仍可使用它。
        return ____

    def close_spider(self, spider):
        self.db_cur.close()
        self.db_conn.close()
```

| 关键代码 | 用途 |
|---|---|
| `open_spider()` | 启动时建立数据库连接和游标 |
| `process_item()` | 每收到一条完整Item，执行一次入库 |
| `execute(sql, values)` | 将字段值作为参数传给SQL，不手动拼接诗词文字 |
| `commit()` | 提交本条INSERT，保存到数据库 |
| `return item` | 将处理后的Item交回Scrapy |
| `close_spider()` | 结束时关闭游标和连接 |

这份管道沿用教材的逐条插入方式，本实验不改为批量入库。不要把SQL中的 `%s` 写成Python的字符串拼接或格式化。

**操作位置：编辑 `shici/settings.py`。把原来的 `ITEM_PIPELINES={}` 改为下面框架，不能在文件后面再保留一个覆盖它的空字典。**

<!-- code:enable-pipeline -->
```python
ITEM_PIPELINES = {
    "shici.pipelines.____": 300,
}
```

填入本单元定义的类名。`300` 是管道执行顺序，数字越小越先执行；不是采集数量。

**操作位置：Terminal。** 确认“数据库准备”单元已记录本轮 `before_count`，再运行一次：

```bash
scrapy crawl tangshi -O data/tangshi_mysql.json -s FEED_EXPORT_FIELDS=name,author,content -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase4.log
```

本次运行同时写MySQL并导出JSON。不要再加 `ITEM_PIPELINES={}`，否则会跳过入库。等待Terminal返回命令提示符，再做核对。

### 单元13：核对新增数量与三个字段

**操作位置：Notebook，新增“本轮入库核对”单元。** 使用单元11的 `db_params` 和 `before_count`。如果Notebook内核重启，不能把入库后的数量补记为入库前数量；应先重新执行单元11，再重新完成一轮入库。

<!-- code:check-db -->
```python
with (ROOT / "data/tangshi_mysql.json").open(encoding="utf-8-sig") as f:
    mysql_items = json.load(f)
assert len(mysql_items) == 10
assert all(all(row.get(k) for k in ("name", "author", "content"))
           for row in mysql_items)

conn = pymysql.connect(**db_params)
try:
    with conn.cursor() as cur:
        cur.execute("SELECT COUNT(*) FROM tangshi")
        after_count = cur.fetchone()[0]
        cur.execute("""
            SELECT name, author, content
            FROM tangshi ORDER BY id DESC LIMIT 10
        """)
        db_rows = cur.____()
finally:
    conn.close()

print("入库前：", before_count, "入库后：", after_count)
print("本轮新增：", after_count - before_count)
assert after_count - before_count == ____

# 两边都按相同字段顺序组成元组。排序后比较，避免请求完成顺序影响判断。
json_rows = [(row["name"], row["author"], row["content"])
             for row in mysql_items]
assert sorted(db_rows) == sorted(json_rows)
print("验证通过：本轮新增10条，数据库与JSON逐字段一致")
```

提示：读取查询的全部行用 `fetchall()`。本核对方法要求记录 `before_count` 后只运行一次本轮爬虫，期间没有其他程序向你本机的 `tangshi` 表写入。若误运行多次，不清表凑数量，记录真实情况，重新建立本轮前后计数。

**原代码重复运行会重复插入。** Scrapy一次运行中的请求去重，不等于MySQL跨多次运行自动去重；`-O` 只覆盖JSON，不清空数据库。请在报告中说明这个区别。

**验收标准：** 本轮新增10条；JSON有10条完整诗词；数据库最后10条的名称、作者、正文与本轮JSON完全一致；日志无入库ERROR。

Scrapy 2.19可能对管道方法的 `spider` 参数显示 `ScrapyDeprecationWarning`，当前课堂环境仍能运行。警告不等于本轮失败，也不能据此忽略真正的连接、SQL或字段错误。

**完成证据：** 数据库配置（密码打码）、建表语句、字段与SQL占位符对应关系、启用管道的配置、本轮前后计数，以及逐字段核对成功输出。

## 常见问题：先找到失败的那一层

| 现象 | 优先检查 |
|---|---|
| Terminal显示找不到 `scrapy` | 是否在课程Jupyter的Terminal中；不要改用Windows本机Python |
| `no active project` 或找不到 `tangshi` | `pwd`、`ls`，当前目录是否有 `scrapy.cfg`；类中name是否为tangshi |
| `NameError: ____`、无效XPath或未知方法 | 对照当前阶段找出没有补全的空白，保存文件后重跑 |
| 第一阶段节点数为0 | 页面状态、真实HTML是否变化、列表XPath是否命中正确容器 |
| 没有正文或正文只有一半 | 是否请求详情；正文是否取自contson；是否使用string获取完整文字 |
| 输出20条，一半没有正文 | 第三阶段是否保留了第二阶段的列表 `yield item` |
| `KeyError: kk` | Request是否携带meta，接收时键名是否相同 |
| `KeyError: content` | 正文解析是否成功；完整Item是否在详情回调输出 |
| 连接localhost失败 | settings.py是否仍写localhost；前三阶段是否误启用了管道 |
| 连接mysql失败、认证失败 | MySQL是否已启动；账号、密码、库名是否为课堂当前配置；请教师检查 |
| `Table ... tangshi doesn't exist` | 单元11是否在同一个smartpark_lab数据库执行成功 |
| JSON有10条，MySQL未增加 | 是否启用正确管道类，是否有SQL报错，是否误用关闭管道的命令行设置 |
| 只有 `db_cur` 不存在的关闭错误 | 向日志前面查找首次连接异常，先解决连接失败 |
| 文件存在但本次采集不完整 | 查看本轮日志与记录数；旧文件存在不能证明本轮成功 |

站点不可访问时，保存真实状态码或报错并请教师确认。不要把旧文件、手工输入的诗词或AI生成的文字当作本轮采集结果。

## 最后统一提交

1. `lab04/shici/`：自己补全的Scrapy工程，包括 `scrapy.cfg`、爬虫、Item、配置和Pipeline。
2. `lab04/实验核对.ipynb`：按阶段保留回读和核对单元、真实统计与输出。
3. `lab04/shici/data/`：本实验的1份列表CSV、2份完整JSON；不要用最终文件替换第一、二阶段证据。
4. `lab04/shici/logs/`：各阶段的必要运行日志；若有多次失败，保留能说明问题与修正过程的记录。
5. `lab04/实验报告-Scrapy版.md` 与 `images/`：按四阶段填写，关键代码截图带文件名或单元位置，每项用2—3句话解释。

将整理后的 `lab04` 上传到原GitHub作业仓库，学习通提交原仓库链接。提交前遮挡密码及认证信息；不上传 `.env`、课程数据库数据目录、无关项目或老师的完整答案。

可以用AI解释报错、讨论XPath或检查代码，但应说明用在何处，并展示自己的网页对照、条数核对和字段核对。不能只提交AI代码而没有真实结果。

下课前保存所有文件和Notebook。若爬虫还在运行，先在对应Terminal按 `Ctrl+C` 等待退出；再按课程已有方法停止环境。不要删除数据库卷或其他实验数据。
