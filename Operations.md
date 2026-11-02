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

An SDR normally moves through these statuses: **New** → **Matching Transactions** → **Pending Approval** (only if **Automatically Create Deposits** is unchecked on the SDR Profile) → **Creating Deposits** → **Complete**.

| Status | What to do |
| ------ | ---------- |
| Pending Approval | Open the SDR and select **Approve** to create its bank deposits. |
| Exceptions Need Resolving | Some lines couldn't be matched. See [Resolve unmatched lines](#resolve-unmatched-lines). |
| Error Creating Deposits | The bank deposit couldn't be saved. See [Retry deposit creation](#retry-deposit-creation). |

Every SDR record also has an **Adyen Help** button with links to the documentation and Adyen Support.

## Resolve unmatched lines

When an SDR is in **Exceptions Need Resolving** status, at least one line has a **Match Status** of **Match Not Found**.

1. Open the SDR and find the lines with **Match Not Found**.
2. Fix the cause in NetSuite. Usually the transaction is missing, or its PSP reference field doesn't match the SDR.
3. Select **Rematch Transactions** on the SDR to run matching again.

If you know which NetSuite transaction a line belongs to, open the SDR Detail line, select **Match Manually**, and enter the transaction's internal ID. When no unmatched lines remain, the SDR moves on to deposit creation.

To see why a line didn't match, select **Export Execution Logs** on the SDR, or look at the execution logs of the **Adyen - Find SDR Detail Matches** script. They show the search filters used for each line.

## Retry deposit creation

When an SDR is in **Error Creating Deposits** status, opening it shows the error in a red **Error Creating Bank Deposit(s)** banner. You may also see a yellow **Bank Deposit Creation Validation Problems** banner listing problems the bundle detected, such as matched transactions that aren't in an Undeposited Funds account.

1. Fix the problems shown in the banners. See [Why is my SDR in "Error Creating Deposits" status?](FAQ-and-Troubleshooting#why-is-my-sdr-in-error-creating-deposits-status) for common causes.
2. Select **Retry Deposit Creation**. This clears the previous errors and tries again.

For more detail, select **Export Execution Logs** on the SDR.

## Download a Settlement Detail Report

To get the original CSV file for an SDR, open the SDR record and select **Download SDR**. This button is only shown to users with the Administrator role.

## Import older Settlement Detail Reports

Each time it runs, the polling script imports any SDRs listed on your Adyen account's report download page that haven't been imported yet. That page only lists recent reports. To import older batches, set the **Earliest SDR Batch Needed** parameter on the **Adyen - Poll For New SDR - Sch** scheduled script deployment to the oldest batch number you need. The next poll then also imports every batch from that number up to the oldest one listed.

## Manually upload a Settlement Detail Report

In some cases, you may want to manually upload an SDR into NetSuite, for example when doing advanced testing.

1. Log in to your NetSuite Customer Center.
2. Go to **Transactions** > **Bank** > **Adyen - Bank Deposit Rec - Control Panel**.
3. Prepare an Adyen SDR as a CSV file. You can [download a sample report](https://docs.adyen.com/reporting/settlement-reconciliation/transaction-level/settlement-details-report#sample) for examples of the included data.
4. Drag and drop your CSV file to the **Manual import: Drag and drop your SDR CSV file here** field on the Control Panel.

---

[Home](Home) · [← Previous: SDR Profile Fields](SDR-Profile-Fields) · [Next: FAQ and Troubleshooting →](FAQ-and-Troubleshooting)
