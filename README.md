# CapCut 表单系统 - 部署指南

## 功能特点

- ✅ 表单自定义（添加/删除/修改字段）
- ✅ 支持多种字段类型（文本、数字、日期、下拉选择、链接）
- ✅ TikTok 链接自动验证
- ✅ 数据集中存储（SQLite 数据库）
- ✅ 管理后台（数据查看、编辑、删除、导出）
- ✅ 数据备份与恢复
- ✅ 紫色渐变精美界面

---

## 部署方案

### 方案一：Render.com 免费部署（推荐）

**1. 准备 GitHub 仓库**
```bash
cd capcut-form-server
git init
git add .
git commit -m "Initial commit"
```
将代码推送到 GitHub 仓库。

**2. 在 Render 上部署**

1. 访问 [render.com](https://render.com) 并登录
2. 点击 **New +** → **Web Service**
3. 连接你的 GitHub 仓库
4. 配置如下：
   - **Name**: `capcut-form`（或其他名称）
   - **Region**: Singapore（靠近中国大陆）
   - **Branch**: `main`
   - **Root Directory**: （留空）
   - **Runtime**: `Node**
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`

5. 点击 **Create Web Service**

**3. 配置环境变量**

在 Render 控制台 → 你的服务 → **Environment** 中添加：

| Key | Value | 说明 |
|-----|-------|------|
| `PORT` | `10000` | Render 分配的端口 |
| `DB_PATH` | `/var/data/form.db` | 数据库存储路径 |

**重要**：创建 `/var/data` 持久化目录：
- 在 Render 控制台 → **Disks** → **Create a persistent disk**
- **Name**: `form-data`
- **Mount Path**: `/var/data`

**4. 完成部署**

等待构建完成后，访问 `https://你的服务名称.onrender.com`

---

### 方案二：本地运行

```bash
cd capcut-form-server
npm install
npm start
```

访问 `http://localhost:3000`

---

### 方案三：Docker 部署

创建 `Dockerfile`：
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN mkdir -p /data
ENV DB_PATH=/data/form.db
EXPOSE 3000
CMD ["npm", "start"]
```

构建运行：
```bash
docker build -t capcut-form .
docker run -d -p 3000:3000 -v ./data:/data capcut-form
```

---

### 方案四：宝塔面板 / 宝塔 Linux

1. 安装 Node.js 管理器
2. 创建 Node 项目，选择目录
3. 上传代码，修改 `package.json`
4. 使用 npm install 安装依赖
5. 设置启动命令为 `node src/index.js`
6. 添加反向代理到 3000 端口

---

## 初始配置

部署完成后：

1. **访问网站**：打开你的网站 URL
2. **进入后台**：点击右下角设置图标，输入默认密码：`admin123`
3. **修改密码**：在「通用设置」中修改管理员密码
4. **自定义表单**：在「表单设计」中添加/修改字段

---

## 数据存储

- **SQLite 数据库**：轻量级，无需额外数据库服务
- **数据文件位置**：`/data/form.db`（Render 持久化磁盘）
- **备份导出**：在管理后台「通用设置」中导出 JSON 备份

---

## API 接口

| 方法 | 路径 | 说明 |
|-----|------|------|
| GET | `/api/config` | 获取配置和字段 |
| PUT | `/api/config` | 更新配置和字段 |
| POST | `/api/config/verify` | 验证管理员密码 |
| PUT | `/api/config/password` | 修改密码 |
| DELETE | `/api/config/data` | 清空数据 |
| GET | `/api/form/submissions` | 获取所有提交记录 |
| POST | `/api/form/submit` | 提交新数据 |
| PUT | `/api/form/submissions/:id` | 更新记录 |
| DELETE | `/api/form/submissions/:id` | 删除单条记录 |
| POST | `/api/form/submissions/batch-delete` | 批量删除 |
| GET | `/api/form/export` | 导出全部数据 |

---

## 故障排查

**Q: 部署后无法访问？**
- 检查 Render 日志是否有错误
- 确认环境变量 `PORT` 设置正确
- 确认数据库磁盘已正确挂载

**Q: 数据丢失？**
- Render 免费版磁盘可能重置，请定期导出备份
- 建议启用 Render 的 persistent disk

**Q: 加载缓慢？**
- Render 免费版冷启动需要 30 秒左右
- 可以升级到付费版避免冷启动

---

## 技术栈

- **后端**：Node.js + Express + better-sqlite3
- **前端**：原生 HTML/CSS/JavaScript + Tailwind CSS
- **数据库**：SQLite
