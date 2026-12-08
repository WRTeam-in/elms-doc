---
sidebar_position: 8.5
---

# Notification Settings

Go to **Settings → Notification Settings**. From here you control which notifications eLMS sends, whether each one goes out as a **Push** notification, an **Email**, or both, and what the message says.

Notifications are split into four tabs by who receives them. The number next to each tab name is how many notifications it holds.

| Tab | Who receives it |
|---|---|
| **Admin** | Admins, for example new instructor applications, course publish requests, withdrawal requests, refund requests and contact messages. |
| **Instructor** | Instructors, for example application approved or rejected, course approved or declined, and account suspended. |
| **Learner** | Learners, for example welcome, order confirmed, refund and withdrawal updates, and assignment results. |
| **Broadcast** | Large audiences, for example a new course or specialization published, and live class scheduled or started. |

:::note
Push notifications need Firebase to be set up. See [Firebase Settings](./firebase-settings.md). Email notifications need a working mail setup. See [Email Configuration](./email-configuration.md).
:::

## Notification list

![Notification Settings - Admin](../static/images/admin/notification-settings-admin.png)

Each tab shows a table with these columns:

- **ID** – a short code for the notification (A for Admin, I for Instructor, L for Learner and B for Broadcast, followed by a number).
- **Notification** – the name, with the current title and message below it. Small language badges (for example **HI**, **AR**) show the languages in which the template has been edited.
- **Sent to** – the audience that receives it.
- **Push** – switch on or off to send this notification as a push notification.
- **Email** – switch on or off to send this notification as an email.
- **Action** – the edit icon opens the template editor.

Use the dropdown above the table to filter the list:

- **All notifications**
- **Push turned off** – notifications whose push is disabled.
- **Email turned off** – notifications whose email is disabled.
- **Edited templates** – notifications whose text you have changed from the default.

Use **Search** to find a notification by name, and the refresh button to reload the table.

:::info Admin tab
For admin notifications, **Push** sends to both the admin panel notification list and the browser push. To receive admin emails in a real inbox, change a placeholder admin email such as `admin@gmail.com` to a real email address.
:::

### Instructor and Learner tabs

![Notification Settings - Instructor](../static/images/admin/notification-settings-instructor.png)

![Notification Settings - Learner](../static/images/admin/notification-settings-learner.png)

These tabs work the same way. Switch **Push** and **Email** on or off for each notification, or click the edit icon to change its text.

### Broadcast tab

![Notification Settings - Broadcast](../static/images/admin/notification-settings-broadcast.png)

Broadcast notifications go to large audiences, so they are **push only**. A dash (**—**) in the **Email** column means email is not available for that notification. The exception is the live class notifications, where email goes only to enrolled learners.

## Edit a notification

Click the edit icon on any row to open its template.

![Edit Notification](../static/images/admin/notification-settings-edit.png)

### Language tabs

The tabs at the top (English, Arabic, French, Hindi and so on) let you write the notification in each language the system supports. A coloured dot shows which languages already have their own text.

### Push notification

Under **Admin notification list & browser push** (or the push section for that audience):

- **Enabled** – turn the push notification on or off.
- **Title** – the heading (up to 60 characters).
- **Message** – the message body (up to 180 characters).

### Email

Under **Email**:

- **Enabled** – turn the email on or off.
- **Subject** – the email subject line.
- **Body** – the email content, written in a rich text editor with formatting options.
- **Button Text** – the label of the button in the email (up to 60 characters). Leave it empty to send the email without a button.

Every email automatically starts with a greeting (**Hi** followed by the recipient's name, using `{recipient_name}`) and ends with the standard footer, so you don't need to add them.

### Variables

The **Variables** panel lists placeholders you can use in the title, message, subject and body. Click a variable to insert it where your cursor is. When the notification is sent, each placeholder is replaced with real data.

- **For this notification** – variables that only apply to this notification, for example `{instructor_name}`, `{instructor_type}` and `{instructor_email}`.
- **Available everywhere** – `{app_name}`, `{recipient_name}`, `{support_email}` and `{site_url}`.

### Live preview and test

The **Live preview** panel shows how the push notification and email will look, using sample data. Use **Send test push** and **Send test email** to send yourself a test before saving.

### Save or reset

- **Save** – saves your changes.
- **Reset to default** – restores the original title, message and email text.

Use **Back** at the top right to return to the list.
