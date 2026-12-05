# 日内做T量化器 · Intraday Quant

单文件前端做T（日内回转交易）量化复盘工具。输入股票代码，拉取 1 分钟 K 线，用多套做T策略 + 参数网格寻优逐 bar 回放，输出买卖信号与日志，支持 AI 生成做T策略并打分过滤。

## 版本

| 文件 | 说明 |
|---|---|
| `1K分钟复盘做T模拟器.html` | 基础版 |
| `1K分钟复盘做T模拟器Pro.html` | 专业版（信号指示灯 + AI 策略顾问） |

## 功能特性

- 1 分钟 K 线复盘与逐 bar 回放
- 多套做T策略 + 参数网格寻优
- 买卖信号 + 日志流（浅蓝 / 浅红交替底色）
- AI 生成做T策略并打分过滤（仅展示优秀策略）
- 策略导出（JSON / Python / CSV / 说明书）

## 快速开始

直接用浏览器打开任一 HTML 文件即可，无需构建、无需安装依赖。

> 行情数据依赖公网接口（新浪 / 东方财富 / 腾讯），需联网使用。

## DeepSeek API 配置

AI 策略顾问功能使用 DeepSeek（OpenAI 兼容接口），需填入你自己的 API Key：

1. 点击页面「🗒 AI 策略顾问」→「⚙ API 设置」。
2. 填接口地址（默认 `https://api.deepseek.com/chat/completions`）、模型（默认 `deepseek-chat`）、API Key（`sk-...`）。
3. 保存后自动存入浏览器 localStorage，不会上传到任何服务器。

> 本项目不内置任何 API Key，请前往 [platform.deepseek.com](https://platform.deepseek.com) 申请。

## 免责声明

本项目仅供学习与研究使用，不构成任何投资建议。股市有风险，交易需谨慎。

## 联系

- 微信：扫码（见网页内「📈 专业机构」弹窗）
- 二维码文件：`wechat-qr.png`
