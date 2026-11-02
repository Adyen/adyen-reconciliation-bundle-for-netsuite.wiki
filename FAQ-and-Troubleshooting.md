[Home](Home) · [← Previous: Operations](Operations) · [Next: Release Notes →](Release-Notes)

# FAQ and Troubleshooting

## Before you contact Adyen Support

If you are experiencing a problem with the NetSuite Reconciliation bundle, there are several ways you can troubleshoot the issue yourself:

- Make sure that you [set up the bundle correctly](Setup-and-Installation), including the credentials test banner on the Integration Settings page.
- Check the status of your [Settlement Detail Report](https://docs.adyen.com/reporting/settlement-reconciliation/transaction-level/settlement-details-report) (SDR) and any banners shown on it. See [Check status](Operations#check-status).
- Use the **Export Execution Logs** button on the SDR to see what the bundle did.
- Check the [Adyen knowledge base FAQ](https://help.adyen.com/knowledge/plugins/oracle).

If you still need help, include the SDR name and the exported execution logs when you contact the Adyen Support Team.

## SDR statuses

### Why is my SDR in "Exceptions Need Resolving" status?

For an SDR to proceed to deposit creation, every payment and refund line must be matched to a NetSuite transaction.

1. Find the lines that failed to match by looking on the SDR for lines where the **Match Status** is **Match Not Found**.
2. If you think a matching transaction exists, look at the execution logs of the **Adyen - Find SDR Detail Matches** script (or select **Export Execution Logs** on the SDR). Find the log entry for the SDR Detail line: it shows the search filters used, which tells you what the script looked for and why it didn't find your transaction.
3. Once fixed, select **Rematch Transactions**, or match the line yourself with **Match Manually**. See [Resolve unmatched lines](Operations#resolve-unmatched-lines).

### Why is my SDR in "Error Creating Deposits" status?

Open the SDR: the error is shown in a red banner, and any problems the bundle detected are listed in a yellow banner. Common causes:

- **A matched transaction isn't in the Undeposited Funds account.** The Account on each matched transaction must be set to Undeposited Funds. Check each matched transaction and correct the Account.
- **"Transaction is not in balance".** This happens when:
  - A matched transaction has already been deposited.
  - A transaction appears twice on the Bank Deposit, for example a cash sale with multiple payments, which NetSuite does not support.

  To check, start a Bank Deposit in the NetSuite user interface (**Transactions** > **Bank** > **Make Deposits**) and confirm that each matched transaction appears once and only once.
- **"Invalid account" errors.** One of the accounts on the SDR Profile is a type NetSuite doesn't allow on deposit lines, such as a Bank account. See [Valid account types](SDR-Profile-Fields#valid-account-types).

Otherwise, check the execution logs of the **Adyen - Create Bank Deposit - MR** script for the details. Once fixed, select **Retry Deposit Creation**.

## Integration Settings and credentials

### What do the credentials test messages mean?

After you save the Integration Settings page, a banner shows whether the bundle could download reports from Adyen. See [Step 2: Create the Integration Settings record](Setup-and-Installation#step-2-create-the-integration-settings-record) for what each message means and how to fix it.

### Why aren't new SDRs being imported for one of my subsidiaries?

In OneWorld accounts, each SDR Profile is polled with the credentials saved for its subsidiary. If no credentials can be found for a subsidiary, the **Adyen - Poll For New SDR - Sch** script logs an error like *No integration settings found for subsidiary …; skipping merchant account …* and moves on to the next merchant account. Open the Integration Settings page, select that subsidiary, enter its credentials and save.

## Bank deposits and accounting

### Why do my deposits post to "Unrealized Matching Gain/Loss"?

Even if all your sales are in one currency, this is usually not an exchange-rate difference. The bundle deposits each payment at the amount Adyen actually settled for it, taken from the SDR. If that amount doesn't match the amount the payment was recorded at in NetSuite, NetSuite books the difference to its **Unrealized Matching Gain/Loss** account. A credit means Adyen settled more than NetSuite recorded; a debit means it settled less.

To find the transactions involved, run the **Adyen SDR Details - Amount Differences** saved search (added in v1.8.1). It lists SDR lines where the amount Adyen settled differs from the amount on the matched NetSuite transaction. The fix is to correct how those transactions are recorded in NetSuite, or in the system that creates them.

### Can I use a Bank account as the Chargeback Account?

No. The Chargeback Account is posted as a line on the Bank Deposit, and NetSuite doesn't accept Bank accounts on those lines. See [Valid account types](SDR-Profile-Fields#valid-account-types).

This matters if you also use Oracle's NetSuite **Chargeback Workflow**, which only allows a Bank account (or Undeposited Funds) for its chargeback journals. To have the two meet, use an **Other Current Asset** clearing account as the Chargeback Account on the SDR Profile, and bridge it to the account the Chargeback Workflow uses. You can do this with a periodic journal, or with Custom GL Lines on the workflow's chargeback journal.

Note that the bundle posts each chargeback at its **net** amount from the SDR, which includes any fee Adyen charged on the chargeback, while the Chargeback Workflow's journal uses the gross chargeback amount. The difference (the chargeback fee) stays in the clearing account until you reclassify it to your fee expense account.

---

[Home](Home) · [← Previous: Operations](Operations) · [Next: Release Notes →](Release-Notes)
