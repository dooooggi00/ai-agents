# AAPL 十日均线实验｜复现与实际操作记录

解压后保留 bars.csv 与 report.ipynb 在同一目录。环境版本和安装命令见报告首节。用 Jupyter 打开报告，重启内核并全部运行。无需原课程仓库或券商账号。所有实现均在报告内。

## 2026-12-31 制作记录（Codex 协助）

1. 阅读 [W16 指南](https://wxyinucas.github.io/teaching-hub/#/terms/2026-fall/courses/ai-agents/weeks/week-16/guide)。命令行访问 WSL 返回 E_ACCESSDENIED，curl 未能解析课程域名。改用浏览器进入课程 GitHub，点击 Download raw file，复制原始 bars.csv。执行 Get-FileHash bars.csv，结果见报告首个输出。
2. Windows 默认 Python 3.14.6 缺少 nbformat，尝试安装 nbclient 和 ipykernel 未成功。检查本机已有环境后改用 Miniconda 的 deep-learning 环境，Python 3.11.17。
3. 先运行开发脚本 base.py，V1 终值 10188.857。发现整个交易表调用 round 会对日期列发出警告，在正式报告改为只格式化浮点数。检查 7 月卖出后重新买入的记录，追加运行 v2.py，得到 9661.667。上述开发代码已并入报告，无需另找脚本。
4. 用 nbformat 创建报告，通过 nbclient 0.11.0 启动 Python 内核执行全部单元，保存内嵌图表。首笔资产应为 9985.194385，独立算例期末现金应为 50.88。最后一节两次净损益输出依次为 V1、V2。
5. 验收方法为仅打包报告、行情及本说明，在新目录清空报告输出后重新执行，比较文本和三幅 PNG。
