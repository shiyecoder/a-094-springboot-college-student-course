# 基于SpringBoot+Vue的基于spring boot高校学生课程选择管理系统

**项目编号** `A-094`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-094，基于SpringBoot+Vue的基于spring boot高校学生课程选择管理系统」。具体材料以回复为准。

## 项目简介

本系统是一个面向高校的学生课程选择管理平台，采用 Spring Boot 作为后端框架，实现课程管理、选课管理、成绩管理等核心业务功能。系统支持管理员、教师、学生三种角色，满足高校日常教务管理中的选课需求。

为管理员提供课程、用户、角色、班级、菜单、成绩等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员**　系统最高权限，负责管理用户、课程、院系等基础数据。
- **教师**　发布课程、管理选课学生、录入成绩。
- **学生**　浏览课程、选课/退课、查看成绩与课表。

#### 核心功能

**模块2：系统管理模块（管理员）**

- **学生管理**　学生列表、新增/编辑/删除学生、按学号/姓名/班级搜索。
- **教师管理**　教师列表、新增/编辑/删除教师、按工号/姓名搜索。
- **院系管理**　院系的增删改查，学生和教师归属院系。
- **班级管理**　班级的增删改查，班级关联所属院系。

**系统亮点设计**

- **选课冲突智能检测**　上课时间段重叠算法，自动阻止冲突选课。
- **ECharts 数据可视化**　首页 Dashboard 看板，直观展示系统运营数据。
- **Excel 导出功能**　成绩表一键导出，体现系统实用性。
- **Swagger 接口文档**　自动生成 API 文档，体现工程开发规范。
- **AOP 操作日志**　基于 AOP 记录关键操作日志，体现技术深度。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　用户名（登录账号） / 密码（MD5加密） / 真实姓名 / 角色：ADMIN-管理员，TEACHER-教师，STUDENT-学生 / 头像路径 / 性别 / 手机号 / 邮箱。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 user、department、class_info）建立索引，12 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

**技术架构**

- **前端**　Vue.js + Element UI（前后端分离）。
- **权限控制**　Spring Security 或基于拦截器的简易权限方案。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/02.jpg)

[![演示视频 00:22](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/03.jpg)
[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/04.jpg)

[![注册页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/05.jpg)
[![系统界面6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/06.jpg)

[![系统界面7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/07.jpg)
[![系统界面7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/08.jpg)

[![登录页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/09.jpg)
[![用户管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-094/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-094」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
