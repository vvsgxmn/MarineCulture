# 基于SpringBoot+Vue的海洋文化科普网站

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向海洋科普爱好者与科普运营方的数字化海洋文化科普平台，针对传统海洋科普资料分散、物种难以按海域栖息深度与保护级别检索、古代航海遗存缺乏数字档案、研学净滩报名核销难追溯及互动答题不足等痛点，将海洋生物图鉴、航海遗存档案、研学活动预约、知识闯关答题、交流论坛及AI科导助手整合于统一平台，构建“科普展陈—研学实践—闯关互动—运营监管”的科普闭环。

系统采用 Spring Boot + Vue 3 前后端分离架构，结合 JWT 拦截器实现公众用户与管理员双角色权限隔离；内置活动名额校验与核销凭证管理、题库抽题评分与荣誉称号评定、论坛点赞收藏评论及ECharts深度分层统计看板，适合作为毕业设计、课程设计与数字科普平台实践参考。

## 主要功能模块

- **统一认证与权限管理**：支持普通用户与管理员双角色注册登录，通过 JWT 无状态鉴权实现公众科普端与后台运营中台路由隔离，并支持用户启停与密码重置
- **深蓝科普首页展陈**：聚合海洋科普核心指标、精选生物图鉴、水下航海遗存与热门研学活动推荐，为公众提供沉浸式海洋文化数字科普导览门户
- **海洋生物图鉴库**：支持按生物分类、栖息深度层级、分布海域及保护级别多维度筛选物种档案，详情页完整呈现形态特征、生态习性及濒危保护等级说明
- **航海遗存与科普资讯**：建立古代航海历史遗存与水下文化数字档案，并配套海洋生态保护、科考前沿等科普文章发布与详情阅读功能，拓宽公众知识视野
- **研学净滩预约核销**：支持公众浏览科普研学与净滩公益活动排期并在线报名预约，系统自动扣减剩余名额并生成预约凭证，管理端可按排期进行审核核销
- **海洋知识闯关挑战**：支持从题库随机抽取海洋科普试题进行限时作答，提交后自动判分统计正确率并授予对应荣誉称号，同时在个人中心留存完整答题历史记录
- **海洋科普交流论坛**：支持用户发布科普图文帖、发表评论回复及进行点赞收藏互动，管理端可对论坛帖子进行内容审核、置顶或违规下架治理
- **AI海洋科导助手**：接入通义千问兼容接口提供全天候海洋知识问答与研学咨询服务，自动保存用户对话上下文，并在管理端支持全量 AI 问答日志审计
- **生物与活动档案管理**：管理员可在中台完成海洋生物图鉴、航海遗存、科普文章、研学活动排期及闯关试题库的增删改查、分类维护与图片附件上传
- **ECharts科普运营大屏**：可视化呈现海洋生物栖息深度分层、保护级别分布、活动预约趋势及闯关成绩分布等核心指标，辅助运营方掌握科普参与活跃度

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus + JWT + Hutool + Lombok
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/%E7%94%A8%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="用户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/%E6%B5%B7%E6%B4%8B%E7%94%9F%E7%89%A9%E5%9B%BE%E9%89%B4.png" alt="海洋生物图鉴" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/%E7%A0%94%E5%AD%A6%E6%B4%BB%E5%8A%A8.png" alt="研学活动" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/%E7%9F%A5%E8%AF%86%E9%97%AF%E5%85%B3.png" alt="知识闯关" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/%E7%AD%94%E9%A2%98%E5%8E%86%E5%8F%B2.png" alt="答题历史" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/AI%E5%8A%A9%E6%89%8B.png" alt="AI助手" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/%E7%AE%A1%E7%90%86%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="管理员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/%E7%94%9F%E7%89%A9%E6%A1%A3%E6%A1%88%E7%AE%A1%E7%90%86.png" alt="生物档案管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/%E6%B4%BB%E5%8A%A8%E6%8E%92%E6%9C%9F%E7%AE%A1%E7%90%86.png" alt="活动排期管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/marineculture/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
