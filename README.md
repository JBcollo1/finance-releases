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
