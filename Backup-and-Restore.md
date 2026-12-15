Backup and Restore

Panam stores your financial records in your browser on your device. A backup gives you a separate copy that you can keep or transfer to another device.

Important: Panam does not automatically upload your records to cloud storage. You must create and save or share a backup yourself.

1. Create a backup

1. Open Panam.
2. Go to More → Backup.
3. Select Save backup file.
4. Save the generated JSON file somewhere you can find later.

The backup file is named using the date it was created. For example:

"panam-backup-YYYY-MM-DD.json"

The backup contains Panam's saved app data, including transaction entries and savings movements. The app-lock setting is excluded from the backup.

2. Share a backup

1. Open More → Backup.
2. Select Share backup.
3. Choose an available sharing destination, if your browser and device support file sharing.

You can use a file-storage service or send the file to another device. Sharing availability depends on the browser and device.

If file sharing is unavailable, use Save backup file instead.

3. Restore a backup on another device

To move your Panam records to a new phone or browser:

1. On your old device, open More → Backup.
2. Select Save backup file.
3. Transfer the saved JSON file to your new device.
4. Open Panam on the new device.
5. Go to More → Backup → Import backup.
6. Select the backup file.
7. Review the import summary and select Import.

Panam checks the file and displays the number of entries and savings movements to be added. Records already present are skipped. Records with invalid dates or amounts are also skipped.

Keep your original backup file until you have checked the imported records on the new device.

4. Import a CampusCash backup

Panam also supports importing CampusCash backups.

1. Open More → Backup → Import backup.
2. Select your CampusCash backup file.
3. Review the import summary.
4. Choose whether the imported entries should be assigned to Bank / UPI or Cash.
5. If the backup contains a protected savings wallet, you can provide its wallet PIN to import those savings movements.
6. Select Import.

If the wallet PIN does not work, Panam displays an error. You can correct the PIN or leave the field empty to import without that wallet.

Panam skips entries that are already present and reports records skipped because of invalid dates or amounts.

5. Export records as CSV

CSV export is intended for viewing or working with transaction entries in spreadsheet applications.

1. Open More → Backup.
2. Select Export CSV.
3. Save the generated CSV file.

The CSV contains these columns:

- Date
- Type
- Name
- Category
- Amount
- Account

CSV export includes income and expense entries only. It does not include Savings movements.

CSV export and a full JSON backup serve different purposes. Use the JSON backup when you want to restore Panam data.

6. Backup reminders

Panam provides optional reminders to create a backup.

Go to More → Backup → Remind me to back up and choose:

- Every 2 weeks
- Every 4 weeks
- Off

These reminders do not create or upload backups automatically. You still need to open the Backup section and save or share a backup yourself.

7. Protect your backup files

Panam's backup files are readable. Anyone who can access a backup file may be able to read the financial information stored in it.

- Keep backup files private.
- Avoid sharing them through public links.
- Store them somewhere you can access when changing devices.
- Remember that deleting records from Panam does not automatically delete copies of backup files saved elsewhere.

8. Important data-loss warning

Panam stores its data in your browser on your device. Clearing the browser's site data can erase your Panam records.

You may also lose access to locally stored records when changing devices or browsers without transferring a backup.

Create backups periodically and verify that your saved file is available before clearing browser data or changing devices.

---

Related pages

- "Getting Started" (Getting-Started)
- "Features" (Features)
- "Privacy and Data" (Privacy-and-Data)

"Open Panam" (https://nikhil-d-crypto.github.io/panam/)