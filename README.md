# 信息安全风险评估工具

Windows 桌面工具，按 GB/T 20984—2022 风险评估流程组织项目资料、资产清单和风险记录。可查看每条风险记录的计算过程，导出 Excel 明细和 Word 报告草稿。

**[下载 Windows x64 安装包](https://github.com/zhangbeihai-1/information-security-risk-assessment/releases/latest)** · [历史版本](https://github.com/zhangbeihai-1/information-security-risk-assessment/releases) · 授权与反馈 QQ **3296834310**

![项目与对象页面示例](images/workspace.png)

## 安装与激活

1. 在 Windows 10 或 11 的 64 位系统上安装并启动 [Docker Desktop](https://www.docker.com/products/docker-desktop/)，使用 Linux 容器。
2. 在发布页的 **Assets** 中下载以 `RiskAssessment-Setup-` 开头的 `.exe`。GitHub 自动生成的 Source code 压缩包只包含仓库资料。
3. 安装并打开工具，复制设备码，通过 QQ **3296834310** 申请「信息安全风险评估工具」专用的 `.lic` 证书。服务器基线测评工具的证书无法用于本软件。
4. 联网导入证书。软件随后启动本地 MySQL 容器，首次可能需要下载 MySQL 8.4 镜像。选择已有项目或新建项目即可开始。

![设备授权窗口示例](images/activation.png)

## 进入内网前

先在联网环境下确认项目可以打开，再点击顶部「授权与续时」中的「联网续时」。离线使用时间从最近一次联网验证成功起算，最长 **8 小时**，且不超过证书有效期。关闭软件不会暂停计时，到期后需要重新联网验证。

启动和导出报告时优先联网验证。授权请求包含证书编号、产品标识、随机数和设备签名。项目资料保存在本机，不随授权请求上传。

## 从录入到报告

- **项目与对象**　填写项目信息、评估人员、工具和评估范围。
- **识别与分析**　维护业务资产与组件，录入威胁、脆弱性及事件影响，核对风险值和计算过程。分值保留两位小数，仅判级时四舍五入至整数。
- **处置与结论**　核对风险等级、处置建议和综合评价。
- **报告生成**　导出 Excel 明细或生成新的 Word 报告。交付前请将正文和页脚的【评估单位】、【联系人】等占位符替换为实际信息，并复核计算结果。

## 备份与升级

项目自动保存到本机 Docker 数据卷 `risk-assessment-mysql-data`，数据库端口为 `127.0.0.1:3307`。请在可信的本机环境中使用，不要对外开放该端口。升级前建议从「文件」菜单逐个导出 JSON 备份，关闭软件后安装新版。请勿删除数据卷或执行 `docker compose down -v`。

本仓库独立发布风险评估工具。服务器基线测评工具请前往[其独立发布页](https://github.com/zhangbeihai-1/dengbaocepingjixiangongju/releases)。
