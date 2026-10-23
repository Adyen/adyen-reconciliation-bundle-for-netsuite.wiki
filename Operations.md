[Home](Home) · [← Previous: SDR Profile Fields](SDR-Profile-Fields) · [Next: FAQ and Troubleshooting →](FAQ-and-Troubleshooting)

# Operations

## Polling for new Settlement Detail Reports

The solution is automated and runs in the background on a schedule. You may sometimes want to start the process manually, for example due to employee schedules or end-of-month timelines.

To process outside of the normal schedule:

1. Log in to your NetSuite Customer Center.
2. Go to **Transactions** > **Bank** > **Adyen – Bank Deposit Rec – Control Panel**.
3. Follow the instructions on the screen to:
   - Poll & Receive New SDRs
   - Find SDR Detail Matches
   - Create Bank Deposits

## Check status

To view the status of your Settlement Detail Report:

1. Log in to your NetSuite Customer Center.
2. Go to **Transactions** > **Bank** > **Adyen Settlement Detail Report**. This opens a list of all your Settlement Detail Reports, along with a status for each.

If you see a status of **Error Creating Deposits**:

1. Select **Edit** on the left of the report name.
2. Change the status of the record to **Pending Approval**. This triggers the script to re-run on that record.

## Manually upload a Settlement Detail Report

In some cases, you may want to manually upload an SDR into NetSuite, for example when doing advanced testing.

1. Log in to your NetSuite Customer Center.
2. Go to **Transactions** > **Bank** > **Adyen - Bank Deposit Rec - Control Panel**.
3. Prepare an Adyen SDR as a CSV file. You can [download a sample report](https://docs.adyen.com/reporting/settlement-reconciliation/transaction-level/settlement-details-report#sample) for examples of the included data.
4. Drag and drop your CSV file to the **Manual import: Drag and drop your SDR CSV file here** field on the Control Panel.

---

[Home](Home) · [← Previous: SDR Profile Fields](SDR-Profile-Fields) · [Next: FAQ and Troubleshooting →](FAQ-and-Troubleshooting)
