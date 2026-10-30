# Course Repo 资源目录

本仓库保存可供课程规划系统发现的跨学科课程资源。根目录 README 是面向人和模型的 Scope 地图：用于发现候选资源，而不是应用运行时数据库。

## 规划系统使用约定

规划系统可将本目录作为候选资源索引，并在执行前将候选资源与当前已部署、可执行的 provider 求交集。目录中出现数学或英语资源，不表示任一部署一定能执行它。

选择资源后，应读取其 manifest 确认身份与入口，再读取 `domain.package.source.path` 指向的来源文档。教材课程通常使用 `textbook.md`；独立读本可使用自己的阅读来源文档。

## 学科目录

- [英语](英语/)：按[小学](英语/小学/)、[初中](英语/初中/)、[高中](英语/高中/)、[大学](英语/大学/)组织课程，[读本](英语/读本/)单独归类。
- [数学](数学/)：现有[小学数学](数学/小学/)课程。
- [语文](语文/)：现有[小学语文](语文/小学/)课程。

目录迁移前冻结的部分英语读本仍保留原教材路径作为来源记录，其 `reader.md` 中指向旧层级的相对教材链接尚待按[读本制作规范](readalong-production-spec.md)完成来源重绑定后修复；可先从本目录中的新课程路径访问教材。读本正文、音频和已有来源哈希未因本次迁移改写。

## 制作规范

- 制作或重做小学英语课程练习，请先阅读 [英语课程内容生成规则](learn-english-course-content-rules.md)，其中规定教材原文、拆句顺序、词组划分和生成后检查。
- 制作或批量交接六年级英语读本，请先阅读 [插画有声读本制作规范](readalong-production-spec.md)，其中包含正文、插画、配音、排版、验收和多 agent 派工模板。

## 课程文字预览

- [三年级英语上下册](英语/小学/新苏教译林版/grade3-courses.html)：2022课标修订版的20个单元与项目课程，含教材重点、原创拆句、对话和句型迁移练习。

2022课标修订版译林英语课程现已覆盖三年级上下册、四年级上下册、五年级上册和六年级上册，每册8个单元、2个项目。三年级上下册、四年级上下册和五年级上册为本批新增的50个原创配套课程；六年级上册沿用现有10个课程。五年级下册和六年级下册的修订版原文尚未取得。

教材课文背诵的素材范围：新版系列六年级上册 Unit 1–8 使用核对过的教材原文；上述50个新增课程及六上2个Project使用原创配套对白或任务导读。为教材课文背诵选择资源时，后52个课程的真实教材课文素材尚待补齐，不能仅凭课程目录齐全认定背诵内容已经完成。

教材版本与来源核验记录：[三年级](.sources/new-yilin-grade3/source-index.json)、[四年级](.sources/new-yilin-grade4/source-index.json)、[五年级](.sources/new-yilin-grade5/source-index.json)。各课程的 manifest 与教材源分别记录课程身份、活动入口和教材事实。

## 可规划资源目录

<!-- weekly-scope-catalog:v1:start -->

### 英语 / 小学 / 新苏教译林版

#### `new-yilin-grade3-semester1-unit1`

- `name`: 三年级上册 Unit 1 - Hello!
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级上册 Unit 1 的原创配套课程
- `description`: 按时段礼貌问候、简短自我介绍与告别；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester1-unit1/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester1-unit1/textbook.md`

#### `new-yilin-grade3-semester1-unit2`

- `name`: 三年级上册 Unit 2 - What's your name?
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级上册 Unit 2 的原创配套课程
- `description`: 询问姓名、介绍自己并结识新同学；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester1-unit2/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester1-unit2/textbook.md`

#### `new-yilin-grade3-semester1-unit3`

- `name`: 三年级上册 Unit 3 - Are you Su Hai?
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级上册 Unit 3 的原创配套课程
- `description`: 确认新朋友身份并交流所在班级；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester1-unit3/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester1-unit3/textbook.md`

#### `new-yilin-grade3-semester1-unit4`

- `name`: 三年级上册 Unit 4 - This is my friend
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级上册 Unit 4 的原创配套课程
- `description`: 把朋友介绍给别人并区分he和she；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester1-unit4/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester1-unit4/textbook.md`

#### `new-yilin-grade3-semester1-project1`

- `name`: 三年级上册 Project 1 - Making friends
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级上册 Project 1 的原创配套课程
- `description`: 制作姓名牌并综合完成结识与介绍朋友的交流；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester1-project1/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester1-project1/textbook.md`

#### `new-yilin-grade3-semester1-unit5`

- `name`: 三年级上册 Unit 5 - She's my mother
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级上册 Unit 5 的原创配套课程
- `description`: 借人物卡介绍父母和兄弟姐妹；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester1-unit5/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester1-unit5/textbook.md`

#### `new-yilin-grade3-semester1-unit6`

- `name`: 三年级上册 Unit 6 - Is he your grandpa?
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级上册 Unit 6 的原创配套课程
- `description`: 确认祖辈及其他家人的身份并认识家庭关系；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester1-unit6/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester1-unit6/textbook.md`

#### `new-yilin-grade3-semester1-unit7`

- `name`: 三年级上册 Unit 7 - Happy Birthday!
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级上册 Unit 7 的原创配套课程
- `description`: 生日祝福、年龄交流与礼貌交换礼物；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester1-unit7/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester1-unit7/textbook.md`

#### `new-yilin-grade3-semester1-unit8`

- `name`: 三年级上册 Unit 8 - I can do this for you
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级上册 Unit 8 的原创配套课程
- `description`: 说明自己的能力并为家人做力所能及的事；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester1-unit8/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester1-unit8/textbook.md`

#### `new-yilin-grade3-semester1-project2`

- `name`: 三年级上册 Project 2 - My family poster
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级上册 Project 2 的原创配套课程
- `description`: 用家庭海报介绍家人并展示自己的关爱行动；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester1-project2/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester1-project2/textbook.md`

#### `new-yilin-grade3-semester2-unit1`

- `name`: 三年级下册 Unit 1 - School things
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级下册 Unit 1 的原创配套课程
- `description`: 识别、询问并妥善收放学习用品；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester2-unit1/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester2-unit1/textbook.md`

#### `new-yilin-grade3-semester2-unit2`

- `name`: 三年级下册 Unit 2 - Clean our classroom
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级下册 Unit 2 的原创配套课程
- `description`: 分工整理教室并表达可承担的清洁任务；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester2-unit2/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester2-unit2/textbook.md`

#### `new-yilin-grade3-semester2-unit3`

- `name`: 三年级下册 Unit 3 - School rules
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级下册 Unit 3 的原创配套课程
- `description`: 理解校规并用礼貌的祈使句表达规则；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester2-unit3/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester2-unit3/textbook.md`

#### `new-yilin-grade3-semester2-unit4`

- `name`: 三年级下册 Unit 4 - Have fun after class
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级下册 Unit 4 的原创配套课程
- `description`: 安排课后活动并说明物品的位置；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester2-unit4/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester2-unit4/textbook.md`

#### `new-yilin-grade3-semester2-project1`

- `name`: 三年级下册 Project 1 - A good student
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级下册 Project 1 的原创配套课程
- `description`: 展示保管文具、参与清洁和遵守校规的做法；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester2-project1/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester2-project1/textbook.md`

#### `new-yilin-grade3-semester2-unit5`

- `name`: 三年级下册 Unit 5 - Fruit
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级下册 Unit 5 的原创配套课程
- `description`: 交流拥有的水果并练习分享；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester2-unit5/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester2-unit5/textbook.md`

#### `new-yilin-grade3-semester2-unit6`

- `name`: 三年级下册 Unit 6 - On the farm
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级下册 Unit 6 的原创配套课程
- `description`: 辨认农场动物并进行近处、远处的复数问答；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester2-unit6/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester2-unit6/textbook.md`

#### `new-yilin-grade3-semester2-unit7`

- `name`: 三年级下册 Unit 7 - Animals
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级下册 Unit 7 的原创配套课程
- `description`: 描述动物并交流喜好，制作动物卡；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester2-unit7/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester2-unit7/textbook.md`

#### `new-yilin-grade3-semester2-unit8`

- `name`: 三年级下册 Unit 8 - Colours
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级下册 Unit 8 的原创配套课程
- `description`: 辨认颜色并描述图中物品；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester2-unit8/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester2-unit8/textbook.md`

#### `new-yilin-grade3-semester2-project2`

- `name`: 三年级下册 Project 2 - My nature park
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语三年级下册 Project 2 的原创配套课程
- `description`: 纸上设计自然公园并介绍动物、果树、颜色和位置；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade3-semester2-project2/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade3-semester2-project2/textbook.md`

#### `new-yilin-grade4-semester1-unit1`

- `name`: 四年级上册 Unit 1 - Our school subjects
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级上册 Unit 1 的原创配套课程
- `description`: 认识学校学科并交流喜欢、擅长和学习内容；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester1-unit1/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester1-unit1/textbook.md`

#### `new-yilin-grade4-semester1-unit2`

- `name`: 四年级上册 Unit 2 - My day
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级上册 Unit 2 的原创配套课程
- `description`: 把时间和一天的生活学习活动对应起来；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester1-unit2/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester1-unit2/textbook.md`

#### `new-yilin-grade4-semester1-unit3`

- `name`: 四年级上册 Unit 3 - My week
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级上册 Unit 3 的原创配套课程
- `description`: 认识一周七天并把活动安排到对应星期；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester1-unit3/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester1-unit3/textbook.md`

#### `new-yilin-grade4-semester1-unit4`

- `name`: 四年级上册 Unit 4 - I like sport
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级上册 Unit 4 的原创配套课程
- `description`: 交流运动喜好并在运动中相互鼓励；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester1-unit4/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester1-unit4/textbook.md`

#### `new-yilin-grade4-semester1-project1`

- `name`: 四年级上册 Project 1 - My weekly plan
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级上册 Project 1 的原创配套课程
- `description`: 整合日程、学科喜好和运动安排制作周计划；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester1-project1/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester1-project1/textbook.md`

#### `new-yilin-grade4-semester1-unit5`

- `name`: 四年级上册 Unit 5 - Different toys, same fun
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级上册 Unit 5 的原创配套课程
- `description`: 描述不同玩具的五官身体和带来的乐趣；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester1-unit5/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester1-unit5/textbook.md`

#### `new-yilin-grade4-semester1-unit6`

- `name`: 四年级上册 Unit 6 - Weather
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级上册 Unit 6 的原创配套课程
- `description`: 根据天气安排活动并准备雨天所需物品；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester1-unit6/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester1-unit6/textbook.md`

#### `new-yilin-grade4-semester1-unit7`

- `name`: 四年级上册 Unit 7 - Seasons
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级上册 Unit 7 的原创配套课程
- `description`: 介绍四季天气、活动与自己最喜欢的季节；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester1-unit7/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester1-unit7/textbook.md`

#### `new-yilin-grade4-semester1-unit8`

- `name`: 四年级上册 Unit 8 - What we wear
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级上册 Unit 8 的原创配套课程
- `description`: 介绍节日衣服并询问物品归属和穿戴理由；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester1-unit8/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester1-unit8/textbook.md`

#### `new-yilin-grade4-semester1-project2`

- `name`: 四年级上册 Project 2 - A puppet show
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级上册 Project 2 的原创配套课程
- `description`: 制作纸偶并综合外貌、季节和衣服进行展示表演；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester1-project2/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester1-project2/textbook.md`

#### `new-yilin-grade4-semester2-unit1`

- `name`: 四年级下册 Unit 1 - We're friends
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级下册 Unit 1 的原创配套课程
- `description`: 在班级联欢会准备与画画活动中互相帮助；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester2-unit1/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester2-unit1/textbook.md`

#### `new-yilin-grade4-semester2-unit2`

- `name`: 四年级下册 Unit 2 - Helping others at school
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级下册 Unit 2 的原创配套课程
- `description`: 帮助新同学认识校园设施与所在楼层；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester2-unit2/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester2-unit2/textbook.md`

#### `new-yilin-grade4-semester2-unit3`

- `name`: 四年级下册 Unit 3 - Road safety
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级下册 Unit 3 的原创配套课程
- `description`: 乘车出行与按顺序安全过马路；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester2-unit3/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester2-unit3/textbook.md`

#### `new-yilin-grade4-semester2-unit4`

- `name`: 四年级下册 Unit 4 - Caring about others
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级下册 Unit 4 的原创配套课程
- `description`: 关心家人和同学的状态并提供帮助；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester2-unit4/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester2-unit4/textbook.md`

#### `new-yilin-grade4-semester2-unit5`

- `name`: 四年级下册 Unit 5 - Eating out
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级下册 Unit 5 的原创配套课程
- `description`: 在新的餐馆场景中礼貌点餐、分享与打包；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester2-unit5/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester2-unit5/textbook.md`

#### `new-yilin-grade4-semester2-unit6`

- `name`: 四年级下册 Unit 6 - Jobs
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级下册 Unit 6 的原创配套课程
- `description`: 介绍家人的职业与工作对他人的帮助；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester2-unit6/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester2-unit6/textbook.md`

#### `new-yilin-grade4-semester2-unit7`

- `name`: 四年级下册 Unit 7 - Doing chores at home
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级下册 Unit 7 的原创配套课程
- `description`: 观察家务分工并制作家务时间表；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester2-unit7/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester2-unit7/textbook.md`

#### `new-yilin-grade4-semester2-unit8`

- `name`: 四年级下册 Unit 8 - In the kitchen
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级下册 Unit 8 的原创配套课程
- `description`: 在成人陪同的厨房场景里描述分工和菜肴准备；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester2-unit8/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester2-unit8/textbook.md`

#### `new-yilin-grade4-semester2-project1`

- `name`: 四年级下册 Project 1 - My school model
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级下册 Project 1 的原创配套课程
- `description`: 制作校园模型并综合介绍设施、道路安全与同伴互助；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester2-project1/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester2-project1/textbook.md`

#### `new-yilin-grade4-semester2-project2`

- `name`: 四年级下册 Project 2 - A good helper
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语四年级下册 Project 2 的原创配套课程
- `description`: 结合家人职业、家务能力与做菜分工介绍自己怎样帮忙；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade4-semester2-project2/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade4-semester2-project2/textbook.md`

#### `new-yilin-grade5-semester1-unit1`

- `name`: 五年级上册 Unit 1 - Good habits
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语五年级上册 Unit 1 的原创配套课程
- `description`: 用第三人称介绍日常习惯并制定习惯记录卡；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade5-semester1-unit1/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade5-semester1-unit1/textbook.md`

#### `new-yilin-grade5-semester1-unit2`

- `name`: 五年级上册 Unit 2 - I feel good
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语五年级上册 Unit 2 的原创配套课程
- `description`: 在演出准备中表达感受并给予具体支持；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade5-semester1-unit2/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade5-semester1-unit2/textbook.md`

#### `new-yilin-grade5-semester1-unit3`

- `name`: 五年级上册 Unit 3 - Hobbies
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语五年级上册 Unit 3 的原创配套课程
- `description`: 制作兴趣交流板，询问并介绍同伴的爱好；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade5-semester1-unit3/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade5-semester1-unit3/textbook.md`

#### `new-yilin-grade5-semester1-unit4`

- `name`: 五年级上册 Unit 4 - Safety first
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语五年级上册 Unit 4 的原创配套课程
- `description`: 为学校作品展布置安全规则并说明原因；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade5-semester1-unit4/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade5-semester1-unit4/textbook.md`

#### `new-yilin-grade5-semester1-project1`

- `name`: 五年级上册 Project 1 - A happy life poster
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语五年级上册 Project 1 的原创配套课程
- `description`: 把安全、好习惯、爱好和感受组织成幸福生活海报；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade5-semester1-project1/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade5-semester1-project1/textbook.md`

#### `new-yilin-grade5-semester1-unit5`

- `name`: 五年级上册 Unit 5 - At weekends
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语五年级上册 Unit 5 的原创配套课程
- `description`: 制作周末活动轮盘并用频率词交流安排；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade5-semester1-unit5/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade5-semester1-unit5/textbook.md`

#### `new-yilin-grade5-semester1-unit6`

- `name`: 五年级上册 Unit 6 - Getting along with others
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语五年级上册 Unit 6 的原创配套课程
- `description`: 解决共享手工材料的问题并提出友好建议；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade5-semester1-unit6/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade5-semester1-unit6/textbook.md`

#### `new-yilin-grade5-semester1-unit7`

- `name`: 五年级上册 Unit 7 - Shopping smart
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语五年级上册 Unit 7 的原创配套课程
- `description`: 为木偶演出列购物清单、询价并核算预算；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade5-semester1-unit7/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade5-semester1-unit7/textbook.md`

#### `new-yilin-grade5-semester1-unit8`

- `name`: 五年级上册 Unit 8 - We love festivals!
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语五年级上册 Unit 8 的原创配套课程
- `description`: 制作节日历卡并说明时间与庆祝活动；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade5-semester1-unit8/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade5-semester1-unit8/textbook.md`

#### `new-yilin-grade5-semester1-project2`

- `name`: 五年级上册 Project 2 - An invitation card
- `subject`: `english`
- `scope`: 译林2022课标修订版小学英语五年级上册 Project 2 的原创配套课程
- `description`: 规划节日前的班级聚会并制作邀请卡；依据2022课标修订版教材重点编写的原创配套练习。
- `manifest`: `英语/小学/新苏教译林版/grade5-semester1-project2/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade5-semester1-project2/textbook.md`

#### `new-yilin-grade6-semester1-unit1`

- `name`: 六年级上册 Unit 1 - Try your best
- `subject`: `english`
- `scope`: 新苏教译林版小学英语六年级上册 Unit 1
- `description`: 校园话剧与一般过去时表达的课程资源，配套拆句、对话、词族和句型迁移练习，附[课文阅读 · 插画有声读本及单元配套时文](英语/小学/新苏教译林版/grade6-semester1-unit1/assets/readalong/Try-your-best.html)。
- `manifest`: `英语/小学/新苏教译林版/grade6-semester1-unit1/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade6-semester1-unit1/textbook.md`

#### `new-yilin-grade6-semester1-unit2`

- `name`: 六年级上册 Unit 2 - Honesty
- `subject`: `english`
- `scope`: 新苏教译林版小学英语六年级上册 Unit 2
- `description`: 诚实主题与一般过去时的课程资源，附[课文阅读 · 插画有声读本与AI图片溯源时文](英语/小学/新苏教译林版/grade6-semester1-unit2/assets/readalong/Honesty.html)。
- `manifest`: `英语/小学/新苏教译林版/grade6-semester1-unit2/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade6-semester1-unit2/textbook.md`

#### `grade6-semester1-unit3`

- `name`: Unit 3 Great people
- `subject`: `english`
- `scope`: 新苏教译林版小学英语六年级上册 Unit 3
- `description`: 袁隆平与身边英雄主题，附[课文阅读 · 三篇插画有声读本](英语/小学/新苏教译林版/grade6-semester1-unit3/assets/readalong/Great-people.html)。已启用课文阅读、拆句练习、对话练习、词族进化和句型迁移。
- `manifest`: `英语/小学/新苏教译林版/grade6-semester1-unit3/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade6-semester1-unit3/textbook.md`

#### `grade6-semester1-unit4`

- `name`: Unit 4 Getting together
- `subject`: `english`
- `scope`: 新苏教译林版小学英语六年级上册 Unit 4
- `description`: 奶奶生日与重阳节主题，日期、序数词与过去时表达，附[课文阅读 · 三篇高清有声读本与AI关怀时文](英语/小学/新苏教译林版/grade6-semester1-unit4/assets/readalong/Getting-together.html)。已启用课文阅读、拆句练习、对话练习、词族进化和句型迁移。
- `manifest`: `英语/小学/新苏教译林版/grade6-semester1-unit4/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade6-semester1-unit4/textbook.md`

#### `grade6-semester1-unit5`

- `name`: Unit 5 Keeping our city clean
- `subject`: `english`
- `scope`: 新苏教译林版小学英语六年级上册 Unit 5
- `description`: 城市清洁与plogging环保主题，will计划表达与should建议；含[课文阅读 · 插画有声读本](英语/小学/新苏教译林版/grade6-semester1-unit5/assets/readalong/Keeping-our-city-clean.html)。已启用课文阅读、拆句练习、对话练习、词族进化和句型迁移。
- `manifest`: `英语/小学/新苏教译林版/grade6-semester1-unit5/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade6-semester1-unit5/textbook.md`

#### `grade6-semester1-unit6`

- `name`: 六年级上册 Unit 6 - Going green
- `subject`: `english`
- `scope`: 新苏教译林版小学英语六年级上册 Unit 6
- `description`: 绿色生活、地球日与地球一小时主题，will问句与环保计划，含[课文阅读 · 插画有声读本及自然观察时文](英语/小学/新苏教译林版/grade6-semester1-unit6/assets/readalong/Going-green.html)。
- `manifest`: `英语/小学/新苏教译林版/grade6-semester1-unit6/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade6-semester1-unit6/textbook.md`

#### `grade6-semester1-unit7`

- `name`: 六年级上册 Unit 7 - Old things, new life
- `subject`: `english`
- `scope`: 新苏教译林版小学英语六年级上册 Unit 7
- `description`: 旧物新生与回收利用主题，感叹句、一般过去时与旧物创意改造表达，含[课文阅读 · 插画有声读本及音乐节维修时文](英语/小学/新苏教译林版/grade6-semester1-unit7/assets/readalong/Old-things-new-life.html)。
- `manifest`: `英语/小学/新苏教译林版/grade6-semester1-unit7/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade6-semester1-unit7/textbook.md`

#### `grade6-semester1-unit8`

- `name`: 六年级上册 Unit 8 - Then and now
- `subject`: `english`
- `scope`: 新苏教译林版小学英语六年级上册 Unit 8
- `description`: 过去与现在主题，王兵采访家人，比较通信、出行、工作与购物变化，含[课文阅读 · 插画有声读本及铁路规划时文](英语/小学/新苏教译林版/grade6-semester1-unit8/assets/readalong/Then-and-now.html)。
- `manifest`: `英语/小学/新苏教译林版/grade6-semester1-unit8/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade6-semester1-unit8/textbook.md`

#### `grade6-semester1-project1`

- `name`: 六年级上册 Project 1 - A better me
- `subject`: `english`
- `scope`: 新苏教译林版小学英语六年级上册 Project 1
- `description`: 综合项目：品质举例、伟人信息卡、同伴交流与成长分享，含[课文阅读 · 原创任务导读有声读本及志愿者时文](英语/小学/新苏教译林版/grade6-semester1-project1/assets/readalong/A-better-me.html)。
- `manifest`: `英语/小学/新苏教译林版/grade6-semester1-project1/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade6-semester1-project1/textbook.md`

#### `grade6-semester1-project2`

- `name`: 六年级上册 Project 2 - A better home
- `subject`: `english`
- `scope`: 新苏教译林版小学英语六年级上册 Project 2
- `description`: 综合项目：城市清洁、绿色生活、旧物利用与共同家园演讲，含[课文阅读 · 原创任务导读有声读本及食物浪费时文](英语/小学/新苏教译林版/grade6-semester1-project2/assets/readalong/A-better-home.html)。
- `manifest`: `英语/小学/新苏教译林版/grade6-semester1-project2/manifest.json`
- `source`: `英语/小学/新苏教译林版/grade6-semester1-project2/textbook.md`

### 英语 / 小学 / 译林自然拼读

#### `phonics-stage1-short-vowels`

- `name`: 自然拼读 第一阶段 - 短元音 (CVC)
- `subject`: `english`
- `scope`: 译林自然拼读第一阶段：短元音与 CVC
- `description`: 短元音和 CVC 单词拼读的入门课程资源。
- `manifest`: `英语/小学/译林自然拼读/phonics-stage1-short-vowels/manifest.json`
- `source`: `英语/小学/译林自然拼读/phonics-stage1-short-vowels/textbook.md`

#### `phonics-stage2-consonant-digraphs`

- `name`: 自然拼读 第二阶段 - 辅音二合字母
- `subject`: `english`
- `scope`: 译林自然拼读第二阶段：辅音二合字母
- `description`: 辅音二合字母发音规律的课程资源。
- `manifest`: `英语/小学/译林自然拼读/phonics-stage2-consonant-digraphs/manifest.json`
- `source`: `英语/小学/译林自然拼读/phonics-stage2-consonant-digraphs/textbook.md`

#### `phonics-stage3-magic-e`

- `name`: 自然拼读 第三阶段 - Magic E
- `subject`: `english`
- `scope`: 译林自然拼读第三阶段：Magic E
- `description`: Magic E 长元音模式的课程资源。
- `manifest`: `英语/小学/译林自然拼读/phonics-stage3-magic-e/manifest.json`
- `source`: `英语/小学/译林自然拼读/phonics-stage3-magic-e/textbook.md`

#### `phonics-stage4-vowel-digraphs`

- `name`: 自然拼读 第四阶段 - 元音二合字母
- `subject`: `english`
- `scope`: 译林自然拼读第四阶段：元音二合字母
- `description`: 常见元音组合发音规律的课程资源。
- `manifest`: `英语/小学/译林自然拼读/phonics-stage4-vowel-digraphs/manifest.json`
- `source`: `英语/小学/译林自然拼读/phonics-stage4-vowel-digraphs/textbook.md`

#### `phonics-stage5-r-controlled`

- `name`: 自然拼读 第五阶段 - R控制元音
- `subject`: `english`
- `scope`: 译林自然拼读第五阶段：R 控制元音
- `description`: R 控制元音发音规律的课程资源。
- `manifest`: `英语/小学/译林自然拼读/phonics-stage5-r-controlled/manifest.json`
- `source`: `英语/小学/译林自然拼读/phonics-stage5-r-controlled/textbook.md`

#### `phonics-stage6-consonant-blends`

- `name`: 自然拼读 第六阶段 - 辅音丛
- `subject`: `english`
- `scope`: 译林自然拼读第六阶段：辅音丛
- `description`: 辅音丛组合与拼读规律的课程资源。
- `manifest`: `英语/小学/译林自然拼读/phonics-stage6-consonant-blends/manifest.json`
- `source`: `英语/小学/译林自然拼读/phonics-stage6-consonant-blends/textbook.md`

#### `phonics-stage7-other-vowels`

- `name`: 自然拼读 第七阶段 - 其他元音组合
- `subject`: `english`
- `scope`: 译林自然拼读第七阶段：其他元音组合
- `description`: 特殊元音组合发音规律的课程资源。
- `manifest`: `英语/小学/译林自然拼读/phonics-stage7-other-vowels/manifest.json`
- `source`: `英语/小学/译林自然拼读/phonics-stage7-other-vowels/textbook.md`

#### `phonics-stage8-double-consonants`

- `name`: 自然拼读 第八阶段 - 双辅音
- `subject`: `english`
- `scope`: 译林自然拼读第八阶段：双辅音拼写规律
- `description`: 双辅音拼写与识读规律的课程资源。
- `manifest`: `英语/小学/译林自然拼读/phonics-stage8-double-consonants/manifest.json`
- `source`: `英语/小学/译林自然拼读/phonics-stage8-double-consonants/textbook.md`

#### `phonics-stage9-tricky-words`

- `name`: 自然拼读 第九阶段 - 不规则词 (Sight Words)
- `subject`: `english`
- `scope`: 译林自然拼读第九阶段：不规则词
- `description`: 高频不规则词整体识读的课程资源。
- `manifest`: `英语/小学/译林自然拼读/phonics-stage9-tricky-words/manifest.json`
- `source`: `英语/小学/译林自然拼读/phonics-stage9-tricky-words/textbook.md`

### 英语 / 读本

#### `english-reader-grade4-ai-big-three-2026`

- `name`: 四年级科技读本：认识 AI 御三家
- `subject`: `english`
- `scope`: 小学英语四年级原创短句读本，连接 can 能力表达与四年级课程中的 Let's、Look at 配套表达
- `description`: 跟随老师认识 Anthropic、OpenAI 和 Google 及 Claude、ChatGPT、Gemini，用短句练习公司与小助手配对、看图提问和核对回答。
- `manifest`: `英语/读本/ai-big-three-grade4-2026/manifest.json`
- `source`: `英语/读本/ai-big-three-grade4-2026/reader.md`


#### `english-reader-grade6-dragons-of-westeros-2026`

- `name`: 六年级幻想文学读本：维斯特洛的龙①：瓦格哈尔与科拉克休
- `subject`: `english`
- `scope`: 小学英语六年级《龙之家族》前两季幻想文学导读第一集，四页聚焦瓦格哈尔与科拉克休的历史、战例和龙焰局限，连接一般过去时、叙事现在时及意群朗读
- `description`: 以《龙之家族》前两季为边界，介绍瓦格哈尔的征服时代背景、风暴与鸦栖堡战例，以及科拉克休的血虫特征、石阶列岛战历与龙焰受到岩洞限制的原因；四页绘本连接过去时、现在时与意群朗读。
- `manifest`: `英语/读本/dragons-of-westeros-2026/manifest.json`
- `source`: `英语/读本/dragons-of-westeros-2026/reader.md`

#### `english-reader-grade6-dragons-of-westeros-2-2026`

- `name`: 六年级幻想文学读本：维斯特洛的龙（下）
- `subject`: `english`
- `scope`: 小学英语六年级《龙之家族》前两季主要龙绘本读本下集，四页介绍6条龙，连接一般现在时、外形与颜色描述及意群朗读
- `description`: 认识《龙之家族》前两季的海烟、沃马克斯、月舞、阿拉克斯、特赛里恩、偷羊贼共6条龙，观察头颈、鳞片、角和翼膜，用短句学习外形与颜色描述。
- `manifest`: `英语/读本/dragons-of-westeros-2-2026/manifest.json`
- `source`: `英语/读本/dragons-of-westeros-2-2026/reader.md`

#### `english-reader-grade6-genie-snow-world-2026`

- `name`: 六年级科技读本：我说“下雪”，眼前的世界就变了？
- `subject`: `english`
- `scope`: 小学英语六年级原创科技读本，连接六上 Unit 8 科技与生活、can 能力说明、Unit 5 will 设计计划与意群朗读
- `description`: 从文字指令让虚拟晴天变成雪景的想象体验出发，介绍交互式世界模型的探索与声音能力、场景连贯性局限，再设计自己的世界，练习can能力说明、will计划与意群朗读。
- `manifest`: `英语/读本/genie-snow-world-2026/manifest.json`
- `source`: `英语/读本/genie-snow-world-2026/reader.md`

#### `english-reader-grade6-xi-gundam-dream-2026`

- `name`: 六年级科幻与梦想读本：柯西高达：有一天，重力留不住我的梦
- `subject`: `english`
- `scope`: 小学英语六年级原创科幻与梦想读本，连接六上 Unit 5 will 学习计划、Unit 8 科技主题与意群朗读
- `description`: 由柯西高达腾空引出孩子的飞行梦想，区分米诺夫斯基飞行系统的科幻设定与现实技术，梦中穿越云海后画下设计图，练习提问、梦想和学习计划表达。
- `manifest`: `英语/读本/xi-gundam-dream-2026/manifest.json`
- `source`: `英语/读本/xi-gundam-dream-2026/reader.md`

#### `english-reader-grade6-close-phone-play-music-2026`

- `name`: 六年级科技与设计读本：iPhone Duo 一折，App 还能这样玩？
- `subject`: `english`
- `scope`: 小学英语六年级原创科技与设计读本，连接六上 Unit 8 科技与生活主题、can 能力说明、操作顺序和意群朗读
- `description`: 从 iPhone Duo 新开售出发，体验 Deck-Man 合上播放、Toastie 虚拟烤三明治与 Fold Accordion 开合演奏，认识折叠动作怎样成为 App 的趣味操作。
- `manifest`: `英语/读本/close-phone-play-music-2026/manifest.json`
- `source`: `英语/读本/close-phone-play-music-2026/reader.md`

#### `english-reader-grade6-why-market-not-growing-2026`

- `name`: 六年级财经评论读本：为什么这个市场没有增长
- `subject`: `english`
- `scope`: 小学英语六年级原创财经评论读本，连接六上 Unit 1 过去时、Unit 8 一般现在时与意群朗读
- `description`: 从虚构市场下跌追问机构失责，揭示工具优势与追涨杀跌的反差，呼吁专业管理和落实为行动的投资者保护。
- `manifest`: `英语/读本/why-market-not-growing-2026/manifest.json`
- `source`: `英语/读本/why-market-not-growing-2026/reader.md`

#### `english-reader-grade6-zelda-humming-2026`

- `name`: 六年级游戏与科学读本：我哼一句，塞尔达里的林克就能回应？
- `subject`: `english`
- `scope`: 小学英语六年级原创游戏与科学读本，连接六上 Unit 8 科技主题、一般现在时、can 说明作用与意群朗读
- `description`: 从任天堂公布的哼唱旋律功能出发，认识麦克风、声音高低和旋律，理解林克回应的是游戏中已经学会的旋律。
- `manifest`: `英语/读本/zelda-humming-2026/manifest.json`
- `source`: `英语/读本/zelda-humming-2026/reader.md`

#### `english-reader-grade6-xiaomi-aero-2026`

- `name`: 六年级科技读本：风，能把赛车按在地上吗？
- `subject`: `english`
- `scope`: 小学英语六年级原创科技读本，连接六上 Unit 8 科技主题、一般现在时、can 说明作用与意群朗读
- `description`: 以小米 Vision GT 概念赛车和气流示意认识空气阻力与下压力，理解直道效率、弯道抓地力及气动设计的取舍。
- `manifest`: `英语/读本/xiaomi-aero-2026/manifest.json`
- `source`: `英语/读本/xiaomi-aero-2026/reader.md`

#### `english-reader-grade6-hoverair-aqua-2026`

- `name`: 六年级科技与生活读本：这架无人机，掉进海里也不怕？
- `subject`: `english`
- `scope`: 小学英语六年级原创科技与生活读本，连接六上 Unit 1 一般过去时、Unit 8 科技改变生活与意群朗读
- `description`: 从 HOVERAir AQUA 入选年度发明榜出发，跟随 Lin 和爸爸认识水上无人机的漂浮、防水、翻正、水面起飞与跟拍，分清不同能力及其使用条件。
- `manifest`: `英语/读本/hoverair-aqua-2026/manifest.json`
- `source`: `英语/读本/hoverair-aqua-2026/reader.md`

#### `english-reader-grade6-science-train-2026`

- `name`: 六年级新闻与科学读本：把实验室装进火车，下一站，科学！
- `subject`: `english`
- `scope`: 小学英语六年级原创新闻与科学读本，连接六上Unit 1过去时、Unit 5 will计划表达及Unit 8科技主题与意群朗读
- `description`: 从台湾科普环岛列车预告出发，跟随Lin和Ben想象水实验、振动台与太阳系模型车厢，学习比较、记录、重建复查，并把好问题带回家。
- `manifest`: `英语/读本/science-train-2026/manifest.json`
- `source`: `英语/读本/science-train-2026/reader.md`

#### `english-reader-grade6-ai-answer-my-thinking-2026`

- `name`: 六年级学习方法读本：AI 给了答案，可我真的会了吗？
- `subject`: `english`
- `scope`: 小学英语六年级原创学习故事，连接六上 Unit 1 过去时与坚持练习、Unit 8 科技主题和意群朗读
- `description`: Ben 在木条拼图中发现抄下答案不等于理解，学会向 AI 要提示、亲手验证共边规律，并通过新题解释自己的思路。
- `manifest`: `英语/读本/ai-answer-my-thinking-2026/manifest.json`
- `source`: `英语/读本/ai-answer-my-thinking-2026/reader.md`

#### `english-reader-grade6-supermoon-detectives-2026`

- `name`: 六年级天文读本：追月小队
- `subject`: `english`
- `scope`: 小学英语六年级原创天文读本，连接六上 Unit 1 过去时、Unit 5 will 计划表达与 Unit 8 意群朗读
- `description`: Mei 和 Bo 查阅超级月亮预告并准备观月，探索地月距离、深色岩石月海和低空月亮错觉，学习查日期、做计划与用同倍率照片比较观察。
- `manifest`: `英语/读本/supermoon-detectives-2026/manifest.json`
- `source`: `英语/读本/supermoon-detectives-2026/reader.md`

#### `english-reader-grade6-roadster-rocket-power-2026`

- `name`: 六年级科技读本：汽车也能用火箭推力？
- `subject`: `english`
- `scope`: 小学英语六年级原创科技读本，连接六上 Unit 1 过去时与 Unit 8 科技主题、一般现在时和意群朗读
- `description`: 从 Roadster 新闻出发，跟随 Lin 和李老师用教学模型理解高压气体、阀门与喷嘴产生的反向推力，以及传感器、目标比较和反复调整构成的反馈控制。
- `manifest`: `英语/读本/roadster-rocket-power-2026/manifest.json`
- `source`: `英语/读本/roadster-rocket-power-2026/reader.md`

#### `english-reader-grade6-roadster-cold-gas-2026`

- `name`: 六年级科技读本：Roadster 飞起来了！
- `subject`: `english`
- `scope`: 小学英语六年级原创科技读本，连接六上 Unit 1 过去时与 Unit 8 科技主题、一般现在时和意群朗读
- `description`: 围绕全新 Tesla Roadster 的离地、空中翻转与平稳落地演示，理解冷气喷流产生的推力，以及测量、比较和反复修正构成的姿态控制；区分车轮朝下与减缓下落。
- `manifest`: `英语/读本/roadster-cold-gas-2026/manifest.json`
- `source`: `英语/读本/roadster-cold-gas-2026/reader.md`

#### `english-reader-grade6-ac-dc-charging-2026`

- `name`: 六年级科学读本：快充桩为什么这么大？
- `subject`: `english`
- `scope`: 小学英语六年级原创科学读本，连接六上 Unit 6 用电生活词汇与绿色生活表达
- `description`: 跟随 Ben 和妈妈比较交流与直流充电，理解车内和车外转换、大功率设备与散热为何占空间，以及快充的功率优势和电池限制。
- `manifest`: `英语/读本/ac-dc-charging-2026/manifest.json`
- `source`: `英语/读本/ac-dc-charging-2026/reader.md`

#### `english-reader-grade6-ai-big-three-2026`

- `name`: 六年级科技读本：认识 AI 御三家
- `subject`: `english`
- `scope`: 小学英语六年级原创科技读本，连接六上 Unit 1 过去时、Unit 5 will 计划表达与 Unit 8 科技生活主题
- `description`: 在校园科技展认识 Anthropic、OpenAI 和 Google 及 Claude、ChatGPT、Codex、Gemini，区分公司、助手与模型，跟随老师练习提问、追问和核对回答。
- `manifest`: `英语/读本/ai-big-three-2026/manifest.json`
- `source`: `英语/读本/ai-big-three-2026/reader.md`

#### `english-reader-grade6-an-expensive-wow-2026`

- `name`: 六年级游戏主题读本：好贵的一声“哇”
- `subject`: `english`
- `scope`: 小学英语六年级原创游戏主题读本，迁移六上 Unit 5–6 的计划表达、save/waste 与行动顺序
- `description`: Sun Weibo与想象中的骇爪（麦晓雯）、威龙讨论游戏、作业和刀皮消费，分清真实需要与攀比冲动，学会珍惜父母的劳动和金钱、提升自己的本领。
- `manifest`: `英语/读本/an-expensive-wow-2026/manifest.json`
- `source`: `英语/读本/an-expensive-wow-2026/reader.md`

#### `english-reader-grade6-zero-dam-power-2026`

- `name`: 六年级游戏科学读本：零号大坝为什么能发电？
- `subject`: `english`
- `scope`: 小学英语六年级游戏与科学读本，连接六上 Unit 1 过去时和 Unit 6 水电与绿色生活词汇
- `description`: 从《三角洲行动》的零号大坝提出问题，跟随课堂模型认识水流、水轮机、转轴与发电机，区分水的路线和能量传递路线。
- `manifest`: `英语/读本/zero-dam-power-2026/manifest.json`
- `source`: `英语/读本/zero-dam-power-2026/reader.md`

#### `english-reader-grade6-switch-sports-resort-2026`

- `name`: 六年级游戏与科技读本：任天堂运动会，手柄知道我的动作？
- `subject`: `english`
- `scope`: 小学英语六年级原创游戏与科技读本，连接六上 Unit 1 过去时、尝试主题与 Unit 8 科技主题和意群朗读
- `description`: Lin 观看任天堂新运动游戏的宣传片并模仿动作，认识体感传感器与画面反馈的一般联系，比较鼠标操作与挥动手柄，继续探索真实运动。
- `manifest`: `英语/读本/switch-sports-resort-2026/manifest.json`
- `source`: `英语/读本/switch-sports-resort-2026/reader.md`

#### `english-reader-grade6-minecraft-avatar-four-elements-2026`

- `name`: 六年级游戏与动画读本：Minecraft：四种力量，一个难题
- `subject`: `english`
- `scope`: 小学英语六年级游戏与动画导读，连接六上 Unit 1 坚持练习与成长、Unit 8 一般现在时和意群朗读
- `description`: 从 Minecraft 的 Avatar Legends 附加包认识《降世神通》的安昂、四种御术与伙伴，讨论团队分工、成长和运用力量保护他人的责任。
- `manifest`: `英语/读本/minecraft-avatar-four-elements-2026/manifest.json`
- `source`: `英语/读本/minecraft-avatar-four-elements-2026/reader.md`

#### `english-reader-grade6-minecraft-forest-camp-2026`

- `name`: 六年级游戏读本：Minecraft：森林里的新营地
- `subject`: `english`
- `scope`: 小学英语六年级原创游戏读本，连接六上 Unit 1 过去时与 Unit 5 should 建议和 will 计划表达
- `description`: 借 Minecraft 森林更新的元素，讲述 Lin 和 Ben 探索旧营地、合作搭建并修好门口的故事，练习做计划、描述问题与检查改进。
- `manifest`: `英语/读本/minecraft-forest-camp-2026/manifest.json`
- `source`: `英语/读本/minecraft-forest-camp-2026/reader.md`

#### `english-reader-grade6-hello-codex-2026`

- `name`: 六年级主题读本：Hello, Codex! 和 Codex 一起做读本
- `subject`: `english`
- `scope`: 小学英语六年级原创科技读本，介绍 Codex 与清楚提需求、测试和改进作品的方法
- `description`: 通过老师演示制作班级网页读本的故事，认识 Codex 的编程辅助用途，练习说清目标、报告问题与检查结果，并迁移一般过去时和 will 计划表达。
- `manifest`: `英语/读本/hello-codex-2026/manifest.json`
- `source`: `英语/读本/hello-codex-2026/reader.md`

#### `english-reader-grade6-lins-first-game-2026`

- `name`: 六年级主题读本：Lin 的第一个小游戏
- `subject`: `english`
- `scope`: 小学英语六年级原创编程启蒙读本，连接六上 Unit 1 过去时与 Unit 5 will 计划表达
- `description`: 跟着 Lin 用图形积木制作小游戏，阅读按顺序执行、重复、测试与修正的故事，并完成纸上编程挑战。
- `manifest`: `英语/读本/lins-first-game-2026/manifest.json`
- `source`: `英语/读本/lins-first-game-2026/reader.md`

#### `english-reader-grade6-dinner-on-mars-2026`

- `name`: 六年级新闻读本：火星上的晚餐？
- `subject`: `english`
- `scope`: 小学英语六年级独立时事读本，连接六上 Unit 8《Then and now》的过去与现在表达
- `description`: 依据 NASA 2026 年 9 月火星餐食设计赛，阅读原创分级新闻，练习区分现在的事实与未来的设想，并联系六上 Unit 8 的过去与现在表达。
- `manifest`: `英语/读本/dinner-on-mars-2026/manifest.json`
- `source`: `英语/读本/dinner-on-mars-2026/reader.md`

#### `english-reader-grade6-national-day-wanping-2026`

- `name`: 六年级新闻读本：宛平城里的国庆戏曲
- `subject`: `english`
- `scope`: 小学英语六年级独立活动新闻读本，连接六上 Unit 4 日期、Unit 1 过去时与 Unit 5 will 计划表达
- `description`: 依据 2026 年 9 月宛平城戏曲嘉年华的开幕报道和国庆期间的活动安排，阅读原创分级新闻，练习区分已发生的巡游与尚未举行的演出。
- `manifest`: `英语/读本/national-day-wanping-2026/manifest.json`
- `source`: `英语/读本/national-day-wanping-2026/reader.md`

### 数学 / 小学 / 新苏教版

#### `new-sujiao-grade6-semester1-unit1-math`

- `name`: 六年级上册第一单元 - 小数乘法和除法（二）
- `subject`: `math`
- `scope`: 新苏教版小学数学六年级上册第一单元
- `description`: 小数乘法和除法及近似值计算的课程资源。
- `manifest`: `数学/小学/新苏教版/grade6-semester1-unit1/manifest.json`
- `source`: `数学/小学/新苏教版/grade6-semester1-unit1/textbook.md`

#### `new-sujiao-grade6-semester1-unit2-math`

- `name`: 六年级上册第二单元 - 混合运算与数量关系（三）
- `subject`: `math`
- `scope`: 新苏教版小学数学六年级上册第二单元
- `description`: 分数、小数混合运算、估算与分数实际问题的课程资源。
- `manifest`: `数学/小学/新苏教版/grade6-semester1-unit2/manifest.json`
- `source`: `数学/小学/新苏教版/grade6-semester1-unit2/textbook.md`

#### `new-sujiao-grade6-semester1-unit3-math`

- `name`: 六年级上册第三单元 - 数与运算的再认识
- `subject`: `math`
- `scope`: 新苏教版小学数学六年级上册第三单元
- `description`: 整数、分数、小数的计数单位与四则运算算理的课程资源。
- `manifest`: `数学/小学/新苏教版/grade6-semester1-unit3/manifest.json`
- `source`: `数学/小学/新苏教版/grade6-semester1-unit3/textbook.md`

#### `new-sujiao-grade6-semester1-unit4-math`

- `name`: 六年级上册第四单元 - 比和比例
- `subject`: `math`
- `scope`: 新苏教版小学数学六年级上册第四单元及随后单列的黄金比实践
- `description`: 比的意义与性质、按比分配、比例及黄金比的教材知识整理。
- `manifest`: `数学/小学/新苏教版/grade6-semester1-unit4/manifest.json`
- `source`: `数学/小学/新苏教版/grade6-semester1-unit4/textbook.md`

#### `new-sujiao-grade6-semester1-unit5-math`

- `name`: 六年级上册第五单元 - 圆
- `subject`: `math`
- `scope`: 新苏教版小学数学六年级上册第五单元及随后单列的体育实践
- `description`: 圆与扇形、圆的周长和面积、体育中的数学的教材知识整理。
- `manifest`: `数学/小学/新苏教版/grade6-semester1-unit5/manifest.json`
- `source`: `数学/小学/新苏教版/grade6-semester1-unit5/textbook.md`

#### `new-sujiao-grade6-semester1-unit6-math`

- `name`: 六年级上册第六单元 - 比例尺
- `subject`: `math`
- `scope`: 新苏教版小学数学六年级上册第六单元
- `description`: 比例尺的意义、图上距离和实际距离的教材知识整理。
- `manifest`: `数学/小学/新苏教版/grade6-semester1-unit6/manifest.json`
- `source`: `数学/小学/新苏教版/grade6-semester1-unit6/textbook.md`

#### `new-sujiao-grade6-semester1-unit7-math`

- `name`: 六年级上册第七单元 - 确定位置
- `subject`: `math`
- `scope`: 新苏教版小学数学六年级上册第七单元
- `description`: 数对及方向和距离确定位置的教材知识整理。
- `manifest`: `数学/小学/新苏教版/grade6-semester1-unit7/manifest.json`
- `source`: `数学/小学/新苏教版/grade6-semester1-unit7/textbook.md`

#### `new-sujiao-grade6-semester1-review-math`

- `name`: 六年级上册 - 期末复习与整册索引
- `subject`: `math`
- `scope`: 新苏教版小学数学六年级上册整册索引与期末复习
- `description`: 串联七个单元、四项综合实践及期末复习的教材知识整理。
- `manifest`: `数学/小学/新苏教版/grade6-semester1-review/manifest.json`
- `source`: `数学/小学/新苏教版/grade6-semester1-review/textbook.md`

### 语文 / 小学 / 统编版

#### `new-tongbian-grade6-semester1-unit1-chinese`

- `name`: 六年级上册第一单元 - 自然主题阅读与想象习作
- `subject`: `chinese`
- `scope`: 2026 年秋统编版小学语文六年级上册第一单元
- `description`: 自然主题阅读、联想与想象习作的课程资源。
- `manifest`: `语文/小学/统编版/grade6-semester1-unit1/manifest.json`
- `source`: `语文/小学/统编版/grade6-semester1-unit1/textbook.md`

<!-- weekly-scope-catalog:v1:end -->

## manifest 与教材原文的权威边界

- README 是 Scope 地图，不替代运行时数据库或 `manifest.json`。
- `manifest.json` 决定 resource ID、`name`、`subject` / `domain.key`、source 路径与 activities。
- `textbook.md` 决定教材事实与重点；目录只保留发现范围，不复制教材正文。
- README 中的候选资源仍须与当前 provider 的可执行资源求交集，才可用于实际 Todo。
- `.git/`、`.tmp/` 与顶层 `测试/` 不属于生产资源范围。

## 资源维护规则

- 新增生产资源时：新增 v2 manifest 与 source，补充本目录条目，并运行校验器。
- 删除生产资源时：同时删除其目录条目，并运行校验器。
- 移动、改名或调整生产资源的 ID、name、subject 或 source 时：同步更新 manifest、目录条目和引用路径，并运行校验器。
- 仅修改教材重点时：更新 `textbook.md`；不要把教材细节复制到本目录。

## 内容制作入口

- 英语课文课程：[英语课程内容规则](learn-english-course-content-rules.md)
- 抖音“每日一读”视频：[读本视频生成规则](douyin-readalong-generation-rules.md)，沿用已确认的手机杂志版式，规定内容保真、双封面、年级标签与发布检查。
- 新苏教译林版的教材重点、单元词汇、音标、释义及练习源统一维护在各课程的 `textbook.md`。六年级上册现有10个课程的同步练习已对齐当前教材文件，两个 Project 明确按原创任务导读生成；新增修订版配套课程分别标明官方教材事实和原创练习来源，具体活动以各课 manifest 为准。
- 译林自然拼读：[自然拼读规则](英语/小学/译林自然拼读/phonics-rules.md)
- 有声读本制作：[构建工具与发布文件说明](.scripts/readalong/README.md)。脚本、模板、分镜与时文编排、提示词、预览和校验档案集中在工具目录，不随课程资源发布；各课程内的读本入口文件名和相对路径保持不变。

## 测试资源

顶层 `测试/` 仅存放 fixture，用于测试与示例验证，不能被 Scope 选择，也不进入上述可规划资源目录。
