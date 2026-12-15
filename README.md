# 基于SpringBoot+Vue的高中教学效果评价系统设计与实现

**项目编号** `A-210`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-210，基于SpringBoot+Vue的高中教学效果评价系统设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个面向高中教学场景的教学效果评价系统，采用B/S架构，前后端分离。

支持学生评教、教师自评、同行互评、管理员数据分析和评价结果可视化等功能。

通过信息化手段规范高中教学评价流程，提升评价数据的准确性与分析效率。

为管理员提供统计、用户、角色、课程、记录、公告等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- 为角色分配菜单权限（树形多选）。
- 菜单根据角色权限动态获取。

#### 核心功能

**登录模块**

支持学生、教师、管理员通过账号密码登录系统。根据角色权限展示对应功能菜单（动态菜单）。登录页面样式需优化，美观大方。

支持学生和教师自主注册账号。

**个人信息管理**

修改个人信息（姓名、手机号、邮箱等）。上传头像（使用图片上传组件，非URL）。上传完头像后右上角同步显示新头像。

**用户管理**

- **学生管理**　增删改查学生信息，支持分页、搜索（按姓名、学号、班级）。
- **教师管理**　增删改查教师信息，支持分页、搜索（按姓名、工号、学科）。
- **管理员管理**　增删改查管理员信息，支持分页、搜索。

**菜单管理**

- 支持树形结构展示（父菜单-子菜单）。
- **菜单字段**　菜单名称、路径、图标、排序、父菜单、状态。
- 在菜单管理和分配菜单界面中隐藏"菜单管理"选项。

- **班级字段**　班级名称、年级、班主任、学生人数。

- **学科字段**　学科名称、学科编码、描述。

**课程管理**

- **课程字段**　课程名称、所属学科、授课教师、授课班级、学期、课时。
- 支持分页、搜索（按课程名称、学科、教师）。

- **指标字段**　指标名称、指标分类（教学态度/教学内容/教学方法/课堂互动/作业批改）、权重、描述、状态。

**评价结果管理**

查看所有评价记录，支持分页。按教师、课程、班级、评价类型筛选。

- **公告字段**　标题、内容、发布时间、状态（已发布/草稿）。

针对自身教学情况进行自我评价。

**同行互评**

查看可评价的同行教师列表（同年级或同学科）。基于客观指标对其他教师的教学进行评价。

查看自身被评价的汇总结果。

查看课程关联的班级和学生信息。

**学生评教**

查看需要评教的课程与教师列表。基于预设评价指标（教学态度、课堂互动等）提交评分。

- **展示列**　菜单名称 / 父菜单ID / 路由路径 / 组件路径 / 菜单图标 / 排序 / 状态：0-禁用 1-启用 / 创建时间。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 sys_role、sys_menu、sys_role_menu）建立索引，14 张表带显式索引定义。

#### 业务流程与规则

**评价流程管理**

- **任务字段**　任务名称、评价类型（学生评教/教师自评/同行互评）、开始时间、截止时间、状态（未开始/进行中/已结束）、描述。
- 控制评教周期，开启或关闭评价功能。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/02.jpg)

[![演示视频 01:30](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-210/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-210」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
