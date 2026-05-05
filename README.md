# CapCut 表单系统 - 部署指南

简捷的表单数据收集系统，支持自定义字段、数据管理和导出。

## 🚀 一键部署到 Render (免费)

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy)

## 📋 手动部署步骤

### 1️⃣ 创建 GitHub 仓库
1. 登录 [GitHub](https://github.com)
2. 点击右上角 `+` → `New repository`
3. 填写仓库名（如 `capcut-form`），选择 **Public**
4. 点击 **Create repository**

### 2️⃣ 上传代码
1. 在仓库页面点击 **"uploading an existing file"** 链接
   - 或者直接访问：`https://github.com/你的用户名/仓库名/upload`
2. 将本项目 `capcut-form-server` 文件夹内的**所有内容**拖入上传：
   - `public/` 文件夹
   - `src/` 文件夹
   - `data/` 文件夹
   - `package.json`
   - `render.yaml`
   - `Procfile`
   - `README.md`
3. 点击 **Commit changes**

### 3️⃣ 部署到 Render
1. 访问 [render.com](https://render.com) 并登录（可用 GitHub 账号）
2. 点击 **Dashboard** → **New** → **Web Service**
3. 连接 GitHub 账号，选择刚创建的仓库
4. 配置：
   | 设置项 | 值 |
   |---|---|
   | Name | `capcut-form` |
   | Region | `Singapore` |
   | Branch | `main` |
   | Runtime | `Node` |
   | Build Command | `npm install` |
   | Start Command | `node src/index.js` |
   | Plan | `Free` |
5. 点击 **Create Web Service**
6. 等待部署完成（约1-2分钟）

### 4️⃣ 访问你的网站
部署成功后，Render 会提供一个 URL，例如：
```
https://capcut-form.onrender.com
```

## 🔐 默认管理员密码

- **密码**: `admin123`

进入后台方式：点击页面右下角 ⚙️ 图标，输入密码登录。

⚠️ **建议首次登录后立即修改密码！**

## 📁 项目结构

```
capcut-form-server/
├── public/
│   └── index.html          # 前端页面
├── src/
│   ├── index.js            # Express 服务入口
│   ├── db.js               # SQLite 数据库
│   └── routes/
│       ├── form.js         # 表单数据 API
│       └── config.js       # 配置管理 API
├── data/                   # 数据库文件（自动创建）
├── package.json
├── render.yaml             # Render 部署配置
└── README.md
```

## 🛠️ 本地开发

```bash
# 安装依赖
npm install

# 启动服务
npm start

# 访问 http://localhost:3000
```

## ⚠️ 注意事项

- **免费版限制**：Render 免费服务在 15 分钟无活动后会休眠，首次访问需等待几秒唤醒
- **数据持久化**：使用 Render Disks 保存 SQLite 数据库
- **备份**：定期在后台导出数据备份

## 📞 技术支持

如有问题，请检查 Render 部署日志获取详细错误信息。
