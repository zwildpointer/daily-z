# 日常-z V1.0
## 免费部署
1. 注册或登录 https://github.com ，创建 Public 仓库 daily-z。
2. 解压 ZIP，把其中所有文件上传至仓库根目录（Add file → Upload files → Commit changes）。
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save。
4. 等待部署成功，打开 Pages 显示的 HTTPS 地址，通常为 https://你的用户名.github.io/daily-z/。
5. iPhone Safari 打开该地址，分享 → 添加到主屏幕（如有“作为网页 App 打开”选项则开启）。
6. 从主屏幕启动，联网加载一次，再开启飞行模式测试。
## 使用
月历点击日期和标签，备注需点击保存。用品可设置周期及保质期，以较早日期为准；更换保留历史，丢弃归档。日历提醒导出 ICS，需要手动导入系统日历并确认提醒；旧事件需要手动删除。iOS 对下载文件的导入支持可能因版本不同而异，可手动创建系统提醒作为替代。
设置中导出 JSON，恢复会覆盖当前数据。数据使用 localStorage，不同步，不上传；清除网站数据可能丢失。公开仓库仅上传程序，不要上传个人备份。
## 本地测试
电脑安装 Python 后在项目目录运行 python -m http.server 8000，浏览器打开 http://localhost:8000。不要直接双击 HTML 测试离线功能。更新代码时修改 sw.js 的 CACHE 版本。
