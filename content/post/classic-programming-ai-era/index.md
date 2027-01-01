---
title: "真·古法编程（上）：AI 时代的无敌风火轮"
description: "以“中国古拳法”串联软件工程的老门派与新门派：从少林 Google、武当 Thoughtworks 与 Martin Fowler，经一线工程通讯 The Pragmatic Engineer，讲到 Anthropic、OpenAI、Grok 团队接棒的同一套古拳法。"
summary: "大家嘲笑的“古法编程”像闪电五连鞭，真正的古法却是能上擂台的工程纪律。上篇沿门派、秘籍、大会、宗师四维梳理：从少林与武当到三大新晋门派接棒——变的是招式，不变的是古拳法。"
date: 2027-01-02T07:55:00+08:00
tags:
  - AI
  - 软件工程
  - Martin Fowler
  - 工程实践
  - Harness
author: 覃宇
draft: false
series:
  - AI Native 工程
---

{{< figure src="tldr-16x9.png" >}}

# 引子：被误解的“古法编程”

上一篇《一周时间，我把屎山变成了屎》发完后，我顺着琢磨了一件事：那一周我们清旧文档、统入仓规矩、收拢测试、搭四层构建，没一样是 AI 时代的新发明，全是软件工程攒了几十年的老办法。

可眼下只要一聊 AI 写代码，评论区十有八九就会冒出一个调侃词——“**古法编程**”。好像以前做的单元测试、持续集成、领域模型，在 AI 面前都成了过时的手艺活，可以进博物馆了。

大家嘴里调侃的那种“古法”，听起来更像马保国的“**闪电五连鞭**”——架势摆得挺吓人，真上了擂台全是花架子，一碰就倒。

{{< figure src="meme-mabaoguo-whip.gif" caption="大家以为的“古法编程”" class="medium" >}}

可我心里真正认定的“古法编程”，更像周星驰电影《破坏之王》里的“中国古拳法”：一开始鬼王达抱着捐款箱一本正经推销时，满嘴跑火车，听起来活脱脱像个江湖骗子，旁人十个里有九个将信将疑。

{{< figure src="movie-01-guquanfa.jpg" caption="图源：电影《破坏之王》（1994）" class="medium" >}}

早年做软件工程实践，还真有点这种味道。因为跑通规模化的案例太少，过去能把这套东西坚持做下来，说白了全靠**对工程卓越的信仰**——需要极强的定力和长期的投入。一旦业务压力压下来，团队往往最先放弃的就是工程纪律。我们听得最多的一句话大概就是：“这个技术债，我们以后再来还吧。”可往往说完之后，就再也没有以后了。

也正因为真正坚持下来的团队太少，国内一提工程实践，大家总觉得“虚”。

前 Thoughtworks 资深咨询师**熊节**在**《敏捷中国史话》**（人民邮电出版社，2020）里梳理过：早期不少团队学了站会、看板和流程仪式，底层的测试、重构、持续集成却一直没扎下去。结合我自己在一线跑了十年的体感，保守估计，**国内超过 90% 的团队其实从未正儿八经跑通过工程实践**。就连一向以重流程著称的**华为**，也曾在 2016 年 8 月 5 日由任正非签发总裁办电子邮件（电邮其他〔2016〕071 号）、2021 年 8 月 8 日又在心声社区时隔五年重发[《华为到该炸掉研发金字塔的时候了》](https://pc.nfnews.com/11830/5627542.html)，反思流程沉重、架构与一线割裂的问题。任正非转发时的按语流传很广：

> “在技术工作的客气是毒品，直面的批评、争论才是良药。”

没见过跑通规模化的“古法”，难免把它当成花架子。下面我就顺着**门派、秘籍、大会、宗师**四条江湖线索，挑些对我影响最深的重点聊聊（挂一漏万，更多是抛砖引玉）——看看老门派是怎么打下底子的，新门派又怎么在 AI 时代接着打同一套拳。

# 老门派江湖：我心目中的少林与武当

老门派江湖里，**我心目中**有两座泰山北斗。

一座是**少林 —— Google**。属于整体平均水平极高、个个都很能打，暗地里还藏着不少“扫地僧”的大派，代表整个行业的工程水位。除了像少林藏经阁一样长期公开的 [Google Testing Blog](https://testing.googleblog.com/) 和 [Google Developers Blog](https://developers.googleblog.com/)，最压箱底的是三本镇山秘籍：**《Google 软件测试之道》**、**[《SRE：Google 运维解密》](https://sre.google/sre-book/table-of-contents/)**（官方免费在线）和 **[《Google 软件工程》](https://abseil.io/resources/swe-book)**（官方免费在线）。

另一座是**武当 —— Thoughtworks 与 Martin Fowler**。走的是祖师压阵、门下高手林立的路子——颇有“张三丰 + 武当七侠”的气象。掌门 **Martin Fowler** 好比武当**张三丰**，他的 [martinfowler.com](https://martinfowler.com/) 就像一部工程治理总纲：**工程治理的每一个维度，几乎都能在里面找到高度抽象的方法指南。** 他和团队把重构、持续集成、微服务、演进式架构、契约测试整理进长文和 [Martin Fowler Bliki](https://martinfowler.com/bliki/)，把定义、适用前提和反模式拆得清清楚楚，20 多年没过时。

{{< figure src="01-martin-fowler-map.png" class="medium" >}}

祖师门下，“武当七侠”同样各擅胜场，走出了不少独当一面的高人与分支脉络：

- **Jez Humble**：原 Thoughtworks 首席咨询师，与 Dave Farley 合著《持续交付》，沿着持续交付一路做实证研究，影响力越来越大，后来与 Nicole Forsgren、Gene Kim 发展出了 **[DORA](https://dora.dev/capabilities/)**（2018 年并入 Google Cloud，也算少林与武当交汇）；
- **Paul Hammant**（[paulhammant.com](https://paulhammant.com/)）：十余年首席咨询师，建起主干开发秘籍站 [trunkbaseddevelopment.com](https://trunkbaseddevelopment.com/)，也是“抽象分支”提出者；
- **Kief Morris**（[kief.com](https://kief.com/)）：写出了《基础设施即代码》（*Infrastructure as Code*），如今也在持续推进 AI 工程循环框架；
- **Sam Newman**（[samnewman.io](https://samnewman.io/)）：著《微服务设计》（*Building Microservices*）与《单体到微服务》，是微服务架构与治理的代表人物；
- **Neal Ford**（[nealford.com](https://nealford.com/)）：合著《演进式架构》（*Building Evolutionary Architectures*）与《软件架构：架构模式、特征及实践指南》，把**架构适应度函数**推向主流。

20 多年前，我读到了 **Martin Fowler** 的**《重构》**，打那以后他就成了**我永远的 Role Model**（另外对我印象很深的还有 **Uncle Bob** 的**《敏捷软件开发：原则、模式与实践》**，中文版里那段保龄球计分程序的 TDD 演练当时一下子震撼到了我）；后来一有机会，我就争取加入了 **Thoughtworks**。按这套江湖辈分算，我也算**师出武当**——当然充其量只是**四代弟子**，离宗师境界还差得远，还有很大的努力空间。

{{< figure src="books-two-classics-20yr.jpg" caption="改变我职业生涯的两本书，至今还停留在书架最高的位置" class="medium" >}}

少林、武当之外，老门派江湖里还有一批功力扎实的**传统大门派**，各有各的招牌手艺：

- **[Meta](https://engineering.fb.com/)**：围绕超大规模 Monorepo 打造出确定性构建系统 **Buck / Buck2** 与版本控制 **Sapling**，并开源了 **React、GraphQL、PyTorch** 等基础设施级框架；
- **[Netflix](https://netflixtechblog.com/)**：把 **RxJava** 响应式框架推成 JVM 主流，用 **Chaos Monkey / Simian Army** 开创**混沌工程**，并以 **Hystrix、Eureka、Spinnaker** 一整套 Netflix OSS 撑起早期云原生微服务生态；
- **[Uber](https://www.uber.com/blog/engineering/)**：面对两千多个微服务的失控蔓延，提出 **DOMA（面向领域的微服务架构）** 按领域与分层收拢边界，并开源了分布式追踪 **Jaeger** 与容错工作流引擎 **Cadence**；
- **[Square](https://developer.squareup.com/blog/)**（现 Block）：早年凭 **OkHttp、Retrofit、LeakCanary、Moshi** 等高质量开源库，几乎定义了一代移动端与 JVM 工程师的默认工具箱；
- **[Stripe](https://stripe.dev/blog/topic/engineering)**：以**金融级 API 设计和按日期维护版本兼容**闻名（老接口能稳跑很多年不断），还开源了 Ruby 静态类型检查器 **Sorbet**。

## 武林秘籍、武林大会与武林泰斗

老门派的功底，一半压在厚厚的**武林秘籍**里。下面这张矩阵图挑了 12 部经典秘籍：第一组是 **Google 镇山三书**，外加前面提到从持续交付研究发展出 DORA 的实证代表作《加速》；第二组打通代码、重构、TDD 与架构底层；第三组是我觉得老门派交付里最关键的 **《持续集成》《持续交付》**、生产容错与 DevOps。

{{< figure src="02-books-12-matrix.png" class="medium" >}}

除了著书立传之外，传统的江湖里还有一批**开源秘籍**，让有信仰的工程师**人人有功练**：[Trunk Based Dev](https://trunkbaseddevelopment.com/) · [xUnit Patterns](http://xunitpatterns.com/) · [12-Factor](https://12factor.net/) · [Reactive Manifesto](https://www.reactivemanifesto.org/) · [SemVer](https://semver.org/) · [Conventional Commits](https://www.conventionalcommits.org/) 等——每一份都把一项工程手艺写透并免费公开。

秘籍之外，老门派**武林大会**对我影响也很直接。YouTube 上能免费追到很多经典演讲（比如 GOTO [@GOTO-](https://www.youtube.com/@GOTO-) 等），我自己最看重的是 **DDD Europe**（[dddeurope.com](https://dddeurope.com/) · [@ddd_eu](https://www.youtube.com/@ddd_eu)）。之前参加过几次 **DDD China**，也正借着 **DDD China 和 DDD Europe 联动**的机会，翻译了 **[《领域故事会》](https://book.douban.com/subject/36937772/)**（[*Domain Storytelling*](https://domainstorytelling.org/)，收录于[我的出版著作页](https://qinyu.dev/books/)）——方法轻巧，能帮架构师快速建模。

老门派里还有几位**武林泰斗**，至今仍在一线输出：

{{< figure src="03-masters-classic.png" class="medium" >}}

- **Uncle Bob**（[blog.cleancoder.com](https://blog.cleancoder.com/)）亲自开源了 Agent Skill [`unclebob/ub-mode`](https://github.com/unclebob/ub-mode)，把 TDD 和复杂度纪律直接写进 AI 规约。
- **DHH**（[world.hey.com/dhh](https://world.hey.com/dhh)）是我始终信赖技术品味的人——从 Ruby on Rails 到 [Omarchy](https://omarchy.org/)。**我选择 T3 Code，很大程度就是冲着他的技术品味**（Omarchy 内置了安装器）。
- **Mitchell Hashimoto**（[mitchellh.com](https://mitchellh.com/)，HashiCorp 联创、Ghostty 作者，2026 年在 [*My AI Adoption Journey*](https://mitchellh.com/writing/my-ai-adoption-journey) 中明确提出“Harness Engineering”）和 **Simon Willison**（[simonwillison.net](https://simonwillison.net/)，Django 联创）则示范了工程老兵怎么务实拆解 AI 工具与护栏。

# 新老交替：没有断代的江湖传承

进入 AI 时代，软件工程的江湖并没有断代，只是**知识载体换了一套**：老门派的精髓多写在厚厚的纸质秘籍里；新门派成书还很少，最前沿的一手干货大多散在工程博客、通讯、X、社区和大会里。

平时追一线大厂实践、看老门派和新门派到底怎么接上茬，我长期只花钱订了一份通讯：**Gergely Orosz** 的 **[The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/)**——也是**我唯一付费订阅的 Substack**。它同时干好了两件事：一边拆解欧美一线大厂的真实工程实践，一边持续深访软件研发领域的思想领袖。

翻一遍他的播客嘉宾名单就会发现，新老两代本来就在同一张桌上聊：**Martin Fowler、Kent Beck、DHH、Mitchell Hashimoto、Simon Willison** 这些老门派宗师，和 **Addy Osmani、Matt Pocock** 这些新门派代表，全都在他这里聊怎么用 AI 写工程；**Lauren Tan（poteto）** 也受邀登上 Pragmatic Engineer Summit，通讯里多次拆解。追久了就明白，新门派和老门派从来不是两拨人。

把老门派与新晋门派摆上同一张江湖地图，这份一脉相承的接力格局就更清楚了——泰山北斗与传统大门派之外，**Anthropic、OpenAI 与 Grok 团队**等正在前线接过接力棒：

{{< figure src="04-sects-map.png" class="medium" >}}

# 新晋江湖：换了擂台，还是同一套古拳法

在 AI 时代接过前线接力棒的**新晋三大门派**也很清晰：[Anthropic Engineering](https://www.anthropic.com/engineering) 持续输出 Agent、Context 与 Skills 一手指南；[OpenAI Engineering](https://openai.com/news/engineering/) 与 [OpenAI Harness Engineering](https://openai.com/index/harness-engineering/) 深拆大规模 Agent 软件工厂；**Grok 团队（xAI）**则以极高吞吐和硬核的确定性工程护栏出了名。

新晋门派的拳法里，我每天都在练习的主要有三套：

{{< figure src="05-masters-modern.png" class="medium" >}}

{{< figure src="06-conferences-map.png" class="medium" >}}

## 工程治理 → 前馈（Guides）与 Harness

**Martin Fowler** 自己也没停在老黄历里。他在 [martinfowler.com](https://martinfowler.com/) 主持的 [Exploring Gen AI](https://martinfowler.com/articles/exploring-gen-ai.html) 系列里，和 Thoughtworks 同事把 **Agent = Model + Harness** 这条公式推到了台前，把 AI 编码直接拉回了控制论。**Birgitta Böckeler**（[birgitta.info](https://birgitta.info/)，我在 Thoughtworks 时期曾和她邮件交流过）在 [Context Engineering](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html) 与 [Birgitta Harness Engineering](https://martinfowler.com/articles/harness-engineering.html) 里，把护栏拆成前馈（Guides）与反馈（Sensors）——**我受她关于前馈和各类 Harness 工程文章的影响很深**。配合前面提过的 **Kief Morris** 的 [Human on the Loop](https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html)，人站在环上改规约与校验，本质就是古法“规范 + 测试”的 Agent 版。

国内同样有从老门派一路走到 AI 一线、至今持续高产更新的武学大师——比如我前 Thoughtworks 同事 **Phodal（黄峰达）**（[phodal.com](https://www.phodal.com/)）。从早年开源的架构治理与适应度函数平台 **[ArchGuard](https://github.com/archguard/archguard)**，到近两年围绕多 Agent 协作与 Harness 护栏持续迭代的 **[AutoDev](https://github.com/phodal/auto-dev)**、**[Routa](https://github.com/phodal/routa)** 与 **[Entrix](https://github.com/phodal/entrix)**，也都是我做工程治理与 Harness 落地时常参考借鉴的框架。

## 代码规范与建模 → Context、Skill 与提示词

**Anthropic** 工程团队在 **AI Engineer Code Summit**（[@aiDotEngineer](https://www.youtube.com/@aiDotEngineer)）上分享了 **Skills 定义**（*Don't Build Agents, Build Skills Instead*）——把经验沉淀成可渐进披露、可版本化的文件夹。

另外两个人直接改了我每天的习惯：**Andrej Karpathy（卡帕西）**（[karpathy.ai](https://karpathy.ai/)）的**四条编码原则**我直接写进了全局提示词，他的 **LLM Wiki** 也成了我们在代码库里搭知识库的底子；**Matt Pocock**（[aihero.dev](https://www.aihero.dev/)）开源的 **`writing-for-agents`** 则是**我用得最勤的 Skill**——所有 Skill 总结和给 AI 的提示词几乎都拿它打磨。同系列里他还拆出了独立的 `domain-modeling` 与 `grilling` 等工程 Skill，各管一摊。

## CI/CD 与质量纪律 → 高吞吐软件工厂

在 **Code Summit** 上，曾任 Netflix、Meta React 核心团队的 **Lauren Tan（poteto）**（[no.lol](https://www.no.lol/)）讲了她如何靠确定性护栏、自动化 Lint 和运行时验证，撑起单月 **1,000+ 次提交/PR**；**Latent Space**（[@LatentSpacePod](https://www.youtube.com/@LatentSpacePod)）近期对 **Grok 团队**的整场深度访谈，也对我最近这一轮工程优化影响很大。

还有 **Addy Osmani**（[addyosmani.com](https://addyosmani.com/)，前 Google 工程负责人，著 *Leading Effective Engineering Teams* 与 *Beyond Vibe Coding*）和 **吴恩达**（[deeplearning.ai](https://www.deeplearning.ai/)，斯坦福与 Google Brain 奠基人，推广 Agentic Workflow）——**翻开履历看，没有一个人是靠 AI 横空出世的，个个在古法时代就攒了深厚的一线工程经验。**

# 写在最后：擂台招式变了，古拳法没变

把这一整篇老门派与新门派的线索合拢，浓缩在下面这张四维对照图里：

{{< figure src="07-old-vs-new-4dims.png" class="medium" >}}

回头看在 **Thoughtworks** 做咨询的那几年，每天在客户现场摸爬滚打，真正练出来的是**和客户沟通、快速理解需求并建模的能力**。非常感谢那段经历，感谢那些**一起并肩战斗过的 Thoughtworks 同僚——在过去那些孤单的日子里，大家为了同一份信仰互相取暖、咬牙坚持**；也**由衷感谢过去那些同样怀着信仰支持过我们、坚持和我们一同追求工程卓越的客户**。

盘完这一大圈，真谈不上懂多少高深门道——上面列出的宗师、门派、秘籍和大会都只是挑重点说，挂一漏万。只是这些年顺手攒了不少资料，没想到那些常年躺在 **RSS Feed、浏览器收藏夹和 Obsidian** 里吃灰的东西，到了 AI 时代终于派上了用场；也希望这篇盘点能提醒你，把平时存下来的好书、博客和笔记也一并翻出来用起来。

回到开篇《破坏之王》里的“中国古拳法”：当初鬼王达推销时人人当他是骗子，可真到了擂台决战那一刻，何金银正是靠着一招**“无敌风火轮”**赢下了断水流大师兄——原来从来不是花架子，而是真功夫。过去推广这些古拳法，更多靠一份信仰；现在有了 AI 加持，“**无敌风火轮**”终于在真实项目里转起来了，这份信仰也真正变成了看得见的信心：

- 过去嫌写单测费时，现在 **15 分钟内**就能跑出有效覆盖，**TDD** 真能做到 **90% 以上**；
- 过去总怕多人踩踏，现在真在**一条主干上开发**，出错先修主干再合发布分支；
- 过去发布离不开厚厚的部署指南，现在流水线打出的**制品直接就能部署上线**；
- 过去上下游总要互相干等，现在定好**契约**，消费方和生产方真能**彻底并行开发**……

{{< figure src="movie-02-victory.jpg" caption="图源：电影《破坏之王》（1994）" class="medium" >}}

{{< figure src="08-review-landscape.png" >}}

---

看到这里你可能会问：门派、秘籍、大会和宗师这么多，听着就让人头大，总不能像当年那样一本本硬啃、老老实实苦熬十年吧？别急——招式虽多，上手其实有捷径。下一篇，我们就来聊聊在 AI 时代，怎么靠几门最核心的“心法”，把这些古拳法快速装进每天的工作流里。

作者：**覃宇** · 遵循 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 协议分享。
