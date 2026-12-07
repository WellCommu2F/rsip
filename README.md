# RSIP · 机会到了我们出

单文件、离线优先的个人执行系统：国策树（相互依赖的目标）、作战规划（阶段 / 周 / 日）、
专注链（CTDP 计时与判例）、七日观测，以及基于 GitHub Contents API 的多端同步。
数据默认保存在浏览器 localStorage，无后端。

## 演示

https://wellcommu2f.github.io/rsip/

## 本地打开

直接双击 `index.html` 即可，无需构建。

## 文件

- `index.html` —— 当前版本（v0.7），单文件含全部样式与脚本
- `rsip-v0.7.html` —— 同一版本，保留版本号副本
- `rsip-v0.5.1.html` —— 早期版本（无同步功能）

## GitHub 多端同步（v0.7）

在「更多」页面填写：

| 配置 | 示例 |
| --- | --- |
| 仓库 | 你的用户名/rsip |
| 分支 | main |
| 数据文件路径 | data/rsip.json |
| GitHub Token | fine-grained PAT，仅授权该仓库，Contents: Read and write |

先在一端「保存配置」并「上传本地」，另一端填写相同配置后「下载远端」，之后两端开启自动同步。

冲突处理：两端都修改且未同步时提示冲突，不会直接覆盖；整份数据同步，不做逐条合并。

注意：公开仓库中的同步数据可被他人读取（含历史提交）；Token 仅存于本机浏览器 localStorage，
不写入同步文件与普通备份，但仍请限制其权限范围。