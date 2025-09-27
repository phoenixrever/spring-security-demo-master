# 有空看看和我自己的几年前写的有无变化

# Spring Boot 3.x + Spring Security 6.x + JWT 权限认证系统

#### 介绍

基于 Spring Boot 3.x、Spring Security 6.x 和 JWT 实现的无状态认证与权限控制系统，支持 Token 自动续期、黑名单强退、方法级权限注解、统一 JSON 异常返回，适用于前后端分离项目的快速集成与扩展。
🔒 JWT 无状态认证
🔄 Token 自动续期

🛑 Token 黑名单机制（支持强制下线）

🎯 方法级权限控制（@PreAuthorize 注解）

🚫 统一异常处理 ➔ 统一 JSON 返回

🔗 支持 MyBatis + MySQL 用户管理

#### 软件架构

Spring Boot 3.x

Spring Security 6.x

JWT (io.jsonwebtoken:jjwt)

MyBatis-Plus / MyBatis

Redis（可选）

MySQL

#### 安装教程

1. 修改 application.yml ➔ 配置数据库 & Redis
2. 数据库初始化 ➔ 执行 schema.sql
3. 启动项目 ➔ mvn spring-boot:run
4. 登录接口 ➔ POST /auth/login ➔ 获取 JWT Token
5. 访问接口 ➔ 携带 Authorization: Bearer xxxxx

#### 使用说明

#### 参与贡献

1. Fork 本仓库
2. 新建 Feat_xxx 分支
3. 提交代码
4. 新建 Pull Request

#### 特技

1. 使用 Readme_XXX.md 来支持不同的语言，例如 Readme_en.md, Readme_zh.md
