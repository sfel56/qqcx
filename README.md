# qqcx — 企鹅信息查询

基于小宇API的 QQ 信息查询前端页面，纯静态实现，可直接部署到 Cloudflare Pages。

## 功能

- 输入 QQ 号查询：昵称、头像、等级、性别、年龄、QID、当前状态、个性签名
- 展示注册时间与 Q 龄
- 展示已开通业务图标列表（超级会员、黄钻、绿钻等）

## 本地预览

```bash
# 任选一种静态服务器
npx serve .
python3 -m http.server 8080
```

## 部署到 Cloudflare Pages

### 方式一：Git 集成（推荐）

1. 将本目录推送到 GitHub / GitLab 仓库
2. 登录 Cloudflare Dashboard，进入 Workers & Pages → Create → Pages → Connect to Git
3. 选择仓库后使用以下配置：
   - Framework preset: `None`
   - Build command: 留空
   - Build output directory: `/`
4. 点击 Save and Deploy

### 方式二：直接上传（Wrangler）

```bash
# 安装 wrangler 并登录
npm install -g wrangler
wrangler login

# 发布当前目录
wrangler pages deploy . --project-name=qq-info-query
```

### 方式三：Dashboard 拖拽上传

进入 Workers & Pages → Create → Pages → Upload assets，将 `index.html` 拖入上传即可。

## 配置说明

API 密钥已内置于 `index.html` 中的 `API_KEY` 常量。如需更换，直接修改该值即可。

```javascript
const API_KEY = 'your-api-key-here';
```
