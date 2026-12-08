---
sidebar_position: 9.5
---

# Module Management

Module Management lets the admin add optional features (modules) to the panel without touching the core files. At the moment the available modules are additional **payment gateways**: **Cashfree Payment Gateway** and **Payu India Payment Gateway**.

![Module Management](../../static/images/admin/module-management.png)

Each module has its own card showing the module name and category, a status badge (**Not installed** or **Code verified**), and three install steps: **Validate**, **Upload** and **Configure**. The **Refresh** button at the top reloads the list and the status of every module.

### Purchase a Module

Modules are bought from the WRTeam marketplace: [Cashfree Payment Gateway](https://marketplace.wrteam.in/products/cashfree-add-ons) and [Payu India Payment Gateway](https://marketplace.wrteam.in/products/payu-add-ons). The **Buy this module** link on each card opens the same page. After the purchase you receive a **purchase code** and the module **ZIP file**. Each module has its own purchase code.

### Validate

![Module - Validate](../../static/images/admin/module-validate.png)

Enter the **Purchase Code** on the module card and click **Validate**. The code is checked once and stored encrypted.

### Upload

![Module - Upload ZIP file](../../static/images/admin/module-file-upload.png)

Once the code is accepted, the badge changes to **Code verified** and the card moves to the **Upload** step. Choose the module ZIP file in the **Module ZIP File** box and click **Install module**. Only the official package of that module is accepted.

### Configure

![Module - Configure](../../static/images/admin/module-configure.png)

After installation the card moves to **Configure**, shows the module version, and gets an **Enable** switch. Enter the gateway details and click **Save**, then turn on **Enable** to start using the gateway. The **Webhook URL** is generated for the site and can be copied with the copy icon to add in the gateway's dashboard. The fields differ for each gateway:

- **Cashfree Payment Gateway** – App ID, Secret Key, Currency (ISO 4217, for example INR), Mode, and Webhook URL.
- **Payu India Payment Gateway** – Client ID, Client Secret, Merchant ID, Mode, Transaction Currency (ISO 4217, for example INR), and Webhook URL.

Secret fields have an eye icon to show or hide the value.

### Upgrade a Module

![Module - Upgrade](../../static/images/admin/module-update.png)

When a newer version of a module is released, click **Upgrade** on the module's Configure step. Enter the purchase code, choose the ZIP file of the newer version in the **Module ZIP file** box and click **Upgrade module**. The saved settings are kept during the upgrade, and **Back** returns to the Configure step without upgrading.
