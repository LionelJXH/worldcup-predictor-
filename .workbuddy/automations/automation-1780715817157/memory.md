# 自动化记忆 - 世界杯每日预测更新

## 更新记录

### 2026-06-06
- 用户要求在 fetch 前加入网络连通性检查，不通则提示打开 VPN
- `squad` 命令不存在，改为 `players --refresh`（爬取 Wikipedia 最新阵容）刷新数据
- 伤病数据已由 `predict --all --simulate` 自动从 `data/injuries_wc2026.json` 加载
- 有效期从 6 月 1 日改为 6 月 11 日 – 7 月 19 日
