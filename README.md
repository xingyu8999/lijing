# 砺警 · 手机体验版（静态部署）

## 当前已上线

因为这边的 Vercel API 连接不稳定，先用 **GitHub Pages** 上线了一个可用链接：

```text
https://xingyu8999.github.io/lijing/
```

仓库：https://github.com/xingyu8999/lijing

要绑定 `lijing.maxingyu.cn`，只需要再加一条 DNS（见文末）。

这个目录同样可以直接上传到 Vercel：

- `index.html`：单文件手机体验版，CSS / JS / 15 道题 / 5 个考试节点全部内嵌
- `vercel.json`：静态站点配置

## 建议地址

不要覆盖现在的 `maxingyu.cn` 根站（它指向 Vercel 上的现有项目），建议使用新子域名：

```text
lijing.maxingyu.cn
```

## 上传方式

### 方式 A：Vercel 网页上传

1. 打开 https://vercel.com 并登录
2. Add New → Project
3. 选择 **Deploy without Git** / 上传本目录，或把本目录推到 Git 仓库后导入
4. Framework 选 **Other**，不需要 Build Command / Output Directory
5. 部署完成后进入 Project → Settings → Domains
6. 添加 `lijing.maxingyu.cn`
7. 到阿里云 DNS 增加：

```text
记录类型：A
主机记录：lijing
记录值：76.76.21.21
TTL：600
```

> 以 Vercel 给你的实际提示为准；如果要求 CNAME，则用 `cname.vercel-dns.com`。

### 方式 B：命令行

```powershell
cd 07-服务器部署\vercel-mobile
vercel login
vercel --prod
```

如果 `vercel` 要求关联项目，按提示新建设为 `lijing-mobile`；部署完在 Vercel 控制台绑定 `lijing.maxingyu.cn`。

## 这个版本能做什么

- 5 题快测 / 专项练习 / 15 道行测节选题
- 考试日历 / 倒计时
- 离线规则版小励
- 错题本 / 正确率 / 本机记录
- 导出台账 JSON

## 它不能做什么

- 不登录、不接服务器、不跨设备同步
- 不是真实留言/约练、PK、教师端
- 不接大模型、拍照 OCR、报告导出
- 数据只在当前浏览器 localStorage

完整系统仍在 `01-系统`，需要 Python 服务；这个手机版是独立体验版。

## 绑定 lijing.maxingyu.cn（GitHub Pages 路径）

1. 阿里云 DNS 增加：

```text
记录类型：CNAME
主机记录：lijing
记录值：xingyu8999.github.io
TTL：600
```

不要动根域名 `@` 和 `www`（它们还在 Vercel）。

2. 打开 https://github.com/xingyu8999/lijing/settings/pages
3. Custom domain 填 `lijing.maxingyu.cn` → Save
4. 等 GitHub 校验 DNS 并签发 HTTPS，勾选 Enforce HTTPS

完成后地址是：

```text
https://lijing.maxingyu.cn/
```

## 验证

- GitHub Pages 状态：built
- GitHub Pages 地址：https://xingyu8999.github.io/lijing/
- 本地浏览器控制台无 JS 错误
- 5 题快测、判分、解析、结果页、错题重做、本机持久化已测试
- 390×844 手机视口检查通过
- 桌面 1280×900 居中显示检查通过
