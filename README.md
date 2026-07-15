# 🎬 电影影评数据仓库离线分析系统

> **Movie Review Data Warehouse Offline Analysis System**

[Course](https://www.gdlgxy.edu.cn)
[Tech]()

---

## 📋 项目信息


| 项目       | 详情                               |
| -------- | -------------------------------- |
| **学校**   | 广东理工学院                           |
| **学院**   | 信息技术学院                           |
| **课程**   | 《数据仓库离线分析实践》                     |
| **班级**   | 23 本科计算机科学与技术大数据创新 1 班           |
| **任课教师** | 伦金龙                              |
| **学期**   | 2025—2026 学年第一学期（第 16—18 周）      |
| **完整报告** | `[docs/实验报告.doc](docs/实验报告.doc)` |


---

## 👥 团队成员


| 学号            | 姓名  |
| ------------- | --- |
| 2312402070114 | 陈俊宇 |
| 2312402070127 | 梁振谦 |
| 2312402070113 | 孙广诚 |
| 2312402070146 | 李小燕 |
| 2312402070147 | 李筱纯 |


---



## 📖 项目概述

随着影视行业数字化进程的加速，海量电影数据、用户评分数据及用户行为数据分散存储于不同系统，形成信息孤岛，导致行业难以精准挖掘用户偏好、分析电影市场热度及优化内容运营策略。

本项目构建了一套**从原始数据到商业洞察的端到端解决方案**：首先搭建以 **Hadoop + Hive** 为核心的大数据服务平台，随后构建四层数据仓库架构（ODS → DWD → DWS → ADS）对原始数据进行 ETL 处理，再通过 **Sqoop** 将分析结果同步至 MySQL，最后基于 **Spring Boot + Vue 3 + ECharts** 开发交互式可视化大屏。

**核心关键词**：数据仓库、电影影评、ETL、Hive、用户偏好、电影热度分析

---



## 🏗️ 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                   📊 用户大数据大屏                            │
│            Vue 3 + ECharts · Winnie Bear 蜂蜜主题             │
│                    http://localhost:5173                      │
└────────────────────────────┬────────────────────────────────┘
                             │ fetch() → REST API (JSON)
┌────────────────────────────▼────────────────────────────────┐
│                   ☕ 后端 API 服务                             │
│     Spring Boot 2.7.18 · Spring Web · JdbcTemplate           │
│     MovieController — 6 个 RESTful 接口                       │
│                    http://localhost:8080                      │
└────────────────────────────┬────────────────────────────────┘
                             │ JDBC
┌────────────────────────────▼────────────────────────────────┐
│                  🗄️ MySQL 应用数据库                          │
│    movie_ads 数据库 · 6 张 ADS 核心表                          │
│    （存储 Hive 聚合后的分析结果，支持低延迟查询）                   │
└────────────────────────────┬────────────────────────────────┘
                             │ Sqoop Export
┌────────────────────────────▼────────────────────────────────┐
│                 🏭 Hive 数据仓库 (HDFS)                        │
│  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐     │
│  │   ODS   │ → │   DWD   │ → │   DWS   │ → │   ADS   │     │
│  │ 原始数据 │   │ 明细数据 │   │ 汇总数据 │   │ 应用数据 │     │
│  │  3 张表  │   │  3 张表  │   │  6 张表  │   │  10 张表 │     │
│  └─────────┘   └─────────┘   └─────────┘   └─────────┘     │
│                                                              │
│         MapReduce 批处理 · YARN 资源调度                       │
│         Hadoop HDFS 分布式存储 · 伪分布式集群                   │
└─────────────────────────────────────────────────────────────┘
```



### 技术栈全景


| 层级     | 技术组件                           | 版本        | 作用                   |
| ------ | ------------------------------ | --------- | -------------------- |
| 虚拟化平台  | VMware Workstation             | 17.0      | 集群虚拟化部署              |
| 操作系统   | CentOS                         | 7.9       | 服务器运行环境              |
| 分布式存储  | Hadoop HDFS                    | 3.3.5     | 原始数据 + 中间结果持久化       |
| 资源调度   | Hadoop YARN                    | 3.3.5     | 集群 CPU/内存统一调度        |
| 数据仓库   | Apache Hive                    | 3.1.3     | SQL 化数据仓库管理          |
| 数据迁移   | Apache Sqoop                   | 1.4.7     | Hive ↔ MySQL 数据同步    |
| 应用数据库  | MySQL                          | 8.0+      | ADS 结果表存储（movie_ads） |
| 后端框架   | Spring Boot                    | 2.7.18    | RESTful API 服务       |
| 数据库连接  | Spring JDBC (JdbcTemplate)     | —         | MySQL 查询操作           |
| 前端框架   | Vue 3 + Vite                   | 3.x / 7.x | 大屏页面组件化开发            |
| 可视化库   | ECharts                        | 6.0       | 6 类交互式图表渲染           |
| CSS 框架 | Tailwind CSS                   | 4.1       | 页面样式辅助               |
| 开发工具   | IntelliJ IDEA / VS Code        | —         | Java / 前端开发 IDE      |
| 开发语言   | Java 21 / JavaScript ES Module | —         | 后端 / 前端编程语言          |


---



## 📊 数据仓库设计



### 分层架构

本项目采用经典的**四层数据仓库架构**，自下而上逐层加工：


| 层级      | 全称                       | 职责                          | 表数量 |
| ------- | ------------------------ | --------------------------- | --- |
| **ODS** | Operational Data Store   | 原始数据贴源层，保持数据原貌，仅做字段规范化      | 3   |
| **DWD** | Data Warehouse Detail    | 明细数据层，清洗去重、标准化、格式转换         | 3   |
| **DWS** | Data Warehouse Summary   | 服务数据汇总层，按主题轻度聚合，覆盖 80% 常用分析 | 6   |
| **ADS** | Application Data Service | 应用数据服务层，面向大屏展示的业务宽表         | 10  |




### 星型模型

```
                      ┌──────────────────┐
                      │   dim_movie      │
                      │  (电影维度表)      │
                      │  movieid (PK)    │
                      │  moviename       │
                      │  movie_type_main │
                      │  movie_type_...  │
                      └────────┬─────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         │                     │                     │
  ┌──────▼──────┐      ┌──────▼──────┐      ┌──────▼──────┐
  │  dim_user   │      │ fact_rating │      │  dim_time   │
  │ (用户维度表) │◄─────│  (评分事实表) │─────►│ (时间维度表) │
  │ userid (PK) │      │  userid (FK)│      │ stat_date   │
  │ age_bin     │      │  movieid(FK)│      │  year/month │
  │ occupation  │      │  rate       │      │  season     │
  │ gender_cn   │      │  times      │      │  is_weekend │
  └─────────────┘      └─────────────┘      └─────────────┘
```

维度建模以 **fact_rating（评分事实表）** 为核心，关联 **dim_movie（电影维度）**、**dim_user（用户维度）**、**dim_time（时间维度）** 三张维度表，支持高效的多维交叉分析。

### ADS 层核心表（前端大屏数据源）


| 表名                            | 用途                              | 对应图表           |
| ----------------------------- | ------------------------------- | -------------- |
| `ads_movie_top20_rating`      | 电影评分 TOP20，含电影名、平均评分、总评分次数、评分波动 | 🏆 柱状图         |
| `ads_movie_type_performance`  | 各电影类型的评分/播放量/活跃用户/偏好率           | 🥧 饼图 + 🫧 气泡图 |
| `ads_user_age_rating_density` | 各年龄段的平均评分、评分次数、用户数              | 👥 柱状图         |
| `ads_user_portrait_analysis`  | 年龄-性别-职业交叉画像，含偏好类型              | 🔗 桑基图         |
| `ads_user_behavior_analysis`  | 各年龄段对不同电影类型的观影频次                | 📈 折线图         |


---



## 🎯 大屏可视化

前端采用 **Winnie the Pooh（小熊维尼）蜂蜜主题** 设计风格，包含完整的蜂蜜滴落动画、摇摆蜂蜜罐、飞舞蜜蜂等 CSS 动画元素，以及响应式布局。

### 6 大核心图表


| #   | 图表名称          | 图表类型          | API 接口                        | 数据表                           |
| --- | ------------- | ------------- | ----------------------------- | ----------------------------- |
| 1   | 🏆 电影评分 TOP20 | 柱状图 (Bar)     | `/api/movie-top20`            | `ads_movie_top20_rating`      |
| 2   | 🥧 电影类型分布     | 饼图 (Pie)      | `/api/genre-distribution`     | `ads_movie_type_performance`  |
| 3   | 👥 用户年龄分布     | 柱状图 (Bar)     | `/api/user-age-distribution`  | `ads_user_age_rating_density` |
| 4   | 🔗 用户画像分析     | 桑基图 (Sankey)  | `/api/user-portrait-analysis` | `ads_user_portrait_analysis`  |
| 5   | 📈 用户观影行为     | 折线图 (Line)    | `/api/user-behavior-analysis` | `ads_user_behavior_analysis`  |
| 6   | 🫧 电影类型性能     | 气泡图 (Scatter) | `/api/movie-type-performance` | `ads_movie_type_performance`  |




### 交互特性

- **图表自适应**：通过 `window.resize` 事件监听实现图表跟随窗口大小自动缩放
- **丰富提示框**：鼠标悬浮显示电影名、评分、投票数等详细信息，采用蜂蜜色系风格
- **视觉增强**：柱状图含阴影 + 高光层、饼图扇区加圆角白边、气泡图采用半透明渐变防重叠
- **加载状态**：数据加载中显示"正在采集蜂蜜数据..."动画，加载失败显示友好错误提示
- **响应式布局**：三档断点（1400px / 1200px / 768px）自适应，移动端自动隐藏冗余装饰

---



## 🔄 ETL 全流程

```
┌──────────┐   LOAD DATA     ┌──────────┐   Hive SQL    ┌──────────┐
│ 源数据    │ ───────────────► │ ODS 层   │ ────────────► │ DWD 层   │
│ movies   │                 │ 3 张表    │  清洗/标准化   │ 3 张表    │
│ ratings  │                 │ ods_movie │              │ dwd_movie│
│ users    │                 │ ods_rating│              │ dwd_rating│
│ (CSV)    │                 │ ods_user  │              │ dwd_user │
└──────────┘                 └──────────┘              └────┬─────┘
                                                           │
                                                    Hive SQL
                                                   聚合/汇总
                                                           │
                                                           ▼
┌──────────┐   Sqoop Export  ┌──────────┐   Hive SQL    ┌──────────┐
│ MySQL    │ ◄─────────────── │ ADS 层   │ ◄──────────── │ DWS 层   │
│ movie_ads│                 │ 10 张表   │  面向大屏汇总  │ 6 张表    │
│ (6 张核心)│                 │           │              │ dws_date │
└────┬─────┘                 └──────────┘              │ dws_movie│
     │                                                  │ dws_user │
     │ JDBC (JdbcTemplate)                              │ ...      │
     ▼                                                  └──────────┘
┌──────────┐
│ Spring   │  RESTful API (JSON)
│ Boot     │ ───────────────────► Vue 3 + ECharts 大屏
└──────────┘
```

---



## 📁 项目结构

```
movie-review-data-warehouse/
├── README.md                                    # 📖 项目说明文档
├── .gitignore                                   # 🙈 Git 忽略规则
│
├── backend/                                     # ☕ Spring Boot 后端
│   ├── pom.xml                                  #   父 POM（Maven 多模块管理）
│   └── MovieAnalysisBackend-Core/
│       ├── pom.xml                              #   核心模块 POM
│       │                                       #   依赖：spring-boot-starter-web
│       │                                       #        spring-boot-starter-jdbc
│       │                                       #        mysql-connector-java
│       └── src/main/
│           ├── java/com/example/movieanalysisbackend/
│           │   ├── MovieAnalysisBackendApplication.java  # 🚀 启动类
│           │   ├── MovieController.java                 # 🌐 6 个 REST API
│           │   └── config/
│           │       └── CorsConfig.java                  # 🔓 跨域配置
│           └── resources/
│               └── application.properties               # ⚙️ 数据库连接
│
├── frontend/                                    # 🎨 Vue 3 前端
│   ├── index.html                               #   HTML 入口
│   ├── package.json                             #   依赖配置
│   ├── vite.config.js                           #   Vite + API 代理
│   ├── tailwind.config.js                       #   Tailwind CSS
│   ├── postcss.config.js                        #   PostCSS
│   ├── public/vite.svg                          #   网站图标
│   └── src/
│       ├── main.js                              #   Vue 应用入口
│       ├── assets/vue.svg                       #   静态资源
│       └── view/WinnieDashBoard/
│           ├── index.vue                        #   🐻 主仪表盘组件
│           ├── chartconfig.js                   #   📊 6 大图表 ECharts 配置
│           └── style.css                        #   🍯 蜂蜜主题样式 + 动画
│
└── docs/
    └── 实验报告.doc                              # 📝 完整课程设计报告（143+ 页）
```

---



## 🚀 快速开始



### 环境要求


| 组件      | 版本要求              | 用途                |
| ------- | ----------------- | ----------------- |
| JDK     | 21+ (集群: JDK 1.8) | 后端编译与大数据组件运行      |
| Maven   | 3.8+              | 后端项目构建            |
| Node.js | 18+               | 前端开发与构建           |
| MySQL   | 8.0+              | 应用数据库 + Hive 元数据库 |
| Hadoop  | 3.3.5             | 分布式存储与计算          |
| Hive    | 3.1.3             | 数据仓库              |
| Sqoop   | 1.4.7             | 数据迁移              |
| CentOS  | 7.9               | 集群服务器操作系统         |




### 第 1 步：大数据集群搭建

在 VMware 上部署 CentOS 7.9 虚拟机（4 核 CPU / 16GB 内存 / 60GB 硬盘），以伪分布式模式安装：

```bash
# 安装 JDK 1.8
# 配置 Hadoop 3.3.5（HDFS + YARN）
# 配置 Hive 3.1.3（MetaStore 使用 MySQL）
# 配置 Sqoop 1.4.7
# 启动集群并验证
start-dfs.sh && start-yarn.sh
hive --service metastore &
```



### 第 2 步：数据仓库构建

```sql
-- 使用 Hive 创建各层数据表并执行 ETL
-- 详细建表与 ETL 脚本见实验报告第 4 章

-- ODS 层：导入原始数据
LOAD DATA LOCAL INPATH '/data/movies.csv' INTO TABLE ods_movie_raw;
LOAD DATA LOCAL INPATH '/data/ratings.csv' INTO TABLE ods_rating_raw;
LOAD DATA LOCAL INPATH '/data/users.csv' INTO TABLE ods_user_raw;

-- DWD → DWS → ADS 各层通过 Hive SQL 逐层加工
-- 详见报告中的完整 ETL 脚本
```



### 第 3 步：数据导出

```bash
# 将 ADS 层结果表导出至 MySQL
sqoop export \
  --connect jdbc:mysql://192.168.80.101:3306/movie_ads \
  --username movie_ads_user \
  --table ads_movie_top20_rating \
  --export-dir /user/hive/warehouse/movie_ads.db/ads_movie_top20_rating \
  ...
```



### 第 4 步：后端启动

```bash
cd backend/MovieAnalysisBackend-Core

# 修改 application.properties 中的数据库连接信息
vim src/main/resources/application.properties

# 编译打包
mvn clean package

# 启动服务
java -jar target/MovieAnalysisBackend-Core-1.0-SNAPSHOT.jar
```

后端启动后将打印实际加载的数据库配置，确认连接正确。默认 `http://localhost:8080`

### 第 5 步：前端启动

```bash
cd frontend

npm install        # 安装依赖
npm run dev        # 启动开发服务器
```

前端默认 `http://localhost:5173`，开发环境下通过 Vite 代理转发 `/api` 请求。

### API 接口一览


| 方法  | 路径                            | 查询表                           | 说明                               |
| --- | ----------------------------- | ----------------------------- | -------------------------------- |
| GET | `/api/movie-top20`            | `ads_movie_top20_rating`      | 按平均评分降序返回 TOP20                  |
| GET | `/api/genre-distribution`     | `ads_movie_type_performance`  | 按电影数量降序返回类型分布                    |
| GET | `/api/user-age-distribution`  | `ads_user_age_rating_density` | 按 age_bin 排序返回年龄段数据              |
| GET | `/api/user-portrait-analysis` | `ads_user_portrait_analysis`  | 年龄-性别-职业三维交叉画像                   |
| GET | `/api/user-behavior-analysis` | `ads_user_behavior_analysis`  | 过滤 Action/Comedy/Drama/Adventure |
| GET | `/api/movie-type-performance` | `ads_movie_type_performance`  | 过滤 total_view_num > 0 的类型        |


---



## ✅ 系统性能指标


| 指标              | 目标值            |
| --------------- | -------------- |
| API 响应时间        | ≤ 500ms ~ 1.5s |
| 图表渲染时间          | ≤ 1 ~ 2s       |
| 并发用户支持          | ≥ 100          |
| 数据吞吐            | ≥ 500 查询/分钟    |
| MySQL 单表查询      | ≤ 300ms        |
| ETL 处理（1000 万条） | ≤ 10 分钟        |
| 集群资源利用率         | 60% ~ 80%      |


---



## ⚠️ 注意事项

1. **数据库安全**：`application.properties` 中的数据库用户名和密码为课程演示环境配置，生产环境务必通过环境变量或配置中心管理
2. **跨域白名单**：`CorsConfig.java` 中仅允许 `localhost:5173`，部署时需修改
3. **Vite 代理**：`vite.config.js` 中配置的开发代理仅适用于本地开发，生产环境请使用 Nginx 反向代理
4. **节点故障恢复**：Hadoop 集群具备高容错性，单节点故障不影响整体 ETL 进度，通过数据冗余自动恢复
5. **MySQL 索引优化**：建议在 `movie_type_main`、`user_age_segment` 等高频查询字段上建立索引

---



## 📝 实验报告

完整的课程设计报告见 `[docs/实验报告.doc](docs/实验报告.doc)`（5.5MB，143+ 页），包含以下完整内容：


| 章节    | 内容                                          |
| ----- | ------------------------------------------- |
| 第 1 章 | 项目概述 — 课题分析、课题要求、理论基础、预期结果                  |
| 第 2 章 | 项目需求分析 — 背景目标、集群需求、数据仓库需求、大屏需求、性能需求、技术需求    |
| 第 3 章 | 项目开发设计 — 系统架构、技术选型、集群/仓库/数据库/大屏模块详细设计       |
| 第 4 章 | 项目开发实施 — 环境搭建、Hive 建表与 ETL、MySQL 建表、前后端代码实施 |
| 第 5 章 | 项目测试实施 — 大屏功能测试、数据库功能测试、数据仓库功能测试            |
| 结论    | 心得与体会、参考文献、致谢                               |


---



## 📄 许可证

本项目为 **广东理工学院** 课程设计作品，仅用于课程学习与学术研究目的。

---

**🐻 Winnie Bear 电影数据可视化平台**  
*用蜂蜜般的甜蜜数据，探索电影世界的奇妙旅程 🍯*