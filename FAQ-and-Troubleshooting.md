[Home](Home) · [← Previous: Operations](Operations) · [Next: Release Notes →](Release-Notes)

# FAQ and Troubleshooting

## FAQ

### Why is my SDR in "Exceptions Need Resolving" status?

- For an SDR to proceed to deposit creation, all transactions must be matched.
- To find the transaction(s) that failed to match, look on the SDR for the lines where the **Match Status** column value is **Match Not Found**.
- If you think there should have been a matching transaction found, look at the execution logs of the **Adyen – Find SDR Detail Matches** script. You should see a log entry matching the SDR Detail line information. The log shows the search filters used, which helps you understand what the script is looking for and why it did not find your transaction.

### Why is my SDR in "Error Creating Deposit" status?

- The most common cause is that a matched transaction was not in the **Undeposited Funds** account. The Account on matched transactions must be set to Undeposited Funds. Check each matched transaction and ensure the Account is correctly set.
- Otherwise, check the execution logs of the **Adyen – Create Bank Deposit – MR** script to see the details of the problem.
- Another common error is the **Transaction is not in balance** message:
  - One cause is that a matched transaction has already been deposited.
  - This can also happen if an individual transaction shows up twice on the Bank Deposit. A cause can be cash sales attempted with multiple payments, which NetSuite does not support.
  - To troubleshoot further, initialize a Bank Deposit transaction in the NetSuite user interface (**Transactions** > **Bank** > **Make Deposits**) and check that each matched transaction shows up once and only once.

## Troubleshooting

If you are experiencing a problem with the NetSuite Reconciliation bundle, there are several ways you can troubleshoot the issue yourself. Before you contact the Adyen Support Team:

- Make sure that you [set up the bundle correctly](Setup-and-Installation).
- Check the [Adyen knowledge base FAQ](https://help.adyen.com/knowledge/plugins/oracle).
- Check if your [Settlement Detail Report](https://docs.adyen.com/reporting/settlement-reconciliation/transaction-level/settlement-details-report) (SDR) is showing one of the error statuses below and follow the steps to resolve it.

### The SDR status is Exceptions Need Resolving

When there are unmatched transactions in your SDR, resolve these before proceeding to deposit creation.

1. Find the transactions that failed to match by looking for the lines in the SDR where the **Match Status** value is **Match Not Found**.
2. If you think that a matching transaction exists, look at the execution logs of the **Adyen - Find SDR Detail Matches** script:
   1. Locate the log entry that matches the SDR Detail line information.
   2. Inspect the search filters used for that log entry. They show what the script looked for and why it didn't find the unmatched transaction.

### The SDR status is Error Creating Deposit

When a matched transaction is not in the **Undeposited Funds** account, deposit creation returns an error.

1. Make sure the account on **Matched Transactions** is set to **Undeposited Funds** for each matched transaction.
2. Check each matched transaction and ensure the Account is correctly set.
3. Check the execution logs of the **Adyen - Create Bank Deposit - MR** script for details of the problem.

Sometimes this error returns the **Transaction not in balance** message. This is returned when:

1. A matched transaction has already been deposited.
2. A transaction appears twice on the Bank Deposit, for example when cash sales are attempted with multiple payments, which NetSuite does not support.

To resolve this:

- In your NetSuite Customer Center, go to **Transactions** > **Bank** > **Make Deposits** and start a Bank Deposit transaction.
- Check that each matched transaction appears only once.

---

[Home](Home) · [← Previous: Operations](Operations) · [Next: Release Notes →](Release-Notes)
