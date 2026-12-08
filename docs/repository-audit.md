# BioIntelOS 仓库盘点与整理记录

## 当前可确认的资产

- 多个静态 HTML 页面：Landing、Dashboard、SaaS Dashboard、Dataset Workspace、Dataset AI 等。
- 四个 Python 页面生成脚本。
- React 预览文件 `preview.jsx`。
- Excel 示例文件 `datset_demo100.xlsx`。
- 部署说明 `DEPLOY.md`。

## 已列入部署说明的页面

`DEPLOY.md` 列出 `dashboard.html`、`dashboard_v2.html`、两个 SaaS Dashboard、`dataset-workspace.html`、`dataset-ai.html` 和 `dataset-dashboard-3.html`。README 仅将这些地址列为已有部署说明的 Demo。

## 需要处理的事项

### 1. React 预览路径不可移植

`preview.jsx` 使用 `fetch("/mnt/data/datset_demo100.xlsx")`。这是特定运行环境的绝对路径，应改为相对路径、用户上传文件或配置项，并增加读取失败提示。

### 2. 示例数据公开权限

`datset_demo100.xlsx` 已存在于公开仓库。需要核实数据来源、是否为合成或充分脱敏数据，以及公开和再分发许可。未核实前不要复制到其他仓库或继续扩散。

### 3. 页面版本管理

建议为页面标记 `active`、`legacy`、`experimental` 或 `deprecated`。不要在未确认的情况下删除旧页面。

### 4. 脚本复现性

逐一检查生成脚本的输入文件、依赖、输出路径和运行命令。当前 README 只提供了已核实的 `generate_dashboard.py` 最小运行方式。

## 重复仓库判断

`biointel-ui/dashboard_v2.html` 与 `biointel-dashboard/index.html` 的 Git blob SHA 均为：

`0e24c1397b5ad681af8dda9e57b0d5f6748e8afe`

这能确认文件内容相同，但不能证明两个仓库的部署、访问流量、域名绑定和外部引用完全相同。建议先检查依赖，再决定是否归档；当前不删除、不归档。

## 后续任务

1. 核查示例 Excel 的公开权限。
2. 选定各类页面的主展示版本。
3. 修复 React 本地绝对路径。
4. 补充脚本依赖与输入输出说明。
5. 增加截图、GIF、合成数据和测试记录。
