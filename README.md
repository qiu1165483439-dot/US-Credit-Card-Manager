# Cardleaf · US Credit Card Manager

一款中文界面的离线信用卡账本，用来整理多张美国信用卡的还款日、余额、额度、年费和返现。手动记账，金额单位为美元。无需账号、服务器或安装依赖。

## 开始使用

1. 在 GitHub 点击 **Code → Download ZIP**，将压缩包解压到固定的私人目录。
2. 用 Chrome 或 Edge 打开 `index.html`。点击 **查看示例**，用三张虚构卡片试用。退出示例会丢弃示例中的更改。
3. 点击 **添加卡片**，用昵称区分卡片。填写当前欠款、信用额度和本期账单剩余待还金额。如果有待还金额，填入截止日。
4. 向银行还款后，点击 **记录还款**，输入已经偿还的金额。下一期账单出来后，点击铅笔图标更新金额和日期。

例如，当前欠款 $350 包含本期待还 $200 和新消费 $150。记录还款 $50 后，当前欠款变为 $300，本期待还变为 $150。如果已经按还款后的余额更新过卡片，请勿重复记录这笔还款。

## 计算与限制

- 总额度使用率按所有卡片的当前欠款总额除以信用额度总额计算。金额以整数美分存储。
- “7 天内到期”包含设备本地日期的今天至第七天。“已逾期”表示录入的截止日已过，账本中仍有本期待还金额。筛选仅影响列表。
- 年费和累计返现按各卡填入的数值分别求和。每张卡保留当前状态，不保存历史流水。
- 程序只在页面内展示提醒，不会推送通知、连接银行、核对交易或执行付款。请以发卡行信息为准。

## 数据与隐私

卡片记录保存在当前浏览器的 `localStorage`。应用不发送网络请求。**浏览器记录和 JSON 备份均未加密**。不要填写完整卡号、安全码、密码、银行登录信息或其他敏感资料。

请在右上角点击 **备份与恢复 → 导出备份**，把备份放在项目文件夹之外的私人目录。换设备、换浏览器、移动网页或清除浏览器数据前先导出。无痕模式下关闭窗口可能丢失记录。恢复会替换当前全部记录，确认前请先备份。请勿把备份、个人账单或含有真实数据的截图提交到 GitHub。

## English guide

Cardleaf is an offline, single-file credit card tracker with a Simplified Chinese interface. Download and extract the repository, then open `index.html` in a modern browser. No build step or external services are required.

| Control | Action |
| --- | --- |
| 查看示例 / 退出示例 | Try fictional cards or leave the isolated demo. |
| 添加卡片 | Enter a nickname, credit limit, current balance, remaining statement balance, due date, annual fee and cumulative cash back in USD. |
| 记录还款 | Record a payment already made. It reduces both balances by the same amount. |
| Pencil icon | Edit the current statement, update rewards or delete the card. |
| 备份与恢复 | Export a private JSON backup or replace all local records from one. |

Overall utilization is total current balances divided by total limits. The dashboard shows on-page reminders based on your device's local date. It keeps one current snapshot per card. It cannot send notifications, verify bank status or transfer money.

Records stay in this browser's local storage. Both the records and exported backups are unencrypted. Use nicknames only. Never enter full card numbers, security codes or passwords. Export before moving the HTML file or clearing browser data. Keep backups outside the repository.

## Manual check

1. Open the demo. The three cards show $1,172.70 due in total and 13.5% utilization.
2. Select the seven-day filter and record $100 on the travel card. The total due becomes $1,072.70.
3. Exit the demo. Your own cards should be unchanged.

Contributions are welcome. Please use fictional values in bug reports, examples and screenshots.

## License

[MIT](LICENSE)
