# 实验四报告：古诗词采集（Scrapy版）

- 班级：数据1241
- 姓名：陈俊宏
- 学号：112404260127
- 实验总学时：4课时（每阶段1课时）
- 第1课时实验日期：2026.12.8
- 第2课时实验日期：2026.12.8
- 第3课时实验日期：2026.12.8
- 第4课时实验日期：2026.12.8
- Python、Scrapy、MySQL实际版本：Python 3.12.3，Scrapy 2.19.0，MySQL 8.4.11（pandas 3.0.5，PyMySQL 2.2.8）
- GitHub原作业仓库链接：https://github.com/Crimson06-22/bigdata-collection-labs-112404260127

对应[实验指导书](实验指导书-Scrapy版.md)。四阶段填写这一份报告，最后统一提交。截图放入 `images/`，显示文件名或Notebook单元位置，框出关键代码并用2—3句话解释。只填写真实结果；未完成时填写实际报错和原因。连接密码及认证信息打码。

## 第一阶段：建立工程、分析列表（第1课时，单元1—3）

### 1. 环境与工程

- 启动方式：Windows课程目录运行 `start-course.bat` 打开JupyterLab，在JupyterLab的Terminal中操作；本实验直接请求HTML，未启动visual浏览器。
- Terminal中实际工作目录：`/home/pwuser/workspace/lab04/shici`（外层工程目录，`scrapy.cfg` 所在处）。
- `scrapy.cfg` 的位置：`/home/pwuser/workspace/lab04/shici/scrapy.cfg`。
- 工程名与爬虫名：工程 `shici`，爬虫 `tangshi`。
- `scrapy list` 的结果：`tangshi`。

**截图：** 版本、工程目录和爬虫名称。

![01-env-project](images/01-env-project.png)

### 2. 网页分析与列表解析

| 目标 | HTML位置或属性 | 实际使用的XPath | 为什么这样写 |
|---|---|---|---|
| 一首诗的节点 | `div.typecont` 容器内的 `span` | `//div[@class='typecont']/span` | 每首诗占一个 `span`，都在 `typecont` 容器内；用 `//` 从全页找该容器，再取直接子 `span`，能命中全部诗词节点 |
| 名称 | `span` 内 `a` 标签的文字 | `./a/text()` | 诗名是 `a` 的文字节点；`./` 限定在当前 `row` 内，不会取到别首诗 |
| 作者 | `span` 的直接文本（紧跟 `</a>` 的括号文字） | `./text()` | 作者不在 `a` 标签里，而是 `span` 的直接文本，如 `(元稹)`；取到后再 `.replace("(","").replace(")","")` 去括号 |
| 详情链接 | `a` 的 `href` 属性 | `./a/@href` | 链接保存在属性里，如 `/gushiwen/ts/shiwenv_45c396367f59`，是相对路径，第三阶段拼接域名 |

- 列表页实际地址、状态或跳转：`http://www.bspider.top/gushiwen/ts`，HTTP 200，自动跳转到 `http://www.bspider.top/gushiwen/ts/`（末尾补 `/`），属正常。
- 本轮找到的节点数：全页 320 个 `span`，取前 10 个；Terminal 打印"列表节点数： 10"。
- 为什么作者不能用 `a/text()` 提取：实际HTML是 `<span><a href="...">行宫</a>(元稹)</span>`，`a` 里面只有诗名"行宫"，作者"(元稹)"是 `span` 的直接文本、在 `a` 标签外面。用 `a/text()` 只能拿到诗名，拿不到作者，所以作者用 `./text()`。
- 为什么字段提取用 `row.xpath()` 而不是从整张页面重新取第一条：循环里每个 `row` 是当前这一首诗的节点，用 `row.xpath("./a/text()")` 只在这一个节点内取值；如果从整张 `response` 取第一条，10 次循环会全部拿到"行宫 元稹"，造成重复。

**截图：** 一个真实HTML节点、关键XPath和10组名称作者输出。

![02-list-xpath1](images/02-list-xpath1.png)
![02-list-xpath2](images/02-list-xpath2.png)
![02-list-xpath3](images/02-list-xpath3.png)

## 第二阶段：列表数据与CSV（第2课时，单元4—6）

### 1. Item与输出

- Item中声明的字段：`name`、`author`、`content`、`url`（`items.py` 中4个 `scrapy.Field()`）。
- 本阶段实际赋值的字段：只赋 `name`、`author`；`content` 留第三阶段，`url` 本实验不要求填入。
- `yield item` 所在位置：`parse()` 的 `for row in rows` 循环内，每首诗新建一个 `ShiciItem()` 后在循环末尾 `yield item`。
- 解释 `print()` 和 `yield` 的区别：`print()` 只是把内容显示到终端，数据不进入Scrapy的处理链；`yield item` 才把结构化数据交给Scrapy引擎，供导出器写CSV/JSON或管道入库。`yield` 写在循环里每次输出一条，不会像 `return` 那样在第一首就结束函数。

**截图：** Item定义和输出代码。

![03-item-yield1](images/03-item-yield1.png)
![03-item-yield2](images/03-item-yield2.png)

### 2. CSV保存与回读

- 实际运行命令：`scrapy crawl tangshi -O data/tangshi_list.csv -s FEED_EXPORT_FIELDS=name,author -s FEED_EXPORT_ENCODING=utf-8-sig -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase2.log`
- CSV路径：`/home/pwuser/workspace/lab04/shici/data/tangshi_list.csv`
- 编码与表头顺序：`utf-8-sig`，表头 `name,author`
- CSV回读记录数（不含表头）：10
- 缺失数量与不同名称数量：两列缺失均为 0；不同名称 10 个
- `phase2.log` 的 `item_scraped_count`：10

| 样本 | 诗名 | 作者 | 与网页是否一致 | 差异与处理 |
|---|---|---|---|---|
| 第一条 | 行宫 | 元稹 | 一致 | 无 |
| 中间一条 | 杂诗 | 王维 | 一致 | 无 |
| 最后一条 | 哥舒歌 | 西鄙人 | 一致 | 无 |

**截图：** 实际表头、pandas回读结果及统计。

![02-list-xpath3](images/02-list-xpath3.png)
![04-csv-check](images/04-csv-check.png)

## 第三阶段：详情请求与正文（第3课时，单元7—9）

### 1. 请求与数据传递

- 一条真实相对链接：`/gushiwen/ts/shiwenv_45c396367f59`（"行宫"）。
- 补全后的实际请求地址：`http://www.bspider.top` + 相对链接 = `http://www.bspider.top/gushiwen/ts/shiwenv_45c396367f59`。
- Request中meta的键名和保存的对象：键名 `kk`，保存当前这首诗的 `ShiciItem`（已填好 `name` 和 `author`）。
- callback指定的方法：`self.parse_detail`。
- 接收Item的位置：`parse_detail(self, response)` 开头 `item = response.meta["kk"]`。
- 为什么callback后面不加括号：`callback=self.parse_detail` 传的是**函数引用**，由Scrapy在详情响应回来时自动调用；写 `self.parse_detail()` 会立刻执行函数并把返回值当callback，不符合调度机制。
- 为什么不能用一个全局变量保存“当前诗名”：详情页请求完成顺序与列表顺序不一定相同（并发/网络耗时不同）。若用全局变量，后发的请求回来时覆盖变量，会把诗名和正文配错。让每条Request用 `meta={"kk": item}` 自带对应Item，响应回来时从 `response.meta` 精确取回，就不会串位。
- 本阶段在哪里输出完整Item，列表回调中原有的 `yield item` 怎样处理：完整Item只在 `parse_detail()` 末尾 `yield item` 一次；列表 `parse()` 末尾第二阶段那句 `yield item` 已删除，改为 `yield scrapy.Request(...)`。否则会同时输出"只有名称作者"和"含正文"两组共20条记录。

**截图：** 发出Request、传递meta、接收meta及输出Item的代码。

![05-request-meta](images/05-request-meta.png)

### 2. 正文与JSON核对

- 正文XPath：`string((//div[@class='contson'])[1])`
- 使用 `string(...)` 的原因：正文HTML是 `寥落古行宫，宫花寂寞红。<br>白头宫女在，闲坐说玄宗。`，诗句被 `<br>` 分隔。用普通 `text()` 只能取到换行前或某一段文字；`string(节点)` 取得该节点及所有后代节点的完整文字，`<br>` 前后的诗句都能拿到。另外详情页实际有 **4 个** `contson`（第一个是本诗正文，其余是相关推荐的诗），所以用 `[1]` 明确锁定第一个，避免取错。
- 正文清洗去掉哪些字符，保留哪些内容：只去掉 `\n` 和半角空格（`.replace("\n","").replace(" ","")`），保留诗句标点（`，。？`等）和网站提供的异文注释，例如"山中送别"正文里的 `(明年一作：年年)` 原样保留。
- JSON路径：`/home/pwuser/workspace/lab04/shici/data/tangshi_detail.json`
- 实际记录数、缺失数、不同名称数量：10条；`name`/`author`/`content` 三列缺失均为 0；不同名称 10 个；三字段无空字符串。

| 诗名 | 作者是否正确 | 正文是否完整 | `<br>`前后诗句是否都保留 | 差异与处理 |
|---|---|---|---|---|
| 行宫 | 是（元稹） | 是 | 是，"寥落古行宫，宫花寂寞红。"与"白头宫女在，闲坐说玄宗。"均保留 | 无 |
| 自选：登鹳雀楼 | 是（王之涣） | 是 | 是，"白日依山尽，黄河入海流。"与"欲穷千里目，更上一层楼。"均保留 | 无 |
| 自选：山中送别 | 是（王维） | 是 | 是，前后两句均保留，且异文注释`(明年一作：年年)`也保留 | 无 |

**截图：** 正文HTML、解析代码、统计和3首诗的网页与结果对照。

![06-detail-json1](images/06-detail-json1.png)
![06-detail-json2](images/06-detail-json2.png)
![06-detail-json3](images/06-detail-json3.png)

## 第四阶段：MySQL入库与验证（第4课时，单元10—13）

### 1. 连接与建表

| 参数 | 实际值（密码打码） | 含义 |
|---|---|---|
| host | `mysql` | 课程Docker网络中的MySQL服务名，不是Windows本机 |
| port | `3306` | 容器网络中的MySQL端口 |
| user | `student` | 课程预置的教学账号 |
| password | ****** | 教学账号密码，提交时不写明文 |
| database | `smartpark_lab` | 课程已有的教学数据库 |

- 为什么host使用服务名而不是localhost：Docker中 `localhost` 指当前工作区容器自己，MySQL在另一个容器里；容器间通过Docker内部网络用服务名 `mysql` 互相访问。不用Windows本机root账号，也不需要开放宿主机3306端口。
- 建表执行结果；已有表是否保留：`CREATE TABLE IF NOT EXISTS tangshi (...)` 执行成功；`IF NOT EXISTS` 保证已有表时保留，不清空历史数据。本次首轮建表时库内该表为空，`before_count = 0`。
- 表中id的作用：`id INT PRIMARY KEY AUTO_INCREMENT`，自增主键，由数据库自动编号，INSERT时不用自己填；核对时按 `ORDER BY id DESC LIMIT 10` 取本轮最后插入的10条。

**截图：** 配置（密码打码）、建表及本轮入库前条数。

![07-db-config1](images/07-db-config1.png)
![07-db-config2](images/07-db-config2.png)

### 2. 管道与字段对应

- 连接在哪个方法建立：`MySQLPipeline.open_spider()`，爬虫启动时建立一次连接和游标，不为每首诗重连。
- 单条数据在哪个方法处理：`process_item(self, item, spider)`，每收到一条完整Item执行一次INSERT。
- 管道类怎样在settings.py中启用：`ITEM_PIPELINES = {"shici.pipelines.MySQLPipeline": 300}`；`300` 是管道执行顺序，不是数量。前三阶段该项为 `{}`，第四阶段改为上面的字典，文件中只保留一份有效定义。
- `commit()` 和 `return item` 分别有什么作用：`commit()` 提交本条INSERT，真正写入数据库；`return item` 把处理后的Item交回Scrapy，使后面的JSON导出仍能使用这条数据。

| SQL列名（按顺序） | 对应Item键 | 对应values中第几个值 |
|---|---|---|
| name | `item["name"]` | 第1个 |
| author | `item["author"]` | 第2个 |
| content | `item["content"]` | 第3个 |

**截图：** 管道代码、参数化SQL及启用配置。

![08-pipeline1](images/08-pipeline1.png)
![08-pipeline2](images/08-pipeline2.png)

### 3. 本轮入库核对

- 本轮实际运行命令：`scrapy crawl tangshi -O data/tangshi_mysql.json -s FEED_EXPORT_FIELDS=name,author,content -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase4.log`
- 入库前条数：10（第二轮）。第一轮为 0。
- 入库后条数：20（第二轮）。第一轮为 10。
- 本轮新增条数：10（两轮各新增10）。
- 本轮JSON路径和条数：`data/tangshi_mysql.json`，10条。
- 最后10条数据库记录与JSON是否逐字段一致：是。两边都按 `(name, author, content)` 组成元组、`sorted()` 后比较，通过；请求完成顺序不同不影响判断。
- 是否出现ERROR或弃用警告，分别怎样处理：四份日志 `ERROR` 均为 0。`phase4.log` 有3条 `ScrapyDeprecationWarning`，提示 Scrapy 2.19 未来版本不再向管道方法传 `spider` 参数；手册说明当前课堂环境仍能运行，警告不等于失败，因此保留现有写法，同时未据此忽略连接、SQL或字段错误。
- 若误运行多次、站点变化或未达到10条，如实说明：无站点变化，每轮均为10条。核对单元第一次运行后曾再次重跑，因"数据库准备"单元会重新读取 `before_count`，把它从0刷新成10，导致 `assert after_count-before_count == 10` 失败。按手册"重新建立本轮前后计数"的处理办法，在未清表的前提下重新记录第二轮入库前计数为10，再运行一次入库爬虫，得到入库后20、本轮新增10，核对通过。数据库历史数据完整保留，没有清表凑数量。

**截图：** 前后计数与逐字段比较结果。

![09-db-verify1](images/09-db-verify1.png)
![09-db-verify2](images/09-db-verify2.png)

## 四个代码理解题

1. 找到获取所有诗词节点和提取名称、作者的代码，解释 `response.xpath()` 与 `row.xpath()` 的区别。

答：`rows = response.xpath("//div[@class='typecont']/span")[:10]` 从整张列表页响应中定位所有诗词节点；循环内 `name = row.xpath("./a/text()").get()`、`author = row.xpath("./text()").get()` 从当前节点取字段。`response.xpath()` 的作用域是整份HTML文档，`//` 表示从任意层级查找；`row.xpath()` 的作用域只有当前这一个 `span` 节点，`./` 表示从该节点开始向下找。若字段都从 `response` 取，10次循环会重复取到第一条"行宫"；用 `row.xpath()` 才能保证每首诗取到自己的名称与作者。

2. 找到详情Request和回调函数的代码，说明Item怎样从列表页传给详情页，以及完整Item在哪里输出。

答：列表 `parse()` 中先创建 `ShiciItem()` 并填入 `name`、`author`，然后 `yield scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)`。Item 作为 `meta` 字典中 `kk` 键的值，随请求一起交给Scrapy调度；详情响应返回后，`parse_detail()` 用 `item = response.meta["kk"]` 按同样的键名取回这个Item，补上 `content`，最后在 `parse_detail()` 末尾 `yield item` 输出完整Item。列表回调中原来的 `yield item` 已删除，所以不会输出缺正文的半成品。

3. 找到正文XPath和清洗代码，解释为什么使用 `string(...)`，怎样验证没有漏掉后半首诗。

答：正文XPath是 `string((//div[@class='contson'])[1])`。详情页正文含 `<br>`，如"寥落古行宫，宫花寂寞红。<br>白头宫女在，闲坐说玄宗。"，普通 `text()` 只取到某个文本片段，而 `string(节点)` 会把该节点及所有后代的文字拼成完整字符串，`<br>` 前后都能取到；`[1]` 是因为页面有4个 `contson`，第一个才是本诗正文。清洗只去掉 `\n` 和空格，保留标点与异文注释。验证方法：核对JSON中"行宫"正文为"寥落古行宫，宫花寂寞红。白头宫女在，闲坐说玄宗。"，`<br>` 前后两句都在；"山中送别"连异文注释 `(明年一作：年年)` 也保留，说明没有截断；三字段非空检查和10个名称唯一检查也全部通过。

4. 找到INSERT和提交代码，说明三个字段怎样对应SQL占位符；解释为什么重复运行仍可能重复入库，以及 `-O` 是否会清空数据库。

答：`pipelines.py` 中 `values = (item["name"], item["author"], item["content"])`，`sql = "INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)"`，`self.db_cur.execute(sql, values)` 按位置把三个字段依次绑定到三个 `%s`，再 `self.db_conn.commit()` 提交。重复运行仍可能重复入库：Scrapy 的 `dupefilter` 只在**同一次运行内**去重，MySQL 不会跨运行自动识别重复，`-O` 只覆盖导出的JSON文件，不清空数据库、也不给表加唯一约束，所以再跑一次爬虫会再插入10条（实测第一轮0→10、第二轮10→20）。本次用"入库前/后计数 + JSON逐字段比较"来核对本轮新增，而不是依赖文件覆盖。

## 问题处理与AI使用

| 实际问题或报错 | 定位证据 | 修改位置与原因 | 重新验证结果 |
|---|---|---|---|
| 详情页有4个 `contson`，担心取到相关推荐的正文 | 在课程容器打印4个节点的id和文本开头：第1个 `contson45c396367f59` 是"行宫"正文，其余是别的诗 | 正文XPath由 `string(//div[@class='contson'])` 改为 `string((//div[@class='contson'])[1])`，明确锁定第一个 | "行宫"JSON正文为"寥落古行宫，宫花寂寞红。白头宫女在，闲坐说玄宗。"，正确 |
| 核对单元重跑后 `assert after_count-before_count == 10` 失败 | "数据库准备"单元再次执行，把 `before_count` 从0刷新成10，而库内已是10条，差值为0 | 按手册"重新建立本轮前后计数"处理：不清表，重记第二轮入库前为10，再运行一次入库爬虫 | 入库后20、本轮新增10，数据库最后10条与JSON逐字段一致 |
| `phase4.log` 出现3条 `ScrapyDeprecationWarning` | 日志显示 Scrapy 2.19 提示管道方法的 `spider` 参数未来不再传入 | 手册说明当前环境仍可运行，保留教材写法；同时检查 `ERROR` 数为0、入库和核对均通过 | 四份日志 `ERROR` 均为0，10条数据成功入库 |

- 是否使用AI；用于哪些位置：是。用于解释Scrapy的选择器与XPath写法、`yield`/`meta`/callback机制、MySQL配置与去重原理，协助检查代码空白、整理报告文字和核对统计数字。
- 对AI建议怎样进行网页、代码或数据核对：所有XPath先在课程容器用 `parsel` 对真实页面取值验证（320个节点、前10首名称作者、4个contson的位置）；四阶段代码补全后在Terminal真实运行，检查 `item_scraped_count: 10` 与日志 `ERROR` 数；CSV/JSON/数据库用 `实验核对.ipynb` 的断言和逐字段比较核对；截图和最终数字均以真实运行结果为准，未用AI生成的文字代替真实数据。

## 提交自查

- [x] 四阶段代码已补全，工程文件已保存。
- [x] CSV、两份JSON和必要日志完整。
- [x] Notebook保留真实统计与核对输出，未用手工数据冒充结果。
- [x] 截图与四阶段对应，解释了关键代码。
- [x] 保留已有数据库数据，没有清表凑数量。
- [x] 密码与认证信息已遮挡，未混入教师答案和无关文件。
- [x] 上传到原GitHub作业仓库，并向学习通提交原仓库链接。

