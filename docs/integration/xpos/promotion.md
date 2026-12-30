---
sidebar_position: 7
title: Promotion
description: A guide on promotions in X-Pos Terminal
slug: /integration/xpos/terminal/promotion
tags: ["SQL Account", "Integration", "X-Pos", "Promotion"]
---

The **Promotion** page displays the promotions available in X-Pos Terminal. Use it to find promotions, check their status, and review their details.

:::info

Promotions are view-only in X-Pos Terminal. To create or change a promotion, use [Maintain POS Promotion](../../usage/xpos/promotion.md) in SQL Account, then synchronize the terminal to retrieve the updated data.

:::

## Open Promotion

From the XPOS home screen, select **Promotion**. You can also press **R** on the keyboard.

![Promotion overview](../../../static/img/integration/xpos/promotion/promotion-overview.png)

## Find a Promotion

### Search

![Promotion search](../../../static/img/integration/xpos/promotion/promotion-search.png)

1. Enter all or part of a promotion **code** or **description** in the search box. The list updates automatically as you type.
2. Select the **X** in the search box to clear the search and display the list again. Any selected quick filter remains applied.

### Quick Filter

![Promotion quick filter](../../../static/img/integration/xpos/promotion/promotion-quick-filter.png)

Use **Quick Filter** above the list to filter promotions by status.

| Filter | Promotions displayed |
| --- | --- |
| **Active** | Promotions marked as active. |
| **Inactive** | Promotions marked as inactive. |

:::note

Select the same filter again to clear it and show both active and inactive promotions. You can combine a quick filter with a search.

:::

## Check Promotion Status

![Promotion status](../../../static/img/integration/xpos/promotion/promotion-status.png)

| Indicator | Meaning |
| --- | --- |
| **Active** badge | The promotion is marked as active in SQL Account. |
| **Inactive** badge | The promotion is marked as inactive in SQL Account. |
| **Clock icon** beside the code | The screen flags the promotion's schedule as expired. Hover over the icon to see **Schedule expired**. |

## Review Promotion Details

Select a promotion in the list. Its code and description appear at the top of the right panel.

![Promotion review promotion details](../../../static/img/integration/xpos/promotion/promotion-promotion-details.png)

### General

| Section | Information available |
| --- | --- |
| **Price Tag** | Price tag codes included in the promotion. If none are specified, the screen indicates that all price tags are included. |
| **Schedule** | Configured date ranges, time ranges, and days of the week. |

### Overview

The **Overview** section summarizes the offers configured for the selected promotion.

| Section | Information available |
| --- | --- |
| **Min Spend** | Minimum spending amount, discount value, and discount cap, if configured. |
| **Item Based** | Item code, UOM, discount value, and displayed final price. |
| **Buy X Discount X** | Qualifying items or categories and quantities, together with the discounted item or category, quantity, and discount. |
| **Mix & Match** | Eligible items or categories, required quantity, and promotional price or discount. |