[Home](Home) · [← Previous: Setup and Installation](Setup-and-Installation) · [Next: Operations →](Operations)

# SDR Profile Fields

## Adyen SDR Profile fields

> Accounts referenced below must be valid for use in the **Other Deposits** sublist when creating Bank Deposits via the UI. This excludes Bank, Deferred Expense, and Non Posting accounts.

| Field | Description |
| :---- | :---------- |
| ID | The NetSuite Internal ID of the Adyen SDR Profile record. |
| Inactive | Checking this box marks the Adyen SDR Profile record as inactive and prevents it being used by the bundle. |
| Merchant Account ID | The name of your Adyen [merchant account](https://docs.adyen.com/account/account-structure). This is column B of your [Settlement Detail Report](https://docs.adyen.com/reporting/settlement-detail-report). |
| Subsidiary | The subsidiary in NetSuite for which transactions will be matched and created by the bundle. You must create a separate SDR Profile for each subsidiary/currency. |
| Deposit account | The Account record within NetSuite used for any Bank Deposit records created by the bundle. This must be a valid account for creating Bank Deposit payments. |
| Currency | The currency for which transactions will be matched using this profile. If your SDR contains more than one settlement currency for which you want to match transactions, create a separate Adyen SDR Profile record for each. |
| Invoice correction account | (Not used) The NetSuite account that Invoice Correction values from the SDRs will be posted to. |
| Consolidate Invoice Corrections | (Not used) If checked, all lines on the SDR that contain an Invoice Correction amount are summed up and posted as one Other Deposit line. If unchecked, each line is added as its own Other Deposit line. |
| Commission account | The NetSuite account that Commission values from the SDRs will be posted to. |
| Consolidate commissions | If checked, all SDR lines with a Commission amount are summed up and posted as one Other Deposit line. If unchecked, each line is added as its own Other Deposit line. |
| Consolidate Commissions by Location | If checked, SDR lines that contain a commission amount are summed up and grouped according to the related transaction's location. |
| Markup account | The NetSuite account that Markup values from the SDRs will be posted to. |
| Consolidate markups | If checked, all SDR lines with a Markup amount are summed up and posted as one Other Deposit line. If unchecked, each line is added as its own Other Deposit line. |
| Scheme account | The NetSuite account that Scheme values from the SDRs will be posted to. |
| Consolidate schemes | If checked, all SDR lines with a Scheme amount are summed up and posted as one Other Deposit line. If unchecked, each line is added as its own Other Deposit line. |
| Interchange account | The NetSuite account that Interchange values from the SDRs will be posted to. |
| Consolidate interchange | If checked, all SDR lines with an Interchange amount are summed up and posted as one Other Deposit line. If unchecked, each line is added as its own Other Deposit line. |
| Deposit balance adjustment account | The NetSuite account that Deposit Balance Adjustment values from the SDRs will be posted to. These are lines on the SDR with type Balancetransfer, DepositCorrection, or ReserveAdjustment. |
| Fee account | The NetSuite account that Fee values from the SDRs will be posted to. |
| FX adjustment account | The NetSuite account that FX Adjustment values from the SDRs will be posted to. |
| Chargeback Account | The NetSuite account that Chargebacks, Chargeback Reversals, and Second Chargebacks are posted to. |
| Error notification email | The email address that receives notification of any SDR processing errors. |
| No SDR Warning Timeframe (Days) | If set, a warning is sent to the Error Notification Email if no SDRs have been received from Adyen in this many days. |
| Automatically Create Deposits | If checked, Bank Deposit transactions are created automatically whenever an SDR has been generated. If unchecked, SDR records must be approved before Bank Deposit transactions are created. |
| Settlement Type Map | Select an existing record, or [create a new mapping](#create-a-new-mapping). |
| Bank Deposit Department | The value for the Department field on the Bank Deposit transactions generated for SDRs. |
| Bank Deposit Location | The value for the Location field on the Bank Deposit transactions generated for SDRs. |

## Create a new mapping

1. Select the **Settlement Type Map** drop-down, and then select **New**. This opens a new **Adyen SDR Settlement Type Map** window.
2. Fill in the fields. Each field name corresponds to a matching column header on the Adyen [Settlement Detail Report](https://docs.adyen.com/reporting/settlement-detail-report) CSV file, and must be populated with the script ID of its counterpart on your NetSuite transactions. The following field names refer to possible values in the **Type** column of the SDR CSV:
   - **SETTLED**
   - **REFUNDED**
   - **CHARGEBACK**
   - **REVERSED**
3. Setting a saved search and PSP field ID for each of these types lets the bundle match lines with these types in the CSV to their corresponding transactions in NetSuite. Leave the saved searches for each type at their default values.
4. Select **Save** at the bottom of the page.

---

[Home](Home) · [← Previous: Setup and Installation](Setup-and-Installation) · [Next: Operations →](Operations)
