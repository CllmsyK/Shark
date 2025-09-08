# Shark
Shark-空间聚合测绘平台，是一个功能强大的网络空间聚合测绘平台，专为安全研究人员、渗透测试工程师和网络管理员设计。通过整合多个主流网络空间搜索引擎（FOFA、Quake、Hunter、00Zone等），提供统一的查询接口和智能语法转换，为用户提供全面、精确的网络资产发现和分析能力。

![Shark Logo](https://img.shields.io/badge/Shark-网络空间聚合测绘-blue?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMzIiIGhlaWdodD0iMjAiIHZpZXdCb3g9IjAgMCAzMiAyMCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHJlY3QgeD0iMCIgeT0iNCIgd2lkdGg9IjI2IiBoZWlnaHQ9IjQiIGZpbGw9IiM1OGE2ZmYiLz4KPHJlY3QgeD0iMiIgeT0iOCIgd2lkdGg9IjI2IiBoZWlnaHQ9IjQiIGZpbGw9IiM1OGE2ZmYiLz4KPHJlY3QgeD0iOCIgeT0iMCIgd2lkdGg9IjIiIGhlaWdodD0iNCIgZmlsbD0iIzU4YTZmZiIvPgo8L3N2Zz4K)

**一站式网络空间资产搜索与发现平台**

[![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat&logo=go)](https://golang.org)
[![Vue.js](https://img.shields.io/badge/Vue.js-3.0+-4FC08D?style=flat&logo=vue.js)](https://vuejs.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-支持-blue?style=flat&logo=docker)](docker-compose.yml)

</div>

## 📖 项目简介

**Shark** 是一个功能强大的网络空间聚合测绘平台，专为安全研究人员、渗透测试工程师和网络管理员设计。通过整合多个主流网络空间搜索引擎（FOFA、Quake、Hunter、00Zone等），提供统一的查询接口和智能语法转换，为用户提供全面、精确的网络资产发现和分析能力。

### 🎯 核心特性

- **🔍 多引擎聚合** - 整合 FOFA、Quake、Hunter、00Zone、微信小程序等主流搜索引擎
- **🔄 智能语法转换** - 自动转换查询语法，支持50+字段映射和复杂操作符
- **⚡ 高性能搜索** - 毫秒级响应，支持复杂查询语法和高级操作符
- **📊 智能统计** - 实时统计分析，支持25亿+数据的完整分页
- **💾 智能缓存** - 前端缓存机制和搜索历史记录功能
- **🔐 用户认证** - JWT认证系统，支持用户登录和权限管理
- **📱 响应式设计** - 完美适配桌面端和移动端，现代化UI界面
- **🕐 搜索历史** - 完整的搜索历史记录管理功能，支持导入导出
- **🛡️ 安全优先** - 专注于防御性安全研究，Docker容器化部署

## 部分截图

- 首页 
<img width="1392" height="865" alt="1" src="https://github.com/user-attachments/assets/1fb4e17d-c725-413b-b858-f839fe252094" />

- 帮助
<img width="1394" height="869" alt="2" src="https://github.com/user-attachments/assets/90e9c7af-110e-4e52-804b-fff41c6a3170" />

- 关于
<img width="1393" height="874" alt="3" src="https://github.com/user-attachments/assets/86c4b2f4-7a24-40bd-950a-87a55e53bc14" />

- 登录
<img width="1402" height="864" alt="4" src="https://github.com/user-attachments/assets/669f97d4-eeb7-4ec1-92bc-a76da525db38" />

### 🚀 v1.0 便携版 - redteam便捷版（2025/8/11）

#### ✅ 便携版功能实现

- **🔍 多引擎支持**：FOFA、360测绘、Hunter、00Zone 四大主流搜索引擎完整集成
- **🔐 JWT多用户认证**：完整的用户注册、登录、认证体系
- **📁 目录结构优化**：规范化的项目结构，web模板分离
- **🔒 安全加密传输**：登录注册数据加密传输，安全漏洞修复
- **🎨 前端界面优化**：现代化UI设计，用户体验提升
- **👤 用户主页功能**：个人仪表盘和用户管理界面


## 🔒 安全说明

### ⚠️ 免责声明

**Shark 专注于防御性安全研究**，请确保您的使用符合以下原则：

- ✅ **合法合规** - 仅用于授权的安全测试和研究
- ✅ **防御导向** - 用于发现和修复安全漏洞
- ✅ **教育目的** - 用于安全知识学习和培训
- ❌ **禁止恶意使用** - 不得用于未授权的攻击行为
- ❌ **禁止商业滥用** - 不得用于非法商业活动

### 🛡️ 使用建议

1. **权限控制** - 在生产环境中部署时，请配置适当的访问控制
2. **数据保护** - 注意保护搜索结果中的敏感信息
3. **合规使用** - 遵守相关法律法规和网络安全规范
4. **定期更新** - 保持系统和依赖的及时更新








