# Bunk Balance

An attendance calculator for Delhi University. It answers the question a percentage does not: what mark am I heading for, and how many classes can I still miss.

## What it is

Bunk Balance tracks attendance subject by subject and turns it into the number that actually counts, the DU attendance mark. Lectures are scored out of 6 and tutorials out of 5, inside an internal assessment of 30. For every subject you see the percentage, the mark it earns today, and how many more classes you can miss and stay in that slab. Add the classes you have left in the semester and it also tells you where you would finish if you attended all of them.

Classes are marked on a calendar. Tap a date, mark what happened, and the totals follow. Every mark is kept as a dated record you can read back, change or undo. Past dates default to note only, so logging a class you missed two months ago does not quietly rewrite numbers you have already given the college.

## Who it is for

Delhi University undergraduates on the UGCF-2022 slabs who want to know where they stand before the shortfall notice arrives. It assumes the DU slabs. It needs no account and no login, and once the file is open it works with the connection off.

## How to open it

Open `index.html` in any browser, on a phone or a computer. Nothing to install and nothing to compile. If GitHub Pages is on for this repo, the same file is served at the Pages link.

## What it stores, and where

Everything you enter stays in your browser's local storage on that device. Nothing is sent anywhere: no server, no account, no analytics. That has a few consequences worth knowing:

- Your data is per browser. Another browser, or another phone, starts empty.
- Clearing site data, or browsing in private mode, can wipe it. Keep a backup code.
- Replacing the app file with a newer version does not touch your data, because your data lives in the browser and not in the file.

## Backup and restore

Open the ☰ menu, go to Backup & restore, and tap Save everything. You get a readable code: plain text listing your subjects, their attended and held totals, every dated record and your weekly timetable. Paste it into your notes or anywhere you keep things. To bring it back, paste the code into the same screen. The app checks it, shows what it is about to replace, and waits for you to confirm. One code moves a whole semester to a new phone.

## The two guides

The ☰ menu holds two short guides. Setting up is the once-a-semester job: add a subject with its current totals, mark which weekdays each class happens, and make a backup. Day to day is a practice run on a sample subject: read a mark, mark a class, undo a wrong tap, leave a note. Each step outlines the control it is talking about and dims everything else, so there is one thing to look at. Either guide can be skipped at any point.

## One caveat

The slabs are Delhi University's, from UGCF-2022: 67, 70, 75, 80 and 85 per cent. Below 67 the app says so and leaves the call to your college. If you are not at DU, or your college sets its own attendance rules, read the marks as a guide and check your notice.

## How it is built

One HTML file. React and the styles are inlined when the file is built, so what you open is the whole app: no dependencies, no network requests, no server. The data model is deliberately plain: subjects with attended and held counts, and a flat list of dated records. That is why the backup code is readable by a person, and why the app is easy to change.
