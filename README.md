<p align="center">
  <img src="images/logo.png" alt="Vehicle Finance logo" width="112">
</p>

<h1 align="center">Vehicle Finance</h1>

<p align="center">
  Daily collections, driver debts, repairs and expenses for commercial vehicle owners.<br>
  Works offline on Android and Linux. Your records stay encrypted on your own device.
</p>

<p align="center">
  <a href="https://github.com/JBcollo1/finance-releases/releases/latest/download/vehicle-finance-1.0.0-android.apk"><b>Download for Android</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/JBcollo1/finance-releases/releases/latest/download/vehicle-finance-1.0.0-linux-x64.deb"><b>Download for Linux</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/JBcollo1/finance-releases/releases/latest"><b>Latest release</b></a>
</p>

![Dashboard with today's takings, fleet status, outstanding debts and reminders](images/desktop/dashboard.png)

This repository holds the official application packages. The source code is kept in a private repository.

## What it does

Many vehicle owners hand a vehicle to a driver and expect a fixed amount for each working day. Payments arrive in parts, some days are lost to breakdowns, and drivers change. A notebook soon stops answering the simple questions: who still owes what, for which day, and what did the vehicle really bring in?

Vehicle Finance keeps that record. For every vehicle and every day it separates four things that are easy to mix up:

| | Meaning |
| --- | --- |
| **Expected** | The daily rate for a vehicle that has a driver. It is a target, not a debt. |
| **Confirmed** | You confirmed that the vehicle worked that day. The driver now owes this amount. |
| **Paid** | Money received and applied to that debt. |
| **Still owed** | What remains after payments and waivers. |

The application never turns a missing record into a debt. A driver owes money only after you confirm the day.

### Who it is for

- Owners of matatus, taxis, vans, pickups and similar vehicles with a daily target
- Managers who record payments for a small fleet
- An administrator who needs read-only reports from several owners, with each owner's permission

Amounts are in Kenya shillings and dates follow Nairobi time.

## Features

The screenshots come from version 1.0.0. Every name, registration and amount in them is invented.

### Daily collections

![Daily collections with confirmed, unassessed and broken-down vehicles](images/desktop/collections.png)

- See the whole fleet for any day, with what is expected, confirmed, paid and still owed
- Mark a vehicle as operating or not operating, and confirm several days together
- Collections run Monday to Saturday. Sundays, the public holidays you enter, and days off the road are left out
- Change a vehicle's daily rate from a chosen date without altering confirmed days

### Payments and driver debts

![Payments with totals and the balance of each driver](images/desktop/payments.png)

- Record full, partial and late payments, with an optional M-PESA reference. A repeated reference is refused
- Review where the money goes before it is saved. A surplus can clear older debts, oldest first, or stay unallocated
- Keep the debts of drivers who have left
- Waive all or part of a debt, with a reason, without counting it as cash
- Correct mistakes and see which other records are affected first

![Review of a payment before it is saved](images/desktop/payment-review.png)

### Vehicles and drivers

![Vehicle profile with its rate, driver, daily chart and history](images/desktop/vehicle-profile.png)

- Keep each vehicle's rate, driver and collection history together
- Replace a driver without losing who was responsible on earlier days
- Archive vehicles and drivers while keeping their records

### Maintenance and downtime

![Maintenance history and upcoming services](images/desktop/maintenance.png)

- Record servicing, breakdowns, repairs, accidents, tyre work and inspections
- Exclude the days a vehicle was off the road, after reviewing the effect on collections
- Plan the next service and see an estimate of the collections lost to downtime

### Expenses and suppliers

![Expenses with incurred, paid and outstanding totals](images/desktop/expenses.png)

- Record bills for repairs, parts, labour, tyres, insurance, licences and more, as one total or itemized
- Pay suppliers in instalments and see what is still payable
- Charge a driver for all or part of a repair they caused, separately from daily collections

### Calendar

![Financial calendar with the status of each day](images/desktop/calendar.png)

Find days that still need a status, and open any day to see each vehicle.

### Reminders

![Notifications with overdue collections and an expired inspection](images/desktop/notifications.png)

- Reminders for unconfirmed days, arrears, supplier bills, services, insurance, licences and inspections
- Snooze, dismiss or complete a reminder
- Device notifications use general text and never show names, vehicles or amounts

### Reports

![Monthly report with cash flow and a daily chart](images/desktop/reports.png)

- Reports by day, week, month, quarter, year or your own dates
- Compare vehicles, and review drivers, expenses, suppliers and maintenance
- Export to PDF, Excel or CSV
- Gaps in the records are shown, so an incomplete month is not mistaken for a poor one

### Existing records

Import vehicles, drivers, payments, expenses and other history from Excel or CSV templates. Each row is checked and reviewed before it is saved. You can also enter opening balances for debts that began before you installed the application.

### On a phone

The same features fit a narrow screen. These images show the phone layout, captured at phone size on a computer because the Android application blocks screenshots to protect your records.

| Dashboard | Collections | Payments | Vehicle |
| --- | --- | --- | --- |
| ![Phone dashboard](images/phone/dashboard.png) | ![Phone collections](images/phone/collections.png) | ![Phone payments](images/phone/payments.png) | ![Phone vehicle profile](images/phone/vehicle-profile.png) |

## Install

| Platform | Requirements | Package |
| --- | --- | --- |
| Android | Android 7.0 or later | [vehicle-finance-1.0.0-android.apk](https://github.com/JBcollo1/finance-releases/releases/latest/download/vehicle-finance-1.0.0-android.apk) (76 MB) |
| Linux | 64-bit Intel or AMD computer with Ubuntu, Debian or a related system | [vehicle-finance-1.0.0-linux-x64.deb](https://github.com/JBcollo1/finance-releases/releases/latest/download/vehicle-finance-1.0.0-linux-x64.deb) (12 MB) |
| Windows | Not available yet | |

Version 1.0.0 was tested on a Pixel 8a with Android 17 and on Ubuntu 26.04. Other devices and versions should work but have not been checked.

### Android

1. Open the download link on the phone, then open the downloaded file.
2. If Android asks, allow your browser or file manager to install applications.
3. Confirm the installation. Play Protect may scan the file first.

### Linux

```sh
cd ~/Downloads
sudo apt install ./vehicle-finance-1.0.0-linux-x64.deb
```

Open **Vehicle Finance** from the application menu, or run `vehicle-finance`. The computer needs a password store that supports Secret Service, such as GNOME Keyring.

### Check a download

`SHA256SUMS` in the [latest release](https://github.com/JBcollo1/finance-releases/releases/latest) lists the expected checksum of each package. On Linux, with the packages and that file in one folder:

```sh
sha256sum --ignore-missing -c SHA256SUMS
```

The Android package is signed with a certificate that has this SHA-256 fingerprint:

```text
E0:14:F8:CF:0F:F5:1F:C2:B4:57:13:2C:83:B4:F9:86:62:BA:D2:2A:D9:37:99:76:4F:8C:B4:83:90:BD:44:0D
```

### Updates

The application looks for a new version when it starts, at most once a day. You can also open **Security settings → Check for updates**. It accepts only release information signed with the Vehicle Finance release key, and checks each package before keeping it. Nothing is installed without your confirmation. Make a backup before you update.

## Get started

![First screen, with the recovery password and optional PIN](images/desktop/setup.png)

1. **Create your workspace.** Choose a recovery password of at least 16 characters. Write it down and keep it away from the device. A PIN is optional.
2. **Add a vehicle.** Enter its registration and the first day you want to track.
3. **Add a driver and a daily rate.** Assign the driver to the vehicle.
4. **Review the day.** In **Collections**, mark the vehicle as operating and confirm the amount.
5. **Record the payment.** Enter what you received and check the summary before saving it.
6. **Set up backups.** Open **Security settings → Backup and Recovery** and make the first one.

> [!IMPORTANT]
> Nobody can reset your recovery password. If you lose both the device and this password, the records cannot be recovered.

## Privacy and security

![Security settings](images/desktop/settings.png)

- **No account and no cloud database.** There is nothing to sign in to. Records stay on your device unless you make a backup, export a report or turn on delivery to a receiver.
- **Encrypted records.** The database and its backups are encrypted. The key is kept in the protected storage of Android or Linux.
- **Optional six-digit PIN.** With a PIN, the application locks when you leave it or stop using it, and repeated wrong attempts must wait longer. Without one, anyone using your unlocked device can open the records, so keep a screen lock.
- **Private screens on Android.** The system blocks screenshots of the application.
- **Little network use.** The application contacts GitHub to look for updates and sends no records with that request. GitHub sees your IP address, as with any download. Backup delivery is off until you set it up.

## Backups and administrator access

- Make a backup yourself or choose how often it happens. Scheduled backups run while the workspace is open.
- Each backup is encrypted and checked. Keep copies on another device.
- Restore on a new installation with the backup file and the recovery password that applied when it was made.
- Optionally, send a copy of each backup to a computer you trust over a private network. If that computer is off, the backup waits and is sent later. Its operator must set up the receiver and give you a private token.

**Administrator access** lets one trusted person open an owner's delivered backups and read the reports on a desktop computer. It starts only after the owner approves a pairing code.

> [!WARNING]
> Pair only with someone you trust. The administrator can read all of the workspace's records. Stopping delivery later does not take back copies they already have.

## Current limits

- One owner workspace per installation. Two devices do not synchronize with each other.
- M-PESA payments are typed in. The application does not connect to M-PESA.
- There is no driver login, GPS tracking or loan tracking.
- Reports show recorded cash flow and a limited operating result, not full accounting profit.
- Amounts are in Kenya shillings only, and the application is in English.
- Windows is not available yet.

## Questions

**Does it work without internet?**
Yes. Only update checks, downloads and backup delivery need a connection.

**Can I move to a new phone or computer?**
Yes. Make a backup, copy the file to the new device, install the application and choose **Restore from backup**.

**I forgot my PIN. What now?**
Choose **Forgot PIN?** on the lock screen and use your recovery password.

**Will uninstalling delete my records?**
On Android, yes, so make a backup and copy it off the phone first. On Linux, removing the package leaves the records in your home folder.

**Is the source code available?**
No. This repository contains only the released packages and this guide.
