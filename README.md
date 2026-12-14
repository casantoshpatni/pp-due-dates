# pp-due-dates

Official due-date update file for **Patni and Patni, Chartered Accountants** (Maharashtra).

`due-date-updates.json` lists changes to statutory due dates — extensions, withdrawals of extensions and permanent rule changes — notified by CBIC / GSTN, CBDT, MCA, the Maharashtra GST Department (Profession Tax) and EPFO / ESIC. Each entry names the notification, circular or press release it comes from and links to it.

This repository is public. It holds **only statutory due-date information** – never client names or any client data.

## How it is used

The firm's office tool, *Patni and Patni Office Manager* (a single HTML file), reads `due-date-updates.json` from this repository whenever a partner or manager opens it with internet access. It applies the changes to its built-in due-date rules and lists each change with its notification. Entries of type `info` are shown but not applied.

The file is checked against the official sources twice a week (Monday and Thursday) and updated here; the `checked` field shows when the last check ran.
