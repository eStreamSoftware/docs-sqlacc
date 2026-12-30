---
sidebar_position: 2
title: Checkout Screen
description: A guide on checkout screen in X-Pos Terminal
slug: /integration/xpos/checkout-screen
tags: ["SQL Account", "Integration", "X-Pos", "Checkout Screen"]
---

The Checkout screen is the primary workspace of the POS system where users perform sales transactions. It provides a complete set of tools for managing the sales process, including item entry, cart management, pricing, discounts, and payment processing.

:::note
Checkout is blocked if **Default Customer Code** is missing. In SQL Account, go to **POS → Maintain POS Settings**, open the terminal's POS settings profile, and set **Default Customer Code** under **Posting → Code Mapping**. Save the profile and synchronize the XPOS terminal.
:::

## Common Checkout Screen Structure

![classic-checkout](../../../static/img/integration/xpos/checkout/classic-checkout.png)

All checkout layouts consist of several common functional areas:

### Header Section

This section provides sales information.

| Component       | Description                                        | Notes                                                                    |
| :-------------- | :------------------------------------------------- | ------------------------------------------------------------------------ |
| **Member**      | Upcoming feature                                   |                                                                          |
| **Bill Number** | Displays the current sales number.                 | Read-only                                                                |
| **Promoter**    | Displays the selected promoter for current sales.  | **Search**: Change assigned promoter, **x**: Reset to default promoter   |
| **Price Tag**   | Displays the selected price tag for current sales. | **Search**: Change assigned price tag, **x**: Reset to default price tag |

### Item Entry and Cart Section

The item entry and cart section is the main area where users manage items in the current transaction.

**Search Field**:

1. Help key - can refer to **Main Menu** -> **Setting** -> **Shortcuts Configuration** -> **Default Shortcuts**
2. Add item into the cart by entering
   - barcode
   - item code
   - serial number
3. Assign promoter by entering the promoter code

If multiple items share the same serial number, a dialog box prompts the user to select the item from the list.

![serial-number-item-list](../../../static/img/integration/xpos/checkout/serial-number-item-list.png)

:::warning
Users cannot add an item if the same serial number has already been assigned to that item in the cart.
:::

**Arrow Up Button (Shortcut key: Ctrl + Up)**:

Move the item up one position in the sequence of item cart

**Arrow Down Button (Shortcut key: Ctrl + Down)**:

Move the item down one position in the sequence of item cart

**Search Button (Shortcut key: Insert)**:

1. View stock item list
2. Add item from the item list

![item-list](../../../static/img/integration/xpos/checkout/item-list.png)

**Cart Table**:

| Field           | Description                          |
| --------------- | ------------------------------------ |
| X               | Remove item from the cart            |
| SKU             | Item code                            |
| Name            | Item description                     |
| Desc 2          | Item description                     |
| Remark          | Item remark 1                        |
| UOM             | Unit of measure                      |
| Group           | Item template / Promotion            |
| Batch No.       | Batch number for inventory tracking  |
| Serial No.      | Serial number for serialized items   |
| Quantity        | Selling quantity                     |
| Unit Price      | Selling price per unit               |
| Discount        | Applied discount                     |
| Discount Amt    | Discount value                       |
| Subtotal        | Item subtotal before tax calculation |
| Tax             | Applied tax                          |
| Tax Inclusive   | Whether the tax is inclusive         |
| Tax Amt         | Tax value                            |
| Net Price       | Final item amount                    |

### Sales Summary Section

The sales summary section displays the current transaction calculation.

| Field        | Description                                     |
| ------------ | ----------------------------------------------- |
| Subtotal     | Total amount after item discount and before tax |
| Tax          | Total tax amount applied                        |
| Bill Disc    | Total bill discount amount applied              |
| Total Disc   | Total discount applied to the transaction       |
| Total Amount | Final amount payable by customer                |

Users can click this icon to open the Bill Discount dialog box

![sales-summary](../../../static/img/integration/xpos/checkout/sales-summary.png)

The promotion bill discount will be applied automatically if the user does not enter a manual bill discount.

![promo-bill-disc](../../../static/img/integration/xpos/checkout/promo-bill-disc.png)

If the user enters a manual bill discount, the promotion bill discount will be ignored.

![manual-bill-disc](../../../static/img/integration/xpos/checkout/manual-bill-disc.png)

### Item Operation Buttons (Right side)

| Button                          | Description                             |
| ------------------------------- | --------------------------------------- |
| +1                              | Increase selected items' quantity by 1  |
| -1                              | Decrease selected items' quantity by 1 |
| [Quantity](#quantity)           | Edit item quantity                      |
| 5%                              | Apply discount of 5%                    |
| [Item Disc.](#item-disc)        | Edit item discount                      |
| [Price and UOM](#price-and-uom) | Change item unit price and UOM          |
| [Batch No.](#batch-no)          | Select the batch number                 |
| [Serial No.](#serial-no)        | Enter the serial number                 |
| [Item Template](#item-template) | View the item template list             |

:::info
User can configure the shortcut key for the buttons in **Main Menu** -> **Setting** -> **Shortcuts Configuration** -> **Action Buttons**.
:::

### Sales / System Operation Buttons (Bottom side)

| Button                            | Description                             |
| --------------------------------- | --------------------------------------- |
| Clear Bill                        | Clears the current item cart            |
| [Hold Bill](#hold-bill)           | Saves the current item cart temporarily |
| [Hold Bill List](#hold-bill-list) | Retrieves the hold bills                |
| [Search Bill](#search-bill)       | Searches existing sales                 |
| Print Last Receipt                | Reprints the previous sale's receipt    |
| [Price Checker](#price-checker)   | Checks item prices                      |
| Open Drawer                       | Opens the cash drawer                   |
| [Cash In/Out](#cash-inout)        | Records cash movement                   |

:::info
User can configure the shortcut key for the buttons in **Main Menu** -> **Setting** -> **Shortcuts Configuration** -> **Title Commands**.
:::

### Payment Section

The payment section allows users to complete transactions using available payment methods.

![single-payment](../../../static/img/integration/xpos/checkout/single-payment.png)

User can click the **More Payment** button if the customer request for multipayment and the multipayment screen will shown as image below

![multipayment](../../../static/img/integration/xpos/checkout/multipayment.png)

## Item and System Buttons

### Quantity

User can direct change the quantity of selected item

![change-quantity](../../../static/img/integration/xpos/checkout/change-qty.png)

:::info
Edit quantity to **0** will direct remove the item from the cart.
:::

### Item Disc.

- **Subtotal**: displays the current amount (Quantity \* Unit Price) before discount
- **Discount**: user can input discount expression as shown in the image below
- **Reason**(optional): user can input the reason of discount
- **New Subtotal**: displays the amount after discount

  ![item-disc](../../../static/img/integration/xpos/checkout/apply-disc.png)

:::warning
The discount amount cannot exceed the subtotal.
:::

### Price and UOM

- Select one of the available **Units of Measure (UOM)** for the selected item
- The **Reference Price** will be display based on the selected UOM
- The **Selling Price** can be edited manually
- **Reset** icon: restore the selling price to the refer price of the selected UOM.

![change-price-uom](../../../static/img/integration/xpos/checkout/change-priceuom.png)

### Batch No.

- Assigning a batch number is **optional**
- Only **one batch number** can be assigned to each item row
- For information on creating and maintaining batch numbers, refer to [Maintain Batch](../../usage/stock/guide.md)

  ![batch-number](../../../static/img/integration/xpos/checkout/batch-number.png)

### Serial No.

:::info
To enable serial number tracking for a stock item:

**SQL Accounting** → **Stock** → **Maintain Stock Item** → Select the item → Enable **Serial No.**
:::

- Each serial-controlled item must have a serial number assigned
- One serial number is required for **each quantity** of the item
- User can click the **Lookup** button to prompt the serial number dialog box
- This dialog will show the available serial numbers for the user to select 

![serial-number-list](../../../static/img/integration/xpos/checkout/serial-number-list.png)

- User can enter the serial number in the search field  

![serial-number](../../../static/img/integration/xpos/checkout/serial-number.png)

### Item Template

- User can quickly add a predefined group of items to the cart
- The quantity, discount and selling price of each item are based on the item template configuration
- For information on creating and maintaining item templates, refer to [Maintain Item Template](../../usage/stock/guide.md)

![item-template](../../../static/img/integration/xpos/checkout/item-template.png)

### Hold Bill

- **Remark (Optional)**: Enter a remark for the hold bill
- **Print Hold Bill Receipt**: Enable this option to print a hold bill receipt after saving
- User can temporarily save the current sales transaction and continue it later

![hold-bill](../../../static/img/integration/xpos/checkout/hold-bill.png)

### Hold Bill List

- Displays all saved hold bills and allows users to resume or manage them
- View the hold bill information, including:
  - Date
  - Time
  - Customer
  - Remark
- Click a hold bill card to load the transaction back into the cart
- Click the **Delete** icon to permanently remove the selected hold bill

  ![hold-bill-list](../../../static/img/integration/xpos/checkout/hold-bill-list.png)

### Search Bill

- Search for a sales transaction using the **Invoice Number**
- Available actions:
  - **View** – Display the sales transaction details.
  - **Void** – Void the selected sales transaction.
  - **Copy with Original Price** – Copy all items to the cart using the original selling prices.
  - **Copy with Updated Price** – Copy all items to the cart using the latest reference prices.
  - **Print** – Print the selected sales transaction.

:::info
Void bill is not allowed for a new counter session.
:::

![search-bill](../../../static/img/integration/xpos/checkout/search-bill.png)

### Price Checker

- Allows users to quickly check an item's available units of measure (UOM) and reference prices
- Search for an item using its **Item Code** or **Barcode**.

![price-checker](../../../static/img/integration/xpos/checkout/price-checker.png)

### Cash In/Out

- records cash movements that are not related to sales transactions
- **Cash In** – Record cash received into the cash drawer (for example, float money or miscellaneous income)
- **Cash Out** – Record cash removed from the cash drawer (for example, petty cash expenses or bank deposits)
- Enter the transaction amount and an optional remark before saving
- All cash in/out transactions are recorded for audit and counter balancing purposes

- ![cash-in-out](../../../static/img/integration/xpos/checkout/cash-in-out.png)

## Layouts

The following checkout layouts are available:

1. [Classic](#classic)
2. [Numpad](#numpad)
3. [Catalogue](#catalogue)
4. [Simple Touch](#simple-touch)
5. [Touch](#touch)

Each layout is designed to support different business environments and cashier workflows, providing flexibility for various retail operation needs.

### Classic

- There are 3 button modes for the classic checkout layout, including:
  - Standard (only displays the essential buttons)
  - Complex (displays all available buttons)
  - Custom (displays the buttons configured in the settings)
- No touch-specific affordances (no numpad, no inline qty steppers) — this is the traditional keyboard/mouse counter screen, built for a cashier who knows the shortcut keys

- ![classic](../../../static/img/integration/xpos/checkout/classic.png)

### Numpad

- Dedicated on-screen numeric keypad with an "Enter quantity" field — used for typing quantities without a physical keyboard

- ![numpad](../../../static/img/integration/xpos/checkout/numpad.png)

### Catalogue

- The only layout with a visual product grid: category tabs across the top of a scrollable tile grid, each tile showing image, name, and price — tap a tile to add it to the cart
- Built for browsing/selecting items visually rather than scanning or searching by SKU

- ![catalogue](../../../static/img/integration/xpos/checkout/catalogue.png)

### Simple Touch

- No numpad. Instead, each cart row gets its own inline "−" and "+" buttons flanking the QTY value — tap to increment/decrement directly in the grid

- ![simple-touch](../../../static/img/integration/xpos/checkout/simpletouch.png)

### Touch

- No inline +/- steppers. Instead, tapping a row's QTY cell selects/highlights it (shown in blue), and an on-screen numpad appears bottom-right to type an exact new quantity straight into that cell

- ![touch](../../../static/img/integration/xpos/checkout/touch.png)
