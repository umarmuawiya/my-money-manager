MY MONEY MANAGER - PIN UPDATE

Replace/upload these files in the existing GitHub repository:
index.html
manifest.webmanifest
sw.js
icons/icon-192.png
icons/icon-512.png

Keep the icons folder. Do not delete other repository files.
The app retains the existing expense storage key: my_money_manager_v1.
First launch asks to create and confirm a 4-digit PIN and set a security question/answer. Forgot PIN uses the security answer. Five incorrect attempts cause a 30-second lock.

Security note: this is a client-side app lock, not device-level encryption. A technically capable person with access to the browser profile/source may bypass it. Expense data remains stored locally and is not uploaded by this update.
