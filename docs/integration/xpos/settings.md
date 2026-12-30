---
sidebar_position: 8
title: Settings
description: A guide on settings in X-Pos Terminal
slug: /integration/xpos/terminal/settings
tags: ["SQL Account", "Integration", "X-Pos", "Settings"]
---

The **Settings** module is organised into five sections for configuring X-Pos Terminal

| Section | Description |
| --- | --- |
| **General** | Configure payment behaviour, POS screen options, and counter-closing controls |
| **Hardware** | Configure USB backup, receipt printer, barcode scanner, payment provider, customer display, VFD display, and weight scale |
| **Advanced** | Configure local synchronisation, SQL Account posting, bill-number formats, report templates, and database maintenance |
| **Shortcuts Configuration** | Assign keyboard shortcuts for title commands, action buttons, and payment methods |
| **About** | Maintain company and location information |

:::note

Select a section from the left menu, then select the required setting card. Use **Apply** to save changes

- Some setting pages are **read-only**, as their values are synced from metadata
- Some setting pages can be **edited locally**, and changes are saved directly on the terminal
- Some setting pages can be **edited locally**, but clicking **Restore Default** will revert the values back to those **synced from metadata**, discarding any local changes

:::

## General

### Payment

Click **General → Payment**

These settings are identical to the options described in [X-Pos Guide - Payment](../../usage/xpos/guide.md#payment)

![general-payment-1](../../../static/img/integration/xpos/setting/general-payment-1.png)
![general-payment-2](../../../static/img/integration/xpos/setting/general-payment-2.png)

#### View Payment Methods

1. Click **Payment Methods → View**

    ![general-payment-method-1](../../../static/img/integration/xpos/setting/general-payment-method-1.png)

2. Select a payment method from the list

    ![general-payment-method-2](../../../static/img/integration/xpos/setting/general-payment-method-2.png)

3. View payment method details

    For details on payment method fields, please refer to the [X-Pos Guide - POS Payment Options](../../usage/xpos/guide.md#pos-payment-options)

    ![general-payment-method-3](../../../static/img/integration/xpos/setting/general-payment-method-3.png)

### POS Screen

Click **General → POS Screen**

These settings are identical to the options described in [X-Pos Guide - POS Screen](../../usage/xpos/guide.md#pos-screen)

![general-pos-screen-1](../../../static/img/integration/xpos/setting/general-pos-screen-1.png)
![general-pos-screen-2](../../../static/img/integration/xpos/setting/general-pos-screen-2.png)

### Other

Click **General → Other**

These settings are identical to the options described in [X-Pos Guide - Other](../../usage/xpos/guide.md#other)

![general-other-1](../../../static/img/integration/xpos/setting/general-other-1.png)
![general-other-2](../../../static/img/integration/xpos/setting/general-other-2.png)

## Hardware

### USB

Click **Hardware → USB**

1. Enable USB backup
2. Select the required drive
3. Confirm that the drive status is detected
4. Click **Save**

<!-- For instructions on using a USB backup file to synchronize data, see [Getting Started - Method 2: Use a Backup File on a USB Drive](./getting-started.md#method-2-use-a-backup-file-on-a-usb-drive) -->

![hardware-usb-1](../../../static/img/integration/xpos/setting/hardware-usb-1.png)
![hardware-usb-2](../../../static/img/integration/xpos/setting/hardware-usb-2.png)

:::note

Once enabled, a backup zip file is saved to the **POS_Metadata** folder on the selected USB drive each time a sync is completed

:::

### Receipt Printer

Click **Hardware → Receipt Printer**

![hardware-receipt-printer-1](../../../static/img/integration/xpos/setting/hardware-receipt-printer-1.png)
![hardware-receipt-printer-2](../../../static/img/integration/xpos/setting/hardware-receipt-printer-2.png)

| Setting | Description |
| --- | --- |
| **Default Device** | Default printer used to print receipts |
| **Sales Receipt Template** | Default report template used when printing a completed sales receipt |
| **Hold Bill Receipt Template** | Default report template used when printing a hold-bill receipt |
| **Preview** | Displays a preview of the selected receipt template |
| **Test Print** | Prints a sample receipt using the selected template and default printer |
| **Test Send Email** | Sends a sample receipt as a PDF attachment to test the email receipt configuration |

#### Printer Actions

These settings are identical to the options described in [X-Pos Guide - Receipt Printer](../../usage/xpos/guide.md#receipt-printer)

:::warning

**Cut Receipt Paper** may conflict with the Windows printer-driver setting. If automatic paper cutting is enabled in both X-Pos and the printer driver, the printer may perform two cut actions for each receipt

:::

### Barcode Scanner

Click **Hardware → Barcode Scanner**

1. Scan an item barcode from the inventory
2. Display **Barcode**, **Item Code**, **Description**, **Description 2**, and **Reference Price** information

![hardware-barcode-scanner-1](../../../static/img/integration/xpos/setting/hardware-barcode-scanner-1.png)
![hardware-barcode-scanner-2](../../../static/img/integration/xpos/setting/hardware-barcode-scanner-2.png)

### Payment Provider

Click **Hardware → Payment Provider**

![hardware-payment-provider-1](../../../static/img/integration/xpos/setting/hardware-payment-provider-1.png)
![hardware-payment-provider-2](../../../static/img/integration/xpos/setting/hardware-payment-provider-2.png)

Configure the connection details for each payment provider used by the terminal. X-Pos supports **Fiuu**, **Adaptis**, and **Gkash**

| Provider | Setting | Description |
| --- | --- | --- |
| **Fiuu** | **Communication Port** | COM port used by the Fiuu payment terminal |
| **Adaptis** | **COM PORT / IP** | Selects whether the Adaptis terminal connects through a USB virtual COM port or the network |
| **Adaptis** | **Communication Port** | COM port used when **COM PORT** is selected |
| **Adaptis** | **IP Address** | Terminal IP address used when **IP** is selected. Enter the address without a port number; X-Pos uses port `33898` |
| **Gkash** | **Gkash Merchant ID** | Merchant identifier supplied by Gkash |
| **Gkash** | **Gkash Terminal ID** | Identifier of the Gkash payment terminal |
| **Gkash** | **Gkash Signature Key** | Secret key used to authenticate Gkash payment requests |

#### Configure and Test a Provider

1. Enter the required settings for the provider
2. Turn on the payment terminal and confirm that it is connected to the terminal or network
3. Click **Test Connection** in the provider section
4. Complete any instructions displayed by X-Pos or the payment terminal
5. Confirm that the connection test is successful
6. Click **Apply** to save the settings

:::warning

- Keep the **Gkash Signature Key** confidential
- The Fiuu and Gkash connection tests create a temporary RM0.10 DuitNow request and cancel it. Do not approve or complete the test payment

:::

:::note

Configuring this page does not assign a provider to a payment method. In SQL Account, assign **Fiuu**, **Adaptis**, or **Gkash** to the required payment method, then synchronise to the terminal

:::

### Customer Display

Click **Hardware → Customer Display**

![hardware-customer-display-1](../../../static/img/integration/xpos/setting/hardware-customer-display-1.png)
![hardware-customer-display-2](../../../static/img/integration/xpos/setting/hardware-customer-display-2.png)

| Section | Configuration |
| --- | --- |
| **Header Section** | Set the display title, logo, and font size |
| **Summary Section** | Set the font colour and background colour for the sales summary |
| **Advertisement Slide Section** | Select the media folder and slide rotation interval |

:::note

Once enabled, the configured **header**, **summary**, and **advertisement** content will display on the **second screen** for customers to view during checkout

:::

![hardware-customer-display-3](../../../static/img/integration/xpos/setting/hardware-customer-display-3.png)

### VFD Display

Click **Hardware → VFD Display**

![hardware-vfd-display-1](../../../static/img/integration/xpos/setting/hardware-vfd-display-1.png)
![hardware-vfd-display-2](../../../static/img/integration/xpos/setting/hardware-vfd-display-2.png)

| Setting | Description |
| --- | --- |
| **Communication Port** | Windows COM port assigned to the display, from `COM1` to `COM256` |
| **Command Mode** | Display command mode. **CD5220** is the only available option |
| **Columns** | Characters per line, from **16 to 20** | 
| **Rows** | Number of physical display rows: **1** or **2** |
| **Welcome Line 1** | First welcome message |
| **Welcome Line 2** | Second welcome message |

#### Configure and Test the Display

1. Connect and turn on the display. Confirm its COM port in Windows **Device Manager → Ports (COM & LPT)**
2. Turn on the switch beside **VFD Display**
3. Select the display's **Communication Port**. If the device was connected after opening the page, click **Refresh Ports** to update the list
4. Use **CD5220** for **Command Mode**, then set **Columns** and **Rows** to match the physical display
5. Enter **Welcome Line 1** and **Welcome Line 2**
6. Click **Test Display** and check the physical display for **VFD TEST** and **RM 123.45**
7. Click **Apply** to save the settings

:::note

The connection uses fixed serial settings: **9600 baud, 8 data bits, no parity, and 1 stop bit**. Configure the device to match these settings and CD5220 mode

:::

#### Checkout Messages

Once enabled and saved, the display updates automatically during checkout

| Checkout Stage | Displayed Information |
| --- | --- |
| **Empty Cart** | Configured welcome messages |
| **Item Update** | Current item description, followed by its UOM and unit price |
| **Payment** | Bill total |
| **Sale Saved** | Paid amount and change |
| **Payment Completed** | **Thank you** and **Please come again** for about **five seconds**, then the welcome messages |

:::note

- On a one-row display, messages containing two lines alternate about every **two seconds**
- Each welcome field accepts up to **20 characters**. Text longer than the selected **Columns** is cut off
- Use English letters, digits, spaces, and basic punctuation. Characters outside printable ASCII are displayed as `?`
- If an amount cannot fit the selected width, the display shows an **OVERFLOW** message

:::

### Weight Scale

Click **Hardware → Weight Scale**

![hardware-weight-scale-1](../../../static/img/integration/xpos/setting/hardware-weight-scale-1.png)
![hardware-weight-scale-2](../../../static/img/integration/xpos/setting/hardware-weight-scale-2.png)

#### Live Weight Scale

Use **Live Weight Scale** when a scale is connected directly to the terminal through a serial communication port

1. Connect and turn on the scale
2. Select its **Communication Port**
3. Click **Test Connection**
4. Confirm that X-Pos receives and displays a weight reading
5. Click **Apply** to save the selected port

:::note

- The scale must support continuous serial output at **9600 baud, 8 data bits, no parity, 1 stop bit, and no flow control**
- At checkout, select an item and click **Quantity → Read From Weight Scale**. Wait until the weight is stable, then click **Apply** to use the reading as the item quantity
- **Read From Weight Scale** is only available when the Weight Scale setting is on and a communication port has been selected

:::

#### Weight Scale Format

Use **Weight Scale Format** to define how X-Pos reads barcodes printed by a weighing scale

| Setting | Description |
| --- | --- |
| **Weight Mode** | Treats the scale value in the barcode as the item quantity |
| **Price Mode** | Treats the scale value in the barcode as the item price and sets the quantity to 1 |
| **Verify Check Digit** | Validates the final digit of a 13-digit EAN-13 barcode before accepting it |
| **Prefix** | Beginning digits that identify the barcode as a scale barcode |
| **Item Code - Start / End** | Positions containing the item-code portion. X-Pos combines the prefix and this portion to find the item barcode |
| **Scale Barcode - Start / End** | Positions containing the encoded weight or price |
| **Scale Barcode - Decimal** | Number of decimal places applied to the encoded scale value |

For example, using the format shown in the sample for barcode `9912345005002`:

- **Prefix** `99` identifies it as a scale barcode
- **Item Code** positions 3–7 contain `12345`, so X-Pos searches for item barcode `9912345`
- **Scale Barcode** positions 8–12 contain `00500`
- With **Decimal** set to `3`, the scale value is `0.500` in Weight Mode
- The final digit `2` is validated as the EAN-13 check digit when **Verify Check Digit** is selected

:::tip

The **Live Weight Scale** and **Weight Scale Format** sections can be used independently. A communication port is only required for live readings; barcode scanning uses the configured barcode format

:::

## Advanced

### Sync From Local

Click **Advanced → Sync From Local**

1. Select the folder path
2. Confirm that the folder is available to the terminal
3. Click **Save**

For instructions on synchronizing with a local export file, please refer to the [Getting Started - Method 2: Use a Local Export File](./getting-started.md#method-2-use-a-local-export-file)

![advanced-sync-local-1](../../../static/img/integration/xpos/setting/advanced-sync-local-1.png)
![advanced-sync-local-2](../../../static/img/integration/xpos/setting/advanced-sync-local-2.png)

### SQL Accounting

Click **Advanced → SQL Accounting**

These settings are identical to the options described in [X-Pos Guide - Posting](../../usage/xpos/guide.md#posting)

![advanced-sql-accounting-1](../../../static/img/integration/xpos/setting/advanced-sql-accounting-1.png)
![advanced-sql-accounting-2](../../../static/img/integration/xpos/setting/advanced-sql-accounting-2.png)

### Maintain Bill No

Click **Advanced → Maintain Bill No**

These settings are identical to the options described in [X-Pos Guide - Posting Behaviour](../../usage/xpos/guide.md#posting-behaviour)

![advanced-maintain-bill-1](../../../static/img/integration/xpos/setting/advanced-maintain-bill-1.png)
![advanced-maintain-bill-2](../../../static/img/integration/xpos/setting/advanced-maintain-bill-2.png)

### Maintain Database

Click **Advanced → Maintain Database**

![advanced-maintain-database-1](../../../static/img/integration/xpos/setting/advanced-maintain-database-1.png)
![advanced-maintain-database-2](../../../static/img/integration/xpos/setting/advanced-maintain-database-2.png)

| Setting | Description |
| --- | --- |
| **Database Folder Path** | Folder path of the database currently used |
| **Database Version → Manage** | See [Database Version](#database-version) |
| **Backup Database → Manage** | See [Backup Database](#backup-database) |

#### Database Version

1. Click **Database Version → Manage**

    ![advanced-maintain-database-version-1](../../../static/img/integration/xpos/setting/advanced-maintain-database-version-1.png)

2. The version currently in use appears under **Current Database** and is marked **Current Use** in **Available Versions**.

3. Select the required version from **Available Versions**

4. Click **Apply** to use the selected database version, or click **Cancel** to close without changes

5. To remove an unused version, select it and click **Delete Version**

    ![advanced-maintain-database-version-2](../../../static/img/integration/xpos/setting/advanced-maintain-database-version-2.png)

    :::note

    The current database version and the latest version are protected and cannot be deleted

    :::

#### Backup Database

1. Click **Backup Database → Manage**

    ![advanced-maintain-database-backup-1](../../../static/img/integration/xpos/setting/advanced-maintain-database-backup-1.png)

2. Enter or select a backup folder path.
3. Click **+ Add** to add the folder to **Configured Folder Paths**

    ![advanced-maintain-database-backup-2](../../../static/img/integration/xpos/setting/advanced-maintain-database-backup-2.png)

4. Click **Backup** to create a database backup in the selected folder

    ![advanced-maintain-database-backup-3](../../../static/img/integration/xpos/setting/advanced-maintain-database-backup-3.png)

5. The database zip file will be backup in the selected folder

    ![advanced-maintain-database-backup-4](../../../static/img/integration/xpos/setting/advanced-maintain-database-backup-4.png)

### Report Designer

Click **Advanced → Report Designer**

Each report template can be assigned its own printer

![advanced-report-designer-1](../../../static/img/integration/xpos/setting/advanced-report-designer-1.png)
![advanced-report-designer-2](../../../static/img/integration/xpos/setting/advanced-report-designer-2.png)

:::note

Select **Default Device** in the **Printer** field to print that report using the printer configured under **Hardware → Receipt Printer**

:::

## Shortcuts Configuration

Click **Shortcuts Configuration**

![shortcut-configuration-1](../../../static/img/integration/xpos/setting/shortcut-configuration-1.png)

| Section | Description |
| --- | --- |
| **Title Commands** | Configures commands displayed in the POS title area |
| **Action Buttons** | Configures action buttons available during transactions |
| **Payment Shortcuts** | Configures quick-access shortcuts for checkout payment methods |
| **Default Shortcuts** | Displays the standard list of system-default POS shortcuts |

### Presets

Use **Presets** to select the command layout used in the **Classic** Checkout screen

![shortcut-configuration-preset](../../../static/img/integration/xpos/setting/shortcut-configuration-preset.png)

| Preset | Title Commands | Action Buttons |
| --- | --- | --- |
| **Standard** | No preset title commands | **+1**, **-1**, **Quantity**, **Item Disc.**, **Price and UOM**, **Clear Bill**, **Hold Bill**, and **Hold Bill List** |
| **Complex** | **Clear Bill**, **Hold Bill**, **Hold Bill List**, **Search Bill**, **Print Last Receipt**, **Price Checker**, **Open Drawer**, and **Cash In/Out**. | **+1**, **-1**, **Quantity**, **Item Disc.**, **Price and UOM**, **Batch No.**, **Serial No.**, and **Item Template** |
| **Custom** | Displays the active commands configured in **Title Commands** | Displays the active buttons configured in **Action Buttons** |

### Configure Title Commands / Action Buttons

1. Select **Title Commands** or **Action Buttons**

    ![shortcut-configuration-action-1](../../../static/img/integration/xpos/setting/shortcut-configuration-action-1.png)

2. Click **+ Add** to create a new entry

    ![shortcut-configuration-action-2](../../../static/img/integration/xpos/setting/shortcut-configuration-action-2.png)

3. Enter the **Seq**, **Display Name**, and **Value**, select a **Function**, enter the **Shortcut Key**, and set **Active** status

    ![shortcut-configuration-action-3](../../../static/img/integration/xpos/setting/shortcut-configuration-action-3.png)

4. Click **Apply** to save the changes

    ![shortcut-configuration-action-4](../../../static/img/integration/xpos/setting/shortcut-configuration-action-4.png)

:::tip

- Click **- Remove** to delete an entry
- Use the **Up** or **Down** arrow to adjust the display sequence

:::

### Configure Payment Shortcuts

1. Select **Payment Shortcuts**

    ![shortcut-configuration-payment-1](../../../static/img/integration/xpos/setting/shortcut-configuration-payment-1.png)

2. Enter the **Shortcut Key** and set **Active** to enable or disable the shortcut on the POS screen

    ![shortcut-configuration-payment-2](../../../static/img/integration/xpos/setting/shortcut-configuration-payment-2.png)

3. Click **Apply** to save the changes

    ![shortcut-configuration-payment-3](../../../static/img/integration/xpos/setting/shortcut-configuration-payment-3.png)

:::note

- Press **Backspace** in the **Shortcut Key** field to remove an assigned shortcut
- A shortcut key can only be assigned to one command, action, or payment method

:::

### Export Default Shortcuts

1. Select **Default Shortcuts**

    ![shortcut-configuration-default-1](../../../static/img/integration/xpos/setting/shortcut-configuration-default-1.png)

2. Click **Export** to export the standard list of system-default POS shortcuts for reference

    ![shortcut-configuration-default-2](../../../static/img/integration/xpos/setting/shortcut-configuration-default-2.png)
    ![shortcut-configuration-default-3](../../../static/img/integration/xpos/setting/shortcut-configuration-default-3.png)

## About

### Location

Click **About → Location**

![about-location-1](../../../static/img/integration/xpos/setting/about-location-1.png)
![about-location-2](../../../static/img/integration/xpos/setting/about-location-2.png)

Click **Send Test Mail** to verify the email address configured for the location

| Section | Details |
| --- | --- |
| **Location Info** | Location code, description, email address, default project |
| **Terminal Info** | Terminal code, description, and last synchronisation time |

### Company

Click **About → Company**

![about-company-1](../../../static/img/integration/xpos/setting/about-company-1.png)
![about-company-2](../../../static/img/integration/xpos/setting/about-company-2.png)

| Section | Details |
| --- | --- |
| **Company Info** | Company logo, company name, old and new registration numbers, phone number, and address lines |
