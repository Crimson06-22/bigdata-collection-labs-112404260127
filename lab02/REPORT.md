# 实验二报告：房源采集与 MySQL 存储

- 班级：数据1241
- 姓名：陈俊宏
- 学号：112404260127
- 实验日期：2026/10/27（首次访问教学站、启动 MySQL）；2026/12/02（完成采集、CSV、入库与核对）
- GitHub 仓库链接：<https://github.com/Crimson06-22/bigdata-collection-labs-112404260127>
- 源码文件名：anjuke.ipynb
- 数据库与表：`smartpark_lab.houseinfo`
- 数据来源：在线教学站（未使用教师网页快照）
- 访问时间及结果：2026-10-27 状态码 200，标题“重庆二手房房产网，重庆二手房出售，重庆买房购房交易信息 - 58安居客”，每页 60 条。2026-12-02 复测时只带 `User-Agent` 返回“访问验证-安居客 ws:3703571468”；补全 `Accept`、`Accept-Language`、`Referer` 后恢复 200，每页 60 条，故继续在线采集。
- 快照文件来源与文件名：不适用（本次为在线访问）

> 填写要求：截图放在 `images/` 中，在对应位置插入图片。代码截图要显示文件名、行号或单元位置，用红框标出关键代码，每项写2—3句话解释。只截最终结果或只贴 AI 生成的文字，不能代替实验过程。未完成的项目写明原因，不填写预期结果，不展示个人账号密码。

## 第一阶段：MySQL Docker 更新与启动

- 本次是否需要更新：已完成更新（使用独立 L05 教学数据卷）
- 更新或启动遇到的问题：无。按 `start-course.bat` → `start-mysql.bat` → `mysql-console.bat` 顺序启动，出现 `[PASS] L05 MySQL healthy，账号连接检查通过。` 后输入课程密码进入 `mysql>`。

### 启动环境与建表

依次使用 `start-course.bat`、`start-mysql.bat`、`mysql-console.bat` 启动课程环境、数据库和 MySQL 终端。

**截图：** MySQL 启动成功提示，以及终端中 `USE smartpark_lab`、`SHOW TABLES`、`DESCRIBE houseinfo` 的执行结果。

![MySQL 启动与数据库列表](images/01.png)

![建表结果与入库前条数](images/02.png)

说明：当前使用哪个数据库？`id` 和8个房源字段分别保存什么？

答：当前使用 `smartpark_lab`，房源表是 `houseinfo`。`id` 是 `AUTO_INCREMENT` 自增长主键，由数据库自动生成，用来区分不同记录；其余 8 列按固定顺序保存采集结果：标题、楼盘、地址、户型、建筑面积、楼层、建造年代和每平方米单价。面积与单价列用 `VARCHAR` 保存，保留网页中的 `㎡`、`元/㎡` 单位。

## 第二阶段：房源采集与 CSV 数据存储

### 1. 网页分析与房源解析

#### 选择器是怎样得到的

在 Chrome 中按 F12，使用 **Elements → Copy → Copy selector**。选一个字段，记录从完整路径到相对选择器的过程。

- 选择的字段：标题 `h3.property-content-title-name`
- 复制的原始选择器：`#__layout > div > section > section.list-main > section.list-left > section:nth-child(4) > div:nth-child(1) > a > div.property-content-detail > div.property-content-title > h3`
- 一条房源的父容器选择器：`div.property`
- 最终使用的相对选择器：在 `row` 内用 `h3.property-content-title-name`、`p.property-content-info-comm-name`、`p.property-content-info-comm-address`、`div.property-content-info` 下的 `p.property-content-info-text`、`p.property-price-average`

**截图：** 框出该字段的 HTML 节点和房源父容器，展示选择器的匹配结果。

![Chrome 元素面板中的标题节点](images/04.png)

![房源父容器与匹配结果](images/property-container.png)

说明：删掉了哪些层级？怎样确认父容器刚好包含一条房源？

答：原始路径从 `#__layout` 一直写到 `h3`，中间用了 `:nth-child()`，页面只要多插一个元素就会失效。我删掉了从 `#__layout` 到房源容器之间的所有层级，先选中 `div.property`，再在它内部用相对选择器取字段。在 Elements 面板把鼠标移到 `div.property` 上，高亮区域正好覆盖一条房源的标题、楼盘、地址、属性和价格；再看第二条房源也是同样的 class，Python 里 `soup.select("div.property")` 返回 60 条，因此确认它刚好包住一条房源。

#### 解析8个字段

**截图：** 自己编写的解析代码和首条房源的8个字段输出。代码中必须框出：

- `select()` 和 `select_one()`。
- 面积、单价的定位与取值。
- 建造年代的提取和缺失处理。

![parse-fields](images/parse-fields.png)

首条房源实际解析结果：

| 字段       | 值                              |
| -------- | ------------------------------ |
| title    | 万科物业自营 南坪六公里金域翰林 三号线精装正三房带家具电器 |
| house    | 万科金域学府翰林菁华里                    |
| address  | 南岸学府大道二塘路59号                   |
| struct   | 3室2厅1卫                         |
| area     | 89.9㎡                          |
| floor    | 低层(共27层)                       |
| maketime | 2019年建造                        |
| price    | 16465元/㎡                       |

说明：两个选择方法各用在哪里？怎样确认面积和单价没有取错？

答：`select()` 返回列表，用来取全部 `div.property` 房源和属性组里 5 个 `p.property-content-info-text`；`select_one()` 返回单个节点，用来取标题、楼盘、地址和单价。属性组顺序经打印确认是户型、面积、朝向、楼层、年代：面积取第 2 项 `89.9㎡`，楼层取第 4 项 `低层(共27层)`，没有取成第 3 项的朝向“南北”；单价取 `p.property-price-average` 得到 `16465元/㎡`，不是 `p.property-price-total` 里的总价 `148万`。建造年代取第 5 项，取值前先判断 `len(texts) > 4`，节点缺失时填空字符串。

### 2. 下一页采集

- 下一页 `href` 原值：`?page=2`
- 用 `urljoin()` 补全后的地址：`http://www.bspider.top/anjuke/?page=2`
- 实际停止原因：下一页按钮已禁用（第 10 页的 `a.next` 没有 `next-active`，`href="#"`）

**截图：** 框出提取 `href`、补全地址、循环更新地址和停止条件的代码。附前两页的运行日志，以及最终停止提示。

![pagination](images/pagination.png)

实际翻页日志（文本记录）：

```text
第1页 http://www.bspider.top/anjuke/ 本页60条 累计60条
  href = ?page=2 -> next_url = http://www.bspider.top/anjuke/?page=2
第2页 http://www.bspider.top/anjuke/?page=2 本页60条 累计120条
...
第9页 http://www.bspider.top/anjuke/?page=9 本页60条 累计540条
  href = ?page=10 -> next_url = http://www.bspider.top/anjuke/?page=10
第10页 http://www.bspider.top/anjuke/?page=10 本页60条 累计600条
停止原因: 下一页按钮已禁用（无 next-active，href=#）
采集总条数: 600
```

说明：怎样进入下一页？怎样防止重复采集或无限循环？若中途失败，说明停在哪一步。

答：用 `soup.select_one("a.next.next-active")` 定位活动按钮，`.get("href")` 取出 `?page=2`，再用 `urljoin(current_url, href)` 补成完整地址。循环开始时把当前地址放进 `visited`，遇到重复地址立即报错；取到下一页地址后再检查域名仍是教学站、且不在 `visited` 中，然后 `time.sleep(1)` 才请求。停止条件是分页区域 `ul.page` 存在，但活动的 `a.next.next-active` 消失、且 `a.next` 的 `href="#"`；另外设了 `max_pages=20` 作为安全上限，达到上限记为中止而不是完成。如果房源列表为空、分页区域消失或按钮找不到，都按结构异常抛错，不会当成采集完成。

### 3. 保存 CSV

**截图：** CSV保存与回读代码、回读条数。框出编码、表头和数据写入部分。

![csv-save](images/csv-save.png)

说明：8个字段的顺序是什么？按8个字段完全相同去重后，保存了多少条记录？

答：顺序是 `title → house → address → struct → area → floor → maketime → price`。采集 10 页共 600 条，按 8 个字段完全相同去重，发现 102 条重复记录，保存 498 条。`csv.DictReader` 回读得到 498 行数据（不含表头），与写入条数一致；文件为 `data/houseinfo.csv`。

## 第三阶段：MySQL 数据存储

### 1. 读取 CSV 并入库

本阶段读取第二阶段的 `data/houseinfo.csv`，不重新采集。

**截图：** 框出读取CSV、按8个字段整理入库参数的代码。

![csv-to-db](images/csv-to-db.png)

**截图：** 自己编写的入库代码。框出 `executemany()`、`commit()`、`rollback()`，以及关闭游标和连接的操作。另框出避免重复插入的代码。

![db-insert](images/db-insert.png)

说明：每条记录怎样对应8个参数？成功、失败时分别做什么？再次运行时怎样避免重复插入？

答：`load_csv()` 用 `DictReader` 按固定顺序把每条记录整理成 8 项元组，`INSERT` 语句也按同样顺序写 8 个字段和 8 个 `%s`，所以 `executemany()` 中每个元组的一项对应一个 `%s`，没有用字符串拼接。连接参数里 `autocommit=False`，成功后手动 `commit()`；出错时先 `rollback()`，再在 `finally` 里先关游标、再关连接，即使连接失败也会判断对象是否存在。重跑时先 `SELECT` 库内已有的 8 个字段组成集合，只插入不在这个集合中的记录，因此不会重复插入，也不需要清空表。实际先小批量试写 3 条，再写入剩余 495 条。

### 2. 核对结果

#### 查询条数和样本

**截图：** MySQL 终端中的入库前后 `SELECT COUNT(*)`、重跑后的条数，以及 `SELECT ... LIMIT 5` 的结果。

![db-verify](images/db-verify.png)

实际执行结果（`before_count` 来自截图 02）：

| 项目                         | 实际结果                                                        |
| -------------------------- | ----------------------------------------------------------- |
| 成功采集页数                     | 10                                                          |
| 采集记录数（去重前）                 | 600                                                         |
| 完全相同的重复记录数                 | 102                                                         |
| CSV数据行数（不含表头）              | 498                                                         |
| 入库前条数                      | 0                                                           |
| 入库后条数 / 本次新增条数             | 498 / 498（先试写 3 条，再写 495 条）                                 |
| 关闭上次程序后，同批数据独立重跑的条数 / 新增条数 | 498 / 0                                                     |
| 是否采集完整；未完成的原因              | 完整。第 10 页 `a.next` 已禁用（`href="#"`、`next-active` 消失），按正常末页结束 |

说明：首次入库后的条数应等于去重后的CSV数据行数，8个字段的内容也应一致。若不一致，说明原因。

答：一致。入库前 0 条，入库后 498 条，本次新增 498 条，与去重后的 CSV 数据行数相同。再次运行同一批数据后仍为 498 条、新增 0 条，说明按 8 字段去重的幂等判断有效。把 CSV 的 498 条记录与数据库 `ORDER BY id` 的 498 条记录逐字段比较，8 个字段全部一致。

#### 逐条核对

选取第一条、跨页一条和最后一条，比较网页、CSV与数据库中的8个字段。

**截图：** 三条样本的对照结果，框出面积、单价和年代。

![1.1](images/1.1.png)

![1.2](images/1.2.png)

![1.3](images/1.3.png)

![2.1](images/2.1.png)

![2.2](images/2.2.png)

![2.3](images/2.3.png)

![3.1](images/3.1.png)

![3.2](images/3.2.png)

![3.3](images/3.3.png)

- 样本1（页码或URL、记录位置）：第 1 页 `http://www.bspider.top/anjuke/`，CSV 第 1 条 / 数据库按 `id` 升序第 1 条。标题“万科物业自营 南坪六公里金域翰林 三号线精装正三房带家具电器”，`89.9㎡`，`2019年建造`，`16465元/㎡`。
- 样本2（页码或URL、记录位置）：第 6 页 `http://www.bspider.top/anjuke/?page=6` 第 25 条，对应 CSV 第 301 条。标题“杨家坪 超人气楼盘地段 总价150万左右买九龙半岛品质洋房，”，`90㎡`，`2021年建造`，`16889元/㎡`。
- 样本3（页码或URL、记录位置）：第 10 页 `http://www.bspider.top/anjuke/?page=10` 第 60 条，对应 CSV 第 498 条（最后一条）。标题“恒大照母山 精装3房 内圈位置 户型方正 拎包即住 诚意出售”，`90.2㎡`，`2015年建造`，`15530元/㎡`。

核对结论及差异：三条样本的标题、楼盘、地址、户型、面积、楼层、年代和单价在网页、CSV 与数据库中一致，面积和单价都保留了原单位，没有出现把朝向当楼层或把总价当单价的情况。全部 498 条按 8 字段比较也与 CSV 一致，未发现差异。

## 问题与解决

- 遇到的问题、处理方法及结果：2026-12-02 复测教学站时，只带 `User-Agent` 的请求返回“访问验证-安居客”，状态码仍是 200。处理方法是补全 `Accept`、`Accept-Language`、`Referer` 等浏览器请求头，并在代码里检查标题是否含“访问验证”，一旦出现就立即停止采集并记录。补全后每页正常返回 60 条，完成了 10 页采集。
- 尚未解决的问题、未完成的步骤：无。

## 思考题

1. 本次怎样实现下一页采集？结合自己的代码说明。

   答：先 `soup.select_one("a.next.next-active")` 找到活动按钮，用 `.get("href")` 取出 `?page=2`，再用 `urljoin(current_url, href)` 得到完整地址。循环里维护 `visited` 集合防止重复地址和重复页面，并检查下一页域名仍属于教学站，每次请求前 `time.sleep(1)`。停止条件是 `ul.page` 存在但 `a.next.next-active` 消失、且 `a.next` 的 `href="#"`，说明末页按钮已禁用；分页区域消失或按钮找不到则记为结构异常，另外设置 `max_pages=20` 防止无限循环。
2. 旧代码把 out_list 定义在全局。你把结果列表放在哪里？为什么？

   答：放在 `collect_all()` 函数内部，作为局部变量，函数通过 `return out_list, page_no, stop_reason` 把结果交回。这样每次采集都从空列表开始，不会把上一次运行的结果带进来；重跑或改参数时也不会互相污染，函数只依赖传入的起始地址和参数，更容易核对条数和排查问题。
3. 你怎样获取建造年代？节点缺失或顺序改变时，怎样处理？

   答：先取第一条 `div.property-content-info` 下的全部 `p.property-content-info-text`，打印确认顺序是户型、面积、朝向、楼层、年代，建造年代取第 5 项 `texts[4]`，例如 `2019年建造`。取值前先判断 `len(texts) > 4`，长度不够说明节点缺失或顺序改变，此时填空字符串，不用下标硬取，避免 `IndexError` 或把别的字段当成年代；如果整组顺序变化，需要重新打印属性组确认下标后再采集。

## 提交检查

- [x] 实验一原仓库的 `lab02/` 中已有源码、CSV、报告和真实截图。
- [x] 截图清楚，关键代码已框出，每项附有个人解释。
- [x] GitHub上能打开文件和图片，未上传个人账号密码、`.env`或教师答案。
- [x] 未完成项已如实说明；学习通只交原仓库链接。

如使用 AI，简述它帮助了什么，以及自己修改、运行和核对了什么：

AI 帮助编写和补全了 `anjuke.ipynb` 中的字段解析、分页、CSV 保存与 PyMySQL 入库代码，协助分析 CSS 选择器和属性组顺序，并帮助整理本报告的说明文字。
