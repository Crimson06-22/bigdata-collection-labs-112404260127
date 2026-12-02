# 实验三报告：QQ邮箱采集（Selenium版）

- 班级：数据1241
- 姓名：陈俊宏
- 学号：112404260127
- 第1—2课时实验日期：2026.11.20
- 第3—4课时实验日期：2026.11.20
- 第5—6课时实验日期：2026.12.2
- 第7—8课时实验日期：2026.12.2
- 所用工具：Selenium
- 工具版本与运行环境：Python 3.12.3，Selenium 4.27.1，pandas 3.0.5；Docker 课程环境 JupyterLab + `course_visual` 提供的可视浏览器与 Chromium 驱动
- 实验Notebook文件名：`qqmail_lab03.ipynb`
- GitHub原作业仓库链接：https://github.com/Crimson06-22/bigdata-collection-labs-112404260127
- 数据来源（教师练习邮件 / 自备无敏感练习邮件 / 其他，说明）：自备无敏感练习邮件

> 四个阶段写在同一份报告中，最后统一提交一次。截图放在 `images/`，关键代码显示文件名、行号或单元位置，用红框标出，每项附2—3句话解释。只填写真实结果；未完成写明原因。截图、CSV和Notebook输出提交前脱敏，不展示登录凭据。

对应[学生指导书](实验指导书-Selenium版.md)。单元1—2为第一阶段，3—6为第二阶段，7—9为第三阶段，10—12为第四阶段；单元13为选做，本次未选做。

## 第一阶段：扫码登录（第1—2课时）

### 1. 环境和运行方式

- 使用的启动脚本：先 `start-course.bat` 启动课程环境，再 `install-visual.bat`（已安装），最后 `start-course-visual.bat` 同时打开 JupyterLab 和浏览器画面
- 运行位置：Docker内JupyterLab的Notebook代码单元
- 自己新建的Notebook文件名：`qqmail_lab03.ipynb`
- 所选工具版本：Selenium 4.27.1（课程环境 Python 3.12.3）
- 启动或依赖问题及处理：无。`sys.path` 加入 `L07_L08_visual` 后 `import course_visual` 并调用 `prepare()` 即可连上 Docker 中的浏览器；驱动路径由课程环境提供。

**截图：** 环境成功运行和工具版本，注意遮挡可视化连接中的认证信息。

![环境与工具版本](images/01-env.png)

### 2. 扫码与登录判断

- 人工完成的操作：在课程可视浏览器窗口打开 `https://mail.qq.com/` 后，用手机QQ扫码并在手机上确认登录
- 登录成功控件的定位方式和选择器：`By.XPATH`，`//*[text()[normalize-space(.)='Inbox' or normalize-space(.)='收件箱']]`
- 等待条件与最长等待时间：`EC.element_to_be_clickable(inbox)`，`WebDriverWait(wd, 600)`
- 本次实际结果：输出“请在浏览器画面中扫码”后等待；扫码完成、收件箱控件可点击后输出“登录成功”，并点击进入收件箱。

**截图：** 登录判断代码和真实成功输出；若失败，附实际报错。

![02-login](images/02-login.png)

说明：程序如何区分“页面已打开”和“已经登录”？

答：`wd.get()` 只负责把页面加载出来，此时可能还停在扫码页，返回并不代表已经登录。我用 `WebDriverWait(wd, 600).until(EC.element_to_be_clickable(inbox))` 等左侧“收件箱/Inbox”控件真正可点击，才认为登录完成并继续点击。用条件等待而不是 `time.sleep(固定秒数)`，因为扫码快慢由人决定，固定等待太短会误判、太长又浪费时间；元素可点击还能避开页面刚跳转时的旧元素。

## 第二阶段：采集10封邮件并保存CSV（第3—4课时）

### 1. 页面分析与字段提取

| 目标 | 实际使用的定位方式 | 取值方法 |
|---|---|---|
| 一封普通邮件 | `By.CSS_SELECTOR`，`.mail-list-page-item` | `find_elements` 取整批；`get_attribute("data-mailid")` 取ID |
| 发件人 | `By.CSS_SELECTOR`，`.cmp-account-nick` | `row.find_element(...).text` |
| 发件人邮箱 | 悬停后页面卡片 `.xmail-cmp-account-card .cmp-email-address` | `email_node.text` |
| 主题 | `By.CSS_SELECTOR`，`.mail-subject` | `row.find_element(...).text` |
| 列表时间 | `By.CSS_SELECTOR`，`.mail-time` | `row.find_element(...).text` |

- 如何识别并跳过聚合入口：入口项带 `.gg-unread-count` 标记，不是单封邮件。用 `row.find_elements(By.CSS_SELECTOR, AD_CSS)` 判断，非空就直接 `return None`，外层循环跳过。
- 如何确保邮箱属于当前邮件，而不是上一封的卡片：先把鼠标移到同一行的 `.mail-time` 上，等上一张卡片 `invisibility_of_element_located` 消失；再把鼠标移到当前发件人 `.senders-list` 上，等 `visibility_of_element_located` 出现后读 `.cmp-email-address`。这样每次读的都是当前悬停行的卡片。

**截图：** 一封邮件的父容器、关键字段定位代码，以及正确解析的一条脱敏样本。

![03-selectors1](images/03-selectors1.png)
![03-selectors2](images/03-selectors2.png)

说明：选择一个字段，解释从页面节点到自己代码中选择器的过程。

答：以“主题”为例，在开发者工具里点选第一封邮件的主题文字，看到它位于一条 `.mail-list-page-item` 内部的 `.mail-subject` 节点。这个 class 在每条普通邮件里都出现，所以不写从页面根节点开始的完整路径，而是先取 `row = get_row(mail_id)`，再在 `row` 内用 `SUBJECT_CSS = ".mail-subject"` 相对定位。这样翻页或列表插入新元素时，只要邮件行结构不变就仍能匹配；最后用 `.text` 读取可见文字。

### 2. CSV保存与回读

- 原始CSV本地路径：`private_data/mail_basic.csv`
- 公开CSV路径：`data/mail_basic_public.csv`
- 实际表头：`发件人,邮箱,主题,时间`
- 成功采集的普通邮件数：10
- CSV回读数据行数（不含表头）：10
- 是否为10条、每条4字段；若不符，说明原因：是。10 行数据、4 列，无空字段；循环采到 10 条普通邮件即 `break`，已跳过带聚合入口标记的项。

**截图：** 框出 `pd.DataFrame()`、`to_csv()`、`read_csv()`，以及 `index=False`、编码和条数统计。

![04-basic-csv](images/04-basic-csv.png)

### 3. 样本核对

选第一封、中间一封和最后一封，逐字段对照页面与CSV。下表用代号表示，不写出私人邮件内容。

| 样本 | 邮件位置或脱敏代号 | 发件人、邮箱、主题、时间是否一致 | 差异与处理 |
|---|---|---|---|
| 1 | 第1封（公开CSV：发件人01 / 主题01 / Nov 12） | 一致 | 无 |
| 2 | 第5封（发件人05 / 主题05 / Oct 19） | 一致 | 无 |
| 3 | 第10封（发件人09 / 主题10 / Oct 10） | 一致 | 无；第9、10封主题不同但发件人相同，按行逐条核对未串位 |

**截图：** 脱敏后的3条核对证据。

![05-basic-check1.png](images/05-basic-check1.png)
![05-basic-check2.png](images/05-basic-check2.png)

### 第二阶段检查记录

- [x] 扫码登录和登录状态判断完成。
- [x] 10封普通邮件采集、CSV保存和核对完成。
- [x] 源码、原始数据、截图和本报告已在本地保存。

未完成项与下一次需要继续的工作：无。

## 第三阶段：滚动采集与邮件ID去重（第5—6课时）

### 1. 滚动与等待

- 滚动容器选择器：定义了 `SCROLL_CSS = ".mail-list-page-items__scroll--first-scroll-body"`；实际 `get_box()` 用 `execute_script` 从一条邮件项向上查找 `scrollHeight > clientHeight + 20` 且 `overflow-y` 为 `auto/scroll` 的祖先，避免页面 class 变化时失效
- 每批开始位置如何记录：`top = wd.execute_script("return arguments[0].scrollTop", get_box())`，在本批解析之前读取
- 下一屏位置如何计算：`next_top = min(top + height, full_height - height)`，其中 `height` 为 `clientHeight`，`full_height` 为 `scrollHeight`；再用 `arguments[0].scrollTop = arguments[1]` 写入
- 怎样判断新一批已更新：滚动前保存 `old_ids = get_ids()`，滚动后 `wait.until(lambda d: get_ids() != old_ids)`，等整批ID变化，而不是等某个元素
- 实际停止原因：完成3批（第3批后 `batch == 2` 主动 break）；未提前到达列表末尾，也未发生异常

**截图：** 滚动、等待列表ID变化、停止条件的代码与真实日志。

![06-scroll](images/06-scroll.png)

### 2. 邮件ID与去重

- 邮件ID来自哪个属性：邮件行的 `data-mailid` 属性，由 `row.get_attribute("data-mailid")` 读取
- `seen_ids` 在哪里创建，怎样跨批次共用：在 `collect_batches()` 内 `records, seen_ids = [], set()` 创建一次，作为参数传给同一轮三批的 `parse_batch()`，批次之间不重建
- ID何时加入集合：只有在 `read_list_mail(mail_id)` 成功返回非空记录（且不是广告项）后，才 `seen_ids.add(mail_id)`；跳过和失败的邮件不进集合

**截图：** ID读取、重复跳过和集合更新代码。

![07-dedup-code1](images/07-dedup-code1.png)
![07-dedup-code2](images/07-dedup-code2.png)

| 批次 | 本批新增唯一邮件数 | 累计唯一邮件数 |
|---|---|---|
| 1 | 25 | 25 |
| 2 | 20 | 45 |
| 3 | 19 | 64 |

- 原始CSV：`private_data/mail_pages.csv`
- 公开CSV：`data/mail_pages_public.csv`
- CSV列数及表头（应为5列：邮件ID、发件人、邮箱、主题、时间）：5列，表头为 `邮件ID,发件人,邮箱,主题,时间`
- CSV数据行数：64
- 唯一ID数量：64
- 重复ID数量：0
- 在同一运行中重复采集已有批次，新增条数：0
- 重复采集后，CSV是否增加记录：没有增加，`CSV内容未变： True`

**截图：** 回读数量、ID唯一性核对，以及同一次运行中重复采集新增0条的证据。

![08-dedup-verify](images/08-dedup-verify.png)

说明：为什么这项验证能证明去重，而仅仅关闭程序后重新覆盖CSV不能证明？

答：本次把前5封已采过的 `邮件ID` 直接送回 `parse_batch(replay_ids, seen_ids)`，用的还是同一轮的 `seen_ids` 集合。函数内 `if mail_id in seen_ids: continue` 会把它们全部跳过，因此 `replayed` 长度为0，重新保存前后 `CSV内容未变： True`，说明是去重逻辑在阻止重复写入。如果只是关掉程序再重新覆盖CSV，内存里的 `seen_ids` 会重新变成空集合，同一批邮件会被再次采到，覆盖文件只是结果相同，并不能证明程序识别了重复。

## 第四阶段：邮件详情与正文采集（第7—8课时）

### 1. 进入详情并返回

- 试采CSV本地路径：`private_data/mail_details_trial.csv`（仅本地核对，不要求提交）
- 先行测试的3封邮件代号：公开CSV中的 `主题01`（正文738字符）、`主题02`（443字符）、`主题03`（644字符），均为发件人01—03
- 点击详情的定位方式：`get_row(mail_id).find_element(By.CSS_SELECTOR, SUBJECT_CSS).click()`，即在该行内点主题
- 正文容器选择器：`BODY_CSS = ".mail-detail-content"`，用 `EC.visibility_of_element_located` 等待后用 `.text.strip()` 取可见文字
- 返回列表和恢复位置的方法：`finally` 中点击 `BACK = (By.XPATH, "//*[contains(@class,'ui-btn-text') and normalize-space(.)='Back']/..")`，等 `ROW_CSS` 行重新出现，再用 `execute_script("arguments[0].scrollTop = arguments[1]", get_box(), top)` 恢复到进详情前的滚动位置
- 怎样重新定位滚动后的元素：不保存旧元素引用，而是用属性选择器 `f'{ROW_CSS}[data-mailid="{mail_id}"]'` 实时 `find_element` 重新查找；`wait` 还设置了 `ignored_exceptions=(StaleElementReferenceException,)`，遇到失效元素自动重试

**截图：** 进入详情、读取正文、返回和恢复列表位置的关键代码。

![09-detail](images/09-detail.png)

### 2. 接入批次循环并核对

- 计划采集批次（通常3批；提前到末尾时说明）：3批。试采 `max_mails=3` 时第1批采够3封即停止；正式采集为3批，日志同样是 25/20/19
- 正文CSV列数及表头（应为7列：邮件ID、发件人、邮箱、主题、时间、正文、附件文件）：7列，表头为 `邮件ID,发件人,邮箱,主题,时间,正文,附件文件`
- 实际保存正文记录数：64
- 有可见文字的正文数：63
- 空正文或失败数及原因：1条。该邮件在详情页没有可见正文文字，属于图片/纯展示型邮件，按要求如实留空，不做OCR，不填预期内容
- 与阶段3邮件ID范围不同的原因（相同时写“一致”）：一致。64条正文记录的ID集合与 `mail_pages.csv` 相同，重复ID数为0
- 原始CSV：`private_data/mail_details.csv`
- 公开CSV：`data/mail_details_public.csv`

| 样本 | 邮件代号 | 正文实际字符数 | 与详情可见文字是否一致 | 返回后能否继续 |
|---|---|---|---|---|
| 1 | 发件人01 / 主题01（第1封） | 738 | 一致（已脱敏核对） | 能，继续采到第2、3封 |
| 2 | 发件人02 / 主题02（第2封） | 443 | 一致（已脱敏核对） | 能 |
| 3 | 发件人32 / 主题（第32封） | 522 | 一致（已脱敏核对） | 能，后续批次正常采集 |

**截图：** CSV回读数量、正文长度及脱敏后的正文核对样本。不要展示私人正文原文。

![10-body-check](images/10-body-check.png)

说明：怎样确认保存的是正文，而不是主题、摘要或整个页面？

答：正文只从详情页的 `.mail-detail-content` 节点用 `.text.strip()` 读取，这个容器对应邮件正文区域，不是列表里的主题 `.mail-subject`，也不是整页 `driver.page_source`。试采时把三封的正文长度打印出来（738、443、644字符），明显长于主题文字，且与详情页可见文字逐字一致，所以是正文。正文本身含换行和逗号，但由 pandas 的 `to_csv`/`read_csv` 处理引号，统计邮件数用 `len(detail_df)` 按 CSV 数据行计算，不按文本行数统计，避免把正文里的换行当成新记录。

### 3. 选做：附件下载

- 是否选做：未选做
- 选做试采CSV：`private_data/mail_attachments_trial.csv`（附件和原始结果保留本地，本次未生成）
- 使用的无敏感练习附件类型：不适用
- 成功下载文件数：不适用
- 文件大小及完成状态：不适用
- 没有附件的邮件如何处理：本阶段未选做，`DOWNLOAD_ATTACHMENTS` 保持 `False`，`read_detail()` 中附件字段统一留空字符串；正文采集不受影响。

未选做，按要求写明即可，不影响正文必做项。

## 问题与解决

- 遇到的问题、定位过程、修改及实测结果：
  1. 页面更新时旧元素失效（`StaleElementReferenceException`）：把 `wait` 设为 `ignored_exceptions=(StaleElementReferenceException,)`，并在 `get_ids()` 内把整批ID读取放在 `wait.until` 里，遇到失效就重读整批；`get_row()` 每次用 `data-mailid` 属性实时重新定位，不缓存旧节点。
  2. 邮箱卡片可能取到上一封：`ActionChains(wd).move_to_element(time_node).perform()` 先把鼠标移到时间上，等 `EMAIL_CSS` 不可见，再悬停当前发件人等卡片可见后读取。三批 64 封的邮箱字段全部非空。
  3. 滚动容器 class 可能变化：虽然定义了 `SCROLL_CSS`，但 `get_box()` 用 JS 从邮件项向上查找真正可滚动的祖先，实测 3 批滚动正常，新增 25/20/19。
  4. 1封邮件正文为空：核对详情页确认没有可见正文，保留空字符串，不编造内容。
- 尚未解决的问题或未完成步骤：无。单元13附件下载为选做，本次未选做。

## 思考题

1. 人工扫码完成了什么？程序如何判断已经登录？为什么不能只用固定等待？

   答：人工扫码在手机QQ上确认了本次Web登录授权，浏览器从扫码页跳到已登录的邮箱首页，这一步程序无法代劳。程序用 `WebDriverWait(wd, 600).until(EC.element_to_be_clickable(inbox))` 等“收件箱/Inbox”控件可点击，把“已登录”转化成可检测页面状态，随后点击进入收件箱。不能只用固定等待，因为扫码时间完全由人控制：写短了页面还没跳过去，找不到控件就报错；写长了即使很快扫完也要空等。条件等待配合600秒上限，既不误判也不无限等。

2. 为什么按邮件ID去重，而不按发件人或主题？结合自己的实测说明。

   答：发件人和主题都可能重复。本次采到的10封基础邮件里，Steam Support 出现3次、GitHub 出现3次，主题也有重复；如果按发件人或主题去重，会把不同邮件误删。每个邮件行有唯一的 `data-mailid`，能准确区分同一发件人的不同邮件。实测三批按ID去重后是 25+20+19=64 条，唯一ID 64、重复ID 0；把前5个已采ID重放时新增0条、CSV内容未变，说明ID去重有效。

3. 列表摘要和详情正文有什么区别？返回列表后如何避免失效元素和漏采？

   答：列表摘要是收件箱行里的主题和简短预览，只用于定位邮件；详情正文是点开邮件后在 `.mail-detail-content` 中的完整可见文字，本次试采三封分别是738、443、644字符，明显长于主题。返回后不保存旧的行元素引用，而是用 `f'{ROW_CSS}[data-mailid="{mail_id}"]'` 按ID重新查找；`finally` 保证无论正文读取成功与否都会点返回、等列表行出现、把 `scrollTop` 恢复到进详情前的位置，再等目标行重新出现。这样既不会因页面重建拿到失效元素，也不会因为回到列表顶部而漏采后续邮件——正式三批仍采到64封，与只采列表的阶段3一致。

4. 结合所选工具，说明一次真实问题的定位与修改。若使用AI，写明哪些建议经过自己的运行核对。

   答：真实问题是悬停取邮箱时可能拿到上一封的卡片。定位过程：打印一条记录发现邮箱与发件人对不上，检查开发者工具看到邮箱卡片是页面级浮层，切换悬停对象时旧卡片先消失、新卡片后出现。修改是先移到 `.mail-time` 等 `EC.invisibility_of_element_located((By.CSS_SELECTOR, EMAIL_CSS))`，再悬停 `.senders-list` 等 `EC.visibility_of_element_located` 后读取。修改后三批64封邮箱字段全部非空，样本核对一致。AI帮助整理了报告文字和脱敏CSV的生成思路；代码和选择器由本人补全，扫码、三批采集、正文采集和去重验证均由本人在课程环境运行后核对结果。

## 最终统一提交检查

- [x] 四阶段在同一份报告中，已区分必做和选做；未完成项如实说明。
- [x] 原仓库 `lab03/` 中包含自己补全的 `qqmail_lab03.ipynb`、三份公开CSV、报告和脱敏截图。
- [x] 原始邮件和私人附件保留在本地，未上传Cookie、登录态文件、账号密码、`.env`或认证连接地址。
- [x] Notebook输出已检查，GitHub上的图片和数据能正常打开（上传后再勾选）。
- [ ] 四阶段结束后统一上传实验三，学习通提交原作业仓库链接（上传后再勾选）。

数据和截图的脱敏方法；各CSV之间怎样保持ID及字段对应关系：

原始CSV与私人附件只放在本地 `private_data/`，不上传。公开CSV放在 `data/`，文件名加 `_public`：发件人按邮箱首次出现顺序统一替换为 `发件人01`、`发件人02`…，邮箱替换为 `senderNN@example.com`，主题按原文统一替换为 `主题NN`，时间保留（只有月日，无个人身份信息），正文替换为 `[正文已脱敏，N字符]` 保留长度供核对，附件文件列为空（未选做）。同一邮箱/主题在所有 CSV 中使用同一代号，邮件ID原样保留且不含姓名邮箱，因此 `mail_basic_public.csv`（无ID）、`mail_pages_public.csv`（64个ID）与 `mail_details_public.csv`（相同64个ID）可凭ID与代号一一对应。截图中的发件人、邮箱、主题、正文和浏览器地址栏 token 全部打码。

如使用AI，简述它帮助了什么，以及自己编写、修改、运行和核对了什么：

AI 帮助整理了本报告的文字表述、说明了脱敏映射规则并生成了三份公开CSV、协助核对统计数字与样本长度。本人补全了 `qqmail_lab03.ipynb` 四阶段全部代码（单元1—12），完成扫码登录、10封基础采集、三批滚动去重、3封试采和64封正文采集；所有数字（10/64/63/1、25+20+19、重复新增0、正文长度）均来自本人运行后的 CSV 与 Notebook 输出，并逐项核对。
