---
sidebar_position: 9
---

# Firebase Settings

These settings will be used by your Flutter APP / Next JS web, and for the admin panel browser push notifications.

Go to **Settings → Firebase**. Fill in the Firebase web app values, your **Project ID**, and upload the **Firebase Service Account JSON File**. When a file has already been uploaded, a green **File Exists** badge is shown. Click **Submit** to save.

![Firebase Settings](../static/images/admin/firebase-settings-page.png)

| Field | What it is | Where to find it |
|---|---|---|
| **API Key** | Web app API key | [Web app configuration](#get-the-firebase-web-app-configuration) |
| **Auth Domain** | Web app auth domain | [Web app configuration](#get-the-firebase-web-app-configuration) |
| **Storage Bucket** | Web app storage bucket | [Web app configuration](#get-the-firebase-web-app-configuration) |
| **Messaging Sender ID** | Web app messaging sender ID | [Web app configuration](#get-the-firebase-web-app-configuration) |
| **App ID** | Web app ID | [Web app configuration](#get-the-firebase-web-app-configuration) |
| **Web Push Certificate Key (VAPID)** | Key used for browser push notifications | [Web Push certificate](#get-the-web-push-certificate-key-vapid) |
| **Project ID** * | Your Firebase project ID | [Firebase Project Id](#firebase-project-id) |
| **Firebase Service Account JSON File** | Private key file for your project | [Service Json File](#service-json-file) |

:::info
Fields marked with * are required. The web app values (API Key to VAPID) are used for admin panel browser push notifications.
:::

## Create a Firebase project

If you don't have a Firebase project yet:

1. Go to the [Firebase console](https://console.firebase.google.com/) and sign in with your Google account.
2. Click **Create a project** (or **Add project**).
3. Enter a project name, follow the steps on screen and click **Create project**.

## Get the Firebase web app configuration

The **API Key**, **Auth Domain**, **Storage Bucket**, **Messaging Sender ID** and **App ID** come from a Firebase **web app**.

1. In the Firebase console, open your project and click the **gear icon** next to *Project Overview*, then choose **Project settings**.
2. Stay on the **General** tab and scroll down to **Your apps**.
3. If you don't have a web app yet, click the **Web** icon (`</>`), enter an app nickname and click **Register app**.
4. Under **SDK setup and configuration**, choose **Config**. You will see a block like this:

   ```js
   const firebaseConfig = {
     apiKey: "AIzaSy...",
     authDomain: "your-project-id.firebaseapp.com",
     projectId: "your-project-id",
     storageBucket: "your-project-id.firebasestorage.app",
     messagingSenderId: "123456789012",
     appId: "1:123456789012:web:abcdef1234567890"
   };
   ```

5. Copy each value into the matching field in **Settings → Firebase** in the Admin Panel:

   | Firebase config | Admin Panel field |
   |---|---|
   | `apiKey` | API Key |
   | `authDomain` | Auth Domain |
   | `storageBucket` | Storage Bucket |
   | `messagingSenderId` | Messaging Sender ID |
   | `appId` | App ID |
   | `projectId` | Project ID |

:::tip
Copy only the value inside the quotation marks. Do not include the quotation marks or the comma.
:::

## Get the Web Push certificate key (VAPID)

1. In the Firebase console, open **Project settings** and go to the **Cloud Messaging** tab.
2. Scroll down to **Web configuration** and find **Web Push certificates**.
3. Click **Generate key pair**. If a key pair already exists, use the existing one.
4. Copy the **Key pair** value and paste it into **Web Push Certificate Key (VAPID)** in the Admin Panel.

## Firebase Project Id

![Firebase Project ID](../static/images/admin/firebase_project_id.png)

1. In the Firebase console, go to Project Settings
2. Go to > General where Project Id is given add that to Admin Panel in Settings > Firebase Setting.

## Service Json File

![Firebase Service File](../static/images/admin/firebase_service_file.png)

1. In the Firebase console, open Settings > Service Accounts.
2. Click Generate New Private Key, then confirm by clicking Generate Key.
3. Securely store the JSON file containing the key and upload in Admin Panel in  Settings > Firebase Setting. 

:::danger Keep the JSON file private
The service account JSON file gives access to your Firebase project. Do not share it, post it online or commit it to a public repository.
:::

Click **Submit** to save all the Firebase settings.
