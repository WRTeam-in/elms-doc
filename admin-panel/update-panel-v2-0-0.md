---
sidebar_position: 15
sidebar_label: Update to v2.0.0
---

# How to Update Panel to Version 2.0.0

:::danger Read this first
For v2.0.0 you must **first run the System Update** from the admin panel, and **then replace the `vendor/` folder**. Complete both steps, in this order.

Doing them in the wrong order, or skipping the `vendor/` replacement, may cause application errors.
:::

## Overview

| Step | What you do |
|---|---|
| [Step 1](#step-1--backup-your-existing-server-files) | Back up your existing server files and database. |
| [Step 2](#step-2--run-the-v200-system-update) | Run the System Update from the admin panel. |
| [Step 3](#step-3--replace-the-vendor-folder) | Replace the `vendor/` folder. |
| [Final verification](#final-verification) | Check that everything works. |

---

## Step 1 — Backup your existing server files

:::warning Important
Before making any changes to your hosted server, take a **complete backup** of your existing eLMS installation.
:::

We strongly recommend keeping a backup of:

- The current `vendor/` folder
- Your database

The backup lets you restore the previous version if the update runs into any unexpected issue.

---

## Step 2 — Run the v2.0.0 System Update

1. Open your eLMS **Admin Panel**.
2. Log in using your administrator account.
3. Go to **Settings → System Update**.
4. Enter your purchase code, upload the v2.0.0 update package ZIP and click **Update**.
5. Wait for the system update to finish.

![Before update - System Update page showing v1.5.0](../static/images/admin/before-update.png)

Before the update, the **System Update** page shows your current version in the **Current Status** card (for example **v1.5.0**). Enter your purchase code, upload the update package ZIP in the **Update Package (.zip)** box and click **Update**.

:::caution
Do **not** close the browser or interrupt the update while it is running.
:::

For the full System Update page description, see [Settings → System Update](/features/admin-panel/settings#system-update).

### What you will see after the update

![After update - fatal error until the vendor folder is replaced](../static/images/admin/after-update.png)

Once the update finishes, the panel will show a **Fatal error** page like the one above (for example *Call to undefined method ... preventRequestForgery()*). This is expected. The new application files are now in place, but the old `vendor/` folder still has the previous version's libraries, so the app cannot start.

Do not try to fix this error in any other way. Continue with Step 3 and replace the `vendor/` folder, which resolves it.

---

## Step 3 — Replace the vendor folder

After the system update has finished, replace the `vendor/` folder with the one provided for v2.0.0 in the **Update v2.0.0** folder of your download package. It contains:

- `vendor.zip`

### 1. Upload the ZIP file

Upload `vendor.zip` to the **root directory** of your existing eLMS installation. For example:

```text
/path/to/elms/
```

### 2. Delete the old folder

Before extracting the ZIP file, delete the existing `vendor/` folder from your server:

```text
vendor/
```

:::danger Do not delete your .env file
Your `.env` file holds your environment configuration. Do **not** delete or replace it.
:::

### 3. Extract the ZIP file

Extract `vendor.zip` **directly into your application root directory**.

### 4. Check the folder structure

After extraction, verify that this structure exists:

```text
/path/to/elms/
├── vendor/
├── .env
└── ...
```

Make sure the folder was extracted correctly and is **not nested inside another directory**. For example, `/path/to/elms/vendor/vendor/` or `/path/to/elms/vendor/autoload.php` missing is a sign of a wrong extraction.

### 5. Open the panel again

Reload your admin panel and log in. The **System Update** page now shows the new version in the **Current Status** card, and the version in the page footer is updated as well.

![After replacing the vendor folder - System Update page showing v2.0.0](../static/images/admin/after-replace-file.png)

---

## Final verification

After both steps are complete, check the following:

- [ ] Admin Panel is accessible.
- [ ] Website is accessible.
- [ ] Login and logout are working.
- [ ] Listings are loading correctly.
- [ ] Images and files are loading correctly.
- [ ] API requests are working correctly.
- [ ] Database operations are working correctly.
- [ ] No PHP or Laravel errors are displayed.
- [ ] System Update shows the correct version: **v2.0.0**.

---

## Important notes

:::danger Do not delete .env
Do **not** delete this file:

```text
.env
```

Your existing environment configuration must remain unchanged unless the v2.0.0 update documentation specifically tells you otherwise.
:::

- **Do not** replace the entire application directory blindly.
- Only replace the files and folders specifically mentioned in this update guide.
- **Always take a backup before starting the update.**
