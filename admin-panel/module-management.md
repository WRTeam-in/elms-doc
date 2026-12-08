---
sidebar_position: 10.5
---

# Module Management

Module Management lets you add optional features (modules) to your eLMS panel without touching the core files. At the moment, the modules available are additional **payment gateways**.

Go to **Module Management** in the left menu.

![Module Management](../static/images/admin/module-management.png)

## Module cards

Each module has its own card showing:

- **Module name and category** – for example *Cashfree Payment Gateway* and *Payment Gateway*.
- **Status badge** – **Not installed** until the module has been set up.
- **Progress steps** – the three steps to install it: **Validate**, **Upload** and **Configure**. The current step is highlighted.

Use the **Refresh** button at the top right to reload the list and update the status of every module.

### Available modules

| Module | Category | Purchase |
|---|---|---|
| **Cashfree Payment Gateway** | Payment Gateway | [Buy on the marketplace](https://marketplace.wrteam.in/products/cashfree-add-ons) |
| **Payu India Payment Gateway** | Payment Gateway | [Buy on the marketplace](https://marketplace.wrteam.in/products/payu-add-ons) |

## Install a module

Each module is purchased from the WRTeam marketplace. After you buy it, you receive a **purchase code** and the module **ZIP file**. Use them in the steps below: purchase the module, then follow the **Validate**, **Upload** and **Configure** steps shown on its card.

### Step 1: Purchase the module

Buy the module you need from the marketplace:

- [Cashfree Payment Gateway](https://marketplace.wrteam.in/products/cashfree-add-ons)
- [Payu India Payment Gateway](https://marketplace.wrteam.in/products/payu-add-ons)

**Cashfree Payment Gateway add-on on the marketplace**

![Cashfree add-on on the marketplace](../static/images/admin/marketplace-cashfree.png)

**Payu India Payment Gateway add-on on the marketplace**

![Payu India add-on on the marketplace](../static/images/admin/marketplace-payu.png)

On the product page, click **Add to Cart** or **Buy Now** and complete the checkout.

You can also click **Buy this module** on the module's card, which opens the same page. After the purchase you get your **purchase code** and the module **ZIP file**.

### Step 2: Validate the purchase code

![Module - Validate](../static/images/admin/module-validate.png)

On each module card, the first step is **Validate**. The card shows a **Not installed** badge.

1. Enter your **Purchase Code** in the field.
2. Click **Validate**.

:::info
Your purchase code is checked once and stored encrypted.
:::

### Step 3: Upload the ZIP file

![Module - Upload ZIP file](../static/images/admin/module-file-upload.png)

Once the purchase code is accepted, the badge changes to **Code verified**, the **Validate** step gets a green tick and the card moves to the **Upload** step.

1. In the **Module ZIP File** box, choose the module ZIP file you received with your purchase, for example `cashfree-payment-gateway-1-0-0.zip` or `payu-india-payment-gateway-1-0-0.zip`.
2. Click **Install module**.

:::note
Only the official package of that module is accepted. A ZIP file of a different module will be rejected.
:::

### Step 4: Configure the module

![Module - Configure](../static/images/admin/module-configure.png)

After the module is installed, all three steps show a green tick and the card moves to **Configure**. The module version (for example **v1.0.0**) is shown under the module name, and an **Enable** switch appears at the top right of the card.

Fill in the gateway details, then click **Save** and turn on the **Enable** switch to start using the gateway.

#### Cashfree Payment Gateway

| Field | Description |
|---|---|
| **App ID** | Your Cashfree App ID. |
| **Secret Key** | Your Cashfree Secret Key. Click the eye icon to show or hide it. |
| **Currency** | Currency code in ISO 4217 format, for example `INR`. |
| **Mode** | Choose **Live** for real payments. |
| **Webhook URL** | Read-only URL generated for your site. Click the copy icon and add it as the webhook URL in your Cashfree dashboard. |

#### Payu India Payment Gateway

| Field | Description |
|---|---|
| **Client ID** | Your PayU Client ID. |
| **Client Secret** | Your PayU Client Secret. Click the eye icon to show or hide it. |
| **Merchant ID** | Your PayU Merchant ID. |
| **Mode** | Choose **Live** for real payments. |
| **Transaction Currency** | Currency code in ISO 4217 format, for example `INR`. |
| **Webhook URL** | Read-only URL generated for your site. Click the copy icon and add it as the webhook URL in your PayU dashboard. |

#### Buttons

- **Save** – saves the gateway details.
- **Enable** switch – turns the gateway on or off. Turn it on only after saving valid details.
- **Upgrade** – opens the upgrade screen, described below.

:::tip
Your Webhook URL is created from your own domain, so copy it from your panel instead of typing it.
:::

## Upgrade a module

![Module - Upgrade](../static/images/admin/module-update.png)

When a newer version of a module is released, click **Upgrade** on the module's **Configure** step. The upgrade screen asks for:

1. **Purchase code** – enter your purchase code again.
2. **Module ZIP file** – click the box and choose the ZIP file of the **newer version** of the module.
3. Click **Upgrade module**.

Your saved settings are kept during the upgrade. Use **Back** to return to the Configure step without upgrading.

## Notes

- Each module is validated with its **own** purchase code.
- Take a backup of your files and database before installing a module.
