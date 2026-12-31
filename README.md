# CreatorFlow Aurora

Yili Tech CreatorFlow 商业产品前端。浅色 Apple 风格，品牌方与达人端采用独立工作区和信息架构。

## 本地启动

在 PowerShell 中执行：

```powershell
cd D:\AIGC\CreatorFlow-Aurora
python -m http.server 4173
```

浏览器打开：http://localhost:4173/

## 已实现

- 品牌方：工作台、创建合作、达人匹配、项目级肖像授权、内容工作室、审核中心、交付发布、工作区设置
- 达人端：我的工作台、合作邀请、我的资料、内容审核、已交付内容、授权与收益
- 可点击状态链路：创建需求 → 选择达人 → 授权 → 内容生产 → 品牌审核 → 达人确认 → 交付
- 浏览器 localStorage 保存当前工作流状态和版本号
