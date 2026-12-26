# KRG BOT 发卡机器人｜发卡库存核对表

商家可以按商品规格核对发卡数量。表格用期初、入库、已交付和其他出库计算账面结余，再与实盘数量比较。只记录件数和规格编号，不需要卡密、订单原文或买家信息。

**[下载 Excel 表格](https://github.com/mbotj/krg-bot-card-inventory/raw/refs/heads/main/inventory.xlsx)**　[查看发卡机器人功能与套餐](https://krgbot.com/bots/card_shop?utm_source=github&utm_medium=referral&utm_campaign=krg_toolkits&utm_content=inventory)　[打开操作指南](https://krgbot.com/bots/card_shop/guide)

## 先统一盘点口径

每个盘点期另存一份。选定同一店铺、截止时间和时区，按规格汇总，避免把不同面额混在一起。这里采用尚未交付且仍在库的数量。已锁定但尚未交付的库存要在期初和期末使用相同口径。

| 栏位 | 怎么填 |
| --- | --- |
| A 规格编号 | 用唯一短号，如 SKU-A。同一期间一个规格只占一行 |
| B 期初数量 | 上次核对后的期末实盘件数 |
| C 入库数量 | 本期实际新增的有效库存，已确认退回库存的也计入 |
| D 已交付 | 按实际交付件数汇总，不能用订单笔数替代 |
| E 其他出库 | 作废、移出等未包含在已交付中的数量 |
| F 实盘数量 | 截止时点实际仍在库的数量 |

## 试算一笔

期初 30 件，补入 5 件，交付 6 件，作废 1 件。账面应剩 **28 件**。如果实盘只有 27 件，H 列会显示 **−1**，表示实际比账面少 1 件。把实盘改为 28，I 列应显示「相符」。

没有发生填 0。尚未查到就留空，表格会提示补齐。数量使用非负整数，先处理重复规格、数量异常或账面为负，再看差异。

## 发现差异后

先核对截止时点，再查补货记录、作废记录和订单的实际交付数量。区分支付成功、交付完成和等待确认，避免把同一笔重试算两次。查明原因前不要仅凭差额重复发货或直接调整库存。

表内可填写 100 个规格。此表只用于离线核对，不可作为卡密导入文件。

## 发卡库存差异核对示例

同一时刻，甲规格账面 8 件、实盘 7 件，乙规格账面 2 件、实盘 3 件。合计都是 10 件，按规格核对才能看出差异。

| 规格 | 账面 | 实盘 | 实盘减账面 |
| --- | ---: | ---: | ---: |
| 甲 | 8 | 7 | −1 |
| 乙 | 2 | 3 | +1 |

先检查是否把入库批次归错规格，再核对占用和交付记录。不要直接抵销差异或重复发卡。核对表不填真实卡密。

[打开 KRG BOT 发卡机器人上线自查](https://krgbot.com/bots/card_shop/guide#self-check)

## 结合 KRG BOT 操作指南复核

[核对商品设置](https://krgbot.com/bots/card_shop/guide#shop-setup)　·　[复查下单流程](https://krgbot.com/bots/card_shop/guide#shop-checkout)

## 相关入口

[在 KRG BOT 开始创建发卡机器人](https://krgbot.com/bots/card_shop?utm_source=github&utm_medium=referral&utm_campaign=krg_toolkits&utm_content=inventory#clone)　[16 种语言的产品手册](https://github.com/mbotj/telegram-card-shop-bot-guide)
