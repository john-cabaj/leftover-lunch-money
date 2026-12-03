<img width="309" height="90" alt="powered-by-lunch-money-badge" src="https://github.com/user-attachments/assets/eff31e9e-8e34-4cc0-86b1-1cd9cd230dcf" />


Disclaimer: initially based on the great widget from @aryascripts, as well as from @berndsalewski.

# Lunch Money Widget
<img width="806" height="374" alt="medium" src="https://github.com/user-attachments/assets/39dd3a48-55ed-4212-9969-5e2b3fdaa58c" />

An iOS Widget for Leftover Lunch Money status, along with a short list of unreviewed transactions, and an indicator when there are pending deleted transactions.

One of my favorite features from a previous budgeting app was the ability to get a true sense of what money I had left to spend or save by the end of the month. Lunch Money makes this easy to calculate, and even better, gives us the tools to pull the data from the [Lunch Money API](https://lunchmoney.dev/introduction). This data is key for how I budget, so I whipped something up to get me the figure I was after.

I also thought it would be helpful to see a list of unreviewed transactions, as those are generally the newest ones coming in. This information plus the Leftover tracker helps me keep on top of my budget in close to real-time. An additional helpful feature is that the widget can show the previous period or the current period - so I've set up a iOS Widget stack of one widget showing the previous month, and one showing the current month.

Additionally, when synced transactions have been deleted from an account and need a manual delete (or keep if the deletion was a mistake), a red "Deleted Transactions Pending!" label is shown.

Tapping the widget opens the Lunch Money web app in a Scriptable WebView (inside Scriptable — avoids app redirect to Safari) to the following locations, relative to the period selected (except in the case of pending deleted transactions):

* Home Screen Large/Medium
  * Inflow/Outflow/Leftover section opens the budget
  * Unreviewed Transactions list opens the list of transactions that are set to "unreviewed" (including pending transactions)
    * If a transactions refresh fails, the widget keeps the last good list and renders it dimmed to show it couldn't be updated this run.
  * "Deleted Transactions Pending!" text opens any pending deleted transactions regardless of the selected period
  * Anywhere else opens the full list of transactions (including pending transactions)
* Home Screen Small
  * Any tap opens the budget
* Lock Screen Medium
  * Any tap opens the full list of transactions (including pending transactions)
* Lock Screen Small
  * Any tap opens the budget

## How to Use

1. Download [Scriptable](https://scriptable.app)
2. Add new script
3. Copy and paste the contents of [index.js](https://raw.githubusercontent.com/john-cabaj/leftover-lunch-money/refs/tags/v18/index.js) and save
4. Tap and hold on the script name, select rename, name the script "Leftover Lunch Money"

   NOTE: This is not required for functionality, but describes the script for ease of use.
6. Run the script, this will pop up an alert box
7. Paste your [API key from Lunch Money](https://my.lunchmoney.app/developers)
8. The API key will be stored in Scriptable's on-device Keychain, and shouldn't need to be entered again
9. Add a new widget to the home screen
10. Select a widget size, all sizes are supported
11. Tap and hold the new widget, select "Edit Widget"
12. Select Leftover Lunch Money from the list and select options as you see fit ("previous" = previous period, "current" or otherwise = current period):
    
      <img width="400" height="400" alt="IMG_0407" src="https://github.com/user-attachments/assets/e05b79c3-ec8a-45e3-a82d-b591ae901f63" />
  
12. Once options are set, tap on the home screen (not the widget options) to save the changes
13. Enjoy!

   NOTE: Be sure to check back for updated versions of [index.js](https://raw.githubusercontent.com/john-cabaj/leftover-lunch-money/refs/tags/v18/index.js)! The widget can also remind you: once a day it
   checks the repo's latest release tag, and when a newer version exists it shows an "Update
   Available!" line at the top of the list. Tapping it copies the new script to
   your clipboard and opens this script in the editor. Just select all, paste,
   and save as described in step #3.

## Other images
### Home Screen Large
<img width="539" height="539" alt="large" src="https://github.com/user-attachments/assets/a1187a39-f915-4eed-a6f3-971ce43238b7" />

### Home Screen Small
<img width="253" height="253" alt="small" src="https://github.com/user-attachments/assets/79f256a0-63af-4255-ba73-170869ecb025" />

### Home Screen Medium
<img width="537" height="249" alt="medium" src="https://github.com/user-attachments/assets/9eabd901-cddd-4edd-989d-b8b8244b8b1e" />

### Home Screen Large Portrait
<img width="538" height="820" alt="portrait" src="https://github.com/user-attachments/assets/3f5bc8a6-f584-474c-8219-adec0bfccc0b" />

### Lock Screen Medium
<img width="417" height="213" alt="IMG_0020" src="https://github.com/user-attachments/assets/f9ae8bf5-933b-40c3-8e1c-2fe1c521faa7" />

### Lock Screen Small
<img width="210" height="210" alt="IMG_0021" src="https://github.com/user-attachments/assets/207cc057-d542-41e8-8f96-cca6c6ea5f63" />

## Privacy
Cached data (unreviewed transactions, inflow/outflow/leftover information, pending deleted transactions) is stored in Scriptable's Documents directory.
