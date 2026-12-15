Features

Panam brings everyday money tracking, monthly planning, and data management into one mobile-friendly application. This page describes the features currently implemented in the application.

1. Money tracking

Panam separates money into three balances:

- Cash in hand — money recorded as physical cash.
- Bank / UPI — money recorded as available through bank or UPI-related balances.
- Savings — money kept separately from everyday spending balances.

Cash and Bank / UPI together make up Left to spend. Savings is excluded from this amount.

Money in and Money out

Use the + button to record an income or expense.

Each entry can include details such as its name, amount, category, date and account used. Panam also suggests the category previously used for an entry with the same name.

Moving money

The Money section includes a Move money action for recording movements between balances.

Find it under More → Your money → Money → Move money.

Moving money is provided separately from recording ordinary income and expenses.

2. Home

Home provides a summary of the current money situation.

It displays:

- Left to spend.
- Cash in hand.
- Bank balance.
- Money in.
- Money out.
- Monthly budget progress, when a budget is set.
- Recent entries.

The Home screen can also display backup reminders, upcoming repeating expenses and card-expiry reminders when applicable.

Select See all in Recent entries to open Activity.

3. Overview

Overview turns recorded entries into a monthly summary.

Use the previous and next month arrows to view earlier months. The current month is the latest month available.

The Overview contains four sections:

Where it went

A category breakdown of recorded expenses. The chart displays the largest five categories separately and combines any remaining categories into Other categories.

Day by day

A daily view of recorded spending, including the highest-spending day and average spending per day.

Cash and Bank / UPI

A comparison of recorded spending from Cash and Bank / UPI.

Where it came from

A category breakdown of recorded income.

If there is no recorded activity for the selected month, Panam displays an empty state instead of a chart.

4. Activity

Activity provides access to recorded entries.

You can filter the list by:

- All
- Cash
- Bank / UPI

Select an entry to open its editing interface. The list also supports loading additional entries when needed.

5. Budget

Panam allows users to set a monthly spending budget.

The Budget section includes:

- Monthly budget amount.
- Spending progress.
- Remaining budget or overspending information.
- Spending breakdown by category.

Budget history

When you change the budget, the change applies from the current month. Earlier months retain their previously recorded budget.

Carry over leftover money

This setting controls whether leftover budget money carries into the following month.

- Off: Each month starts fresh.
- On: Leftover money can be carried forward.

Monthly recap

When enabled, Panam can show a summary of the previous month at the start of a new month.

The recap can include money in, money out, savings movements, budget status and the category with the highest spending.

6. Categories

Panam supports separate categories for expenses and income.

Open More → Your money → Categories.

You can:

- Add a category.
- Rename a category.
- Merge categories.
- Delete a category.

When a category is renamed or merged, Panam updates matching existing entries. New entries can also reuse the last category selected for the same entry name.

7. Repeating expenses

Repeating expenses help track payments that occur regularly.

Open More → Your money → Repeating expenses.

Each repeating expense can include:

- Name.
- Amount.
- Category.
- Payment account (Cash or Bank / UPI).
- First or next due date.
- Type: Subscription or Bill or instalment.

Panam displays separate monthly totals for subscriptions and bills or instalments.

Automatic entry creation

A repeating expense is added to Activity on its due date when Panam is opened. If previous due dates have passed, the application can fill in the missed entries.

These entries are not created by a background scheduling service.

Upcoming reminders

You can choose to receive an in-app reminder:

- Off
- 1 day before
- 3 days before
- 7 days before

Upcoming reminders appear on Home when you open Panam.

8. Wallet and cards

Open More → Your money → Wallet and cards.

Panam supports recording:

- Credit cards.
- Debit cards.
- Card names and last four digits.
- Optional expiry dates.

For credit cards, the application tracks recorded spending and the amount due. You can mark a card bill as paid and record whether the payment came from Cash or Bank / UPI.

Credit card spending is counted as spent when recorded, while the cash or bank balance changes when the bill is marked as paid.

Only the last four card digits are retained.

Panam can also show an expiry reminder on Home when a card's expiry date is approaching.

9. Backup, import and export

Open More → Backup and privacy → Backup.

Available actions include:

- Save backup file.
- Share backup.
- Export CSV.
- Import backup.

Backup files

Panam creates a backup file containing application data. The file can be saved or shared for safekeeping.

Import

Panam accepts its own backup files and Campus Cash backups.

During import, entries already present are skipped. The import screen also shows the entries to be added and any records skipped because of invalid dates or amounts.

CSV export

CSV export provides recorded entries in a spreadsheet-friendly format.

Important: The CSV export contains entries only. It does not include Savings movements.

Backup reminders

You can configure reminders to back up every:

- 2 weeks.
- 4 weeks.
- Or turn reminders off.

These reminders do not create backups automatically. You must save or share the backup yourself.

10. Comfort and accessibility

Open More → Preferences → Comfort.

Panam provides controls for:

- Text and button size: Normal, Large and Extra large.
- High contrast: Stronger text and borders.
- Animations: Turn animations off for a calmer interface.

Panam also supports light, dark and automatic theme modes through the theme control.

11. Currency and starting balances

Open More → Preferences.

Currency

Choose the currency used for displaying amounts.

Changing the currency changes the symbol and number style. It does not convert existing amounts using exchange rates.

Starting balances

The optional setup allows you to enter starting balances for:

- Cash.
- Bank.
- Savings.

You can also set a monthly budget during setup.

Setup can be skipped, and Panam opens directly to Home.

12. App lock

Panam includes an optional app lock.

Users can:

- Set a PIN containing 4–8 digits.
- Generate a recovery code.
- Reset their PIN using the recovery code.
- Turn app lock off.
- Enable fingerprint or face authentication where supported by the device and browser.

The recovery code is displayed once during setup. Keep it somewhere safe.

Security limitation: App lock does not encrypt the financial data stored in the browser. It is intended to prevent casual access to the application, not to provide encrypted data storage.

13. Anonymous visit counts

Panam includes an optional anonymous visit-counting feature.

According to the application's interface, it counts visits and does not collect transaction entries or amounts through this feature.

You can switch it off under More → Backup and privacy → Anonymous visit counts when the option is available.

14. Data deletion

Panam provides an Erase data action under More.

This removes the data Panam has saved on the device. The action requires deliberate confirmation and cannot be undone.

Save a backup before using it.

---

Feature limitations to understand

- Panam does not require an account or bank login.
- Bank and UPI balances are recorded manually; Panam does not automatically fetch bank transactions.
- Changing currency does not convert recorded amounts.
- Backup reminders do not perform automatic backups.
- CSV export does not include Savings movements.
- App lock does not encrypt locally stored data.
- Clearing the browser's site data can erase locally stored Panam records.

For information about protecting and transferring your records, see "Backup and Restore" (Backup-and-Restore) and "Privacy and Data" (Privacy-and-Data).

"Open Panam" (https://nikhil-d-crypto.github.io/panam/)