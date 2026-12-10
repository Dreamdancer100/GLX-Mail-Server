🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 🖥️ GLX Mail Server

### Your own GLX Mail web application on your own server ☁️

*Self-hosted GLX Mail for users who want to operate the web application on their own Linux server. The installation can be automated with a Windows CMD tool or completed through a browser-based PHP setup page.* ⚡

![Type](https://img.shields.io/badge/Type-Self--hosted%20web%20application-0082C9)
![Trial](https://img.shields.io/badge/Free%20trial-14%20days-yellow)
![Server](https://img.shields.io/badge/Server-Linux-333333?logo=linux&logoColor=white)
![Monthly](https://img.shields.io/badge/Monthly-€2.99-2ea44f)
![Annual](https://img.shields.io/badge/Annual-€30.00-2ea44f)
![Made by](https://img.shields.io/badge/made%20by-Dreamdancer100-8b0000)

</div>

---

## ⬇️ Product information & license

👉 **[GLX Tools Shop – product overview](https://glx-tools.de/shopuebersicht/)** — current product information and license options.

GLX Mail Server is intended for users who have their own Linux server and want to install and operate the GLX Mail web application themselves.

---
## 📖 About GLX Mail Server

### Your own webmail, on your own server

GLX Mail Server is a webmail application that runs on your own web space or server. Upload one installer file (PHP), open it in the browser and follow the setup, or install it from Windows over SSH.

### In the browser and as an app

You and your users read and write mail in the browser or install GLX Mail as an app (PWA) on phones, tablets and PCs, without an app store. It works with any IMAP/SMTP mailbox such as web.de, GMX, Gmail or your own domains, with automatic server detection.

### Everything you need

Modern three-pane layout with folders, search, drafts and attachments with thumbnails; large photos are made smaller automatically. Push notifications on the phone, a calendar with CalDAV sync, subscriptions, reminders and calendar weeks, contacts with address suggestions. Mail can be read and written offline and is synced later.

### Secure and up to date

Updates inside the app are signed. 12 designs, German and English, the same features as GLX Mail for Windows. Free for 14 days, then a licence token.

---

## 📸 Overview & Screenshots

### 1️⃣ Login page

<p align="center"><img src="screenshots/01-login.jpg" alt="Login page" width="850"></p>

### 2️⃣ Main view with all accounts

<p align="center"><img src="screenshots/02-main-view.jpg" alt="Main view with all accounts" width="850"></p>

### 3️⃣ Inbox

<p align="center"><img src="screenshots/03-inbox.jpg" alt="Inbox" width="850"></p>

### 4️⃣ Calendar

<p align="center"><img src="screenshots/04-calendar.jpg" alt="Calendar" width="850"></p>

---

## ✨ Features

- ☁️ **Self-hosted:** Install GLX Mail Server on your own Linux server.
- 📮 **Web-based mail application:** Access the GLX Mail interface through your browser.
- 👥 **Address book:** Manage your contacts in the GLX Mail application.
- 📅 **Calendar:** Use the integrated calendar and manage appointments.
- 🧰 **Automated Windows installer:** A Windows CMD tool guides the installation and installs the required server components and extensions.
- 🌐 **Browser-based installation alternative:** Upload the PHP installation page and the ZIP package to your server, open the PHP page, enter the server and login details, and run the guided installation.
- 📚 **Installation instructions:** Both installation paths are documented with the distribution.

---

## 🛠️ Installation options

GLX Mail Server offers two installation paths:

### Option A — Windows CMD installation

Use the supplied Windows CMD installer. It automates the installation of GLX Mail Server and the required server extensions. Enter the requested server details when prompted and follow the installation steps.

### Option B — PHP setup page

1. Upload the supplied PHP setup page to your server.
2. Upload the GLX Mail Server ZIP package to the designated server folder.
3. Open the PHP setup page in your browser.
4. Enter the requested server and login details.
5. Follow the setup to install GLX Mail Server on your server.

Use the accompanying installation documentation for the exact folder names, prerequisites and configuration details for your server environment.

---

## 🧾 License options

GLX Mail Server is activated with a time-limited license that must be purchased again manually when you want to continue:

- **Monthly license: €2.99** — purchased manually for each month.
- **Annual license: €30.00** — purchased manually for one year.
- A reminder email is sent before the license expires.
- There is no automatic subscription renewal; the next term is purchased deliberately by the customer.

---

## 🔗 More about this product

👉 **[GLX Tools – Shop overview](https://glx-tools.de/shopuebersicht/)** — product details and license purchase.

For support: **info@glx-tools.de**

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

As of **GLX Mail Server 1.4.1** (09.12.2026).

### 🚀 Installation and operation

- 📄 **One single installer file** (`GLX-Mail-Installation-1.4.1.php`): upload it, open it in the browser; the wizard checks the server, unpacks GLX Mail, creates the data folder and then deletes itself.
- 🖥️ **Or from Windows**: the included program `GLX Mail Server.exe` installs via SSH.
- 📚 Guides in German and English are included.
- ✅ **Requirements**: PHP 8.1 or newer with the openssl, sodium, mbstring and iconv extensions.
- 🔄 **Signed updates** right in the app: nothing is installed without a valid signature. Settings and the data folder stay untouched, the old version is backed up first, the last 5 versions are kept.
- ☁️ Also available as the **GLX Mail Module** inside GLX Cloud.

### 👥 Users and administration

- 👤 Several users, each with their own mail accounts, contacts, calendars and backups; all passwords encrypted with the user's key.
- 🛠️ **Administration for admins**: create users, lock them, grant rights, send a password reset link, remove users; handle username requests; see and name connected Windows programs.
- 📝 New users are created by the admin, or they **register themselves** (can be switched off).
- 📬 **Hand out your own mailboxes** (with Plesk): people sign up for a trial, confirm by link and get an address on your domain. Protection without a Google captcha: slider puzzle, hidden trap field, minimum fill-in time, at most 3 requests per hour and IP, one trial per e-mail address. This is how GLX Mail Postfach runs as well.
- 📱 **Devices**: list of all signed-in devices, sign out each one individually.
- 🔑 Free 14-day trial, then unlock with a license token.

### 📱 In the browser and as an app

- 🌐 Runs in the browser – in **GLX Browser, Chrome, Edge, Firefox or Safari** – and can be installed as an **app (PWA)** with its own icon: on the PC via Edge or Chrome, on iPhone via Safari > "Add to Home Screen", on Android via Chrome.
- ✈️ **Offline**: folders and mails stay stored on the device; changes wait and are sent as soon as you are back online.
- 🔔 **Push notifications** for new mail and event reminders, encrypted by the server itself – the browser's push service only sees scrambled data.
- 👆 **Phone controls**: long-press opens the context menu; **swiping** left and right as well as swipe-and-hold can be set to Read/Unread, Delete, Move, Archive, Report spam, Important or Nothing.
- 🔳 **QR code**: sign in a device with one scan.
- 📲 **Share on iPhone**: photos and documents from the share menu end up as attachments in a new mail ("Share with GLX Mail" shortcut).

### ✉️ Mail

- 📮 Any number of **IMAP/SMTP accounts** per user. Servers are found automatically: built-in table for 13 providers (web.de, GMX, Gmail, T-Online, Outlook, Yahoo, iCloud, AOL, freenet, Arcor, Posteo, mailbox.org, IONOS), otherwise provider autoconfig, the Thunderbird database, MX and SRV records.
- 🧭 Three columns, search, drag into folders, multi-select, undo after delete and report spam, create, rename and delete folders, folder subscriptions.
- 📎 Attachments with thumbnails; large photos are shrunk when sending.
- ✍️ Signatures, text snippets, mail background, 6 GIF templates and **KLIPY GIF search** (the admin enters the key), spell check in 19 languages.
- 🌍 **Translation** into **31 languages**: free without a key via MyMemory, with a key via DeepL or Google Cloud Translation.
- 🖼️ Images from the internet: never, only for trusted senders, or always.
- 📄 Import and export EML.

### 📅 Calendar

- 🗓️ Upcoming, Month, Week and List views, with calendar weeks.
- ☁️ Your own calendars, **Nextcloud, iCloud and CalDAV**, subscriptions via an `.ics` link, import of `.ics` files, birthdays from the address book, recurring events and time zones.
- 🔔 Two reminders per event with **20 sounds** (the same as in GLX Mail for Windows), also as push to your phone.
- 🗓️ The calendar is also available as a **separate app** (GLX Kalender) with its own icon.

### 👥 Address book

- Name, company, position, several e-mail addresses, phone numbers and postal addresses, birthday, website, note, groups and contact picture.
- **Import**: vCard from Outlook, Apple, Google, Thunderbird and phones, CSV from Outlook, Google and Thunderbird, LDIF from Thunderbird. **Export** as vCard 4.0 with pictures.

### 🛡️ Spam, security and backup

- 🚫 **Report spam to GLX Mail Guard** (Nextcloud app or GLX Cloud): the address or the whole sender server goes onto the shared block list of GLX Mail Guard and GLX Spam Guard.
- 🔍 **GLX Security Check** for e-mail addresses and links (CERT Polska, Phishing.Database, optionally Google Web Risk).
- 💾 **Backup** per user hourly, daily, weekly or monthly; the last 5 backups are kept, and each mail is stored only once, encrypted, on the server. Open a backup and restore mails.

### 🎨 Designs and language

12 designs: **GLX Neon · Dark · Light · Black · Ocean · Forest · Sunset · Ruby · Sand · Lavender · Silbermuschel · High contrast** – interface in German and English, text and icons enlargeable up to 200 %, 3D icons in the header.

<details>
<summary>⚙️ All 20 settings sections</summary>

Design · Readability · Mail accounts · Signatures · Text snippets · Phone and devices · Notifications · Calendar · Offline and security · Trusted senders · Spam and Mail Guard · GLX Security Check · Backup · User account · Administration* · KLIPY GIF search* · Translation* · License · Help and what's new · About GLX Mail

\* admins only

</details>

### 🔗 How the three work together

| | GLX Mail Server | GLX Mail Postfach | GLX Mail for Windows |
|---|---|---|---|
| What | Webmail on **your** server | **your account** on the GLX Mail Server run by GLX Tools | Mail program on your PC |
| Who runs the server | you | GLX Tools | – (runs locally, connects to a server or mailbox if you like) |
| Access | Browser and app | Browser and app | Windows program |

- 🔄 [GLX Mail for Windows](https://github.com/Dreamdancer100/GLX-Mail-Windows) links up with the server: mail accounts, contacts, calendars and shared settings move back and forth, and with a **QR code** your phone gets GLX Mail from the server as an app.
- ☁️ [GLX Mail Postfach](https://github.com/Dreamdancer100/GLX-Mail-Postfach-Mailbox-) is exactly this web application, run for you by GLX Tools – with your own address `name@post.glx-tools.de`.
- 🧩 Same designs, same sounds, same address book and calendar format everywhere.
<!-- glx-inhalt:end -->

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Mail Server belongs to these GLX program groups:

**GLX Mail & spam protection** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-mail&type=repositories)
- [GLX Mail Windows](https://github.com/Dreamdancer100/GLX-Mail-Windows) – mail client for Windows with calendar and address book
- [GLX Mail Postfach](https://github.com/Dreamdancer100/GLX-Mail-Postfach-Mailbox-) – your own GLX mailbox with calendar, address book and backup
- [GLX Mail Guard](https://github.com/Dreamdancer100/GLX-Mail-Guard) – Nextcloud app: one block list for all mail accounts
- [GLX MailGuard Server](https://github.com/Dreamdancer100/GLX-MailGuard-Server) – self-hosted spam and mail protection for your mail server
- [GLX Spam Guard](https://github.com/Dreamdancer100/GLX-Spam-Guard) – spam filter for Windows with block and allow lists
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud app that keeps Nextcloud Mail up to date

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann.
All rights reserved.

GLX Mail is proprietary commercial software.
No open-source license is granted.

The software may only be used under the
applicable license purchased through GLX Tools.

This repository contains product documentation
and screenshots. All rights to these materials
are reserved by their respective copyright holders.

GLX Mail Postfach is a hosted commercial service from GLX Tools. The applicable usage rights are defined by the license purchased through the GLX Tools shop. This repository provides product documentation and screenshots.

---

<div align="center">

Made with ❤️ by **Dreamdancer100**

</div>
