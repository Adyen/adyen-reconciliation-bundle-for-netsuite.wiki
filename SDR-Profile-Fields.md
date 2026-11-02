[Home](Home) · [← Previous: Setup and Installation](Setup-and-Installation) · [Next: Operations →](Operations)

# SDR Profile Fields

## Adyen SDR Profile fields

> The account fields below must use accounts that are valid on a Bank Deposit's **Other Deposits** lines. See [Valid account types](#valid-account-types).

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
| Invoice deduction account | The NetSuite account that lines with type InvoiceDeduction on the SDR are posted to. |
| FX adjustment account | (Not used) Reserved for FX adjustment lines. The bundle currently deposits each payment at the amount in the SDR's settlement currency, so it doesn't add FX adjustment lines. |
| Chargeback Account | The NetSuite account that Chargebacks, Chargeback Reversals, and Second Chargebacks are posted to. Each chargeback is posted at its net amount from the SDR, which includes any fee Adyen charged on it. This can't be a Bank account: see [Can I use a Bank account as the Chargeback Account?](FAQ-and-Troubleshooting#can-i-use-a-bank-account-as-the-chargeback-account) |
| Error notification email | The email address that receives notification of any SDR processing errors. |
| No SDR Warning Timeframe (Days) | If set, a warning is sent to the Error Notification Email if no SDRs have been received from Adyen in this many days. |
| Automatically Create Deposits | If checked, Bank Deposit transactions are created automatically whenever an SDR has been generated. If unchecked, SDR records must be approved before Bank Deposit transactions are created. |
| Settlement Type Map | Select an existing record, or [create a new mapping](#create-a-new-mapping). |
| Bank Deposit Department | The value for the Department field on the Bank Deposit transactions generated for SDRs. |
| Bank Deposit Location | The value for the Location field on the Bank Deposit transactions generated for SDRs. |
| Bank Deposit Class | If set, the value for the Class field on the Bank Deposit transactions generated for SDRs. |
| Use Next Date for Evening Deposits | If checked, when the SDR's payout is created after 5:00 PM (NetSuite server time, US Pacific), the Deposit Date on the SDR is set to the next day. |
| Maximum Day Difference for Matching | How many days either side of the SDR's dates the bundle searches for matching NetSuite transactions. If blank, 30 days is used. Increase it if transactions are recorded in NetSuite long before or after Adyen settles them. |

## Valid account types

Every account field on the SDR Profile is posted as a line on the **Other Deposits** sublist of the Bank Deposit that the bundle creates. On the saved deposit, you may see negative lines, such as fees and chargebacks, under **Cash Back** instead. NetSuite only accepts certain account types on those lines: **Expense**, **Other Expense** and **Other Current Asset** accounts are known to work. **Bank**, **Deferred Expense** and **Non Posting** accounts can be selected on the SDR Profile but fail when the deposit is created, with an "invalid account" error.

The deposit's header account is the **Deposit account** above, which is where the net payout lands. The other account fields hold the parts that make up that net figure, so pointing one of them at the same bank account would record the same money twice.

## Create a new mapping

1. Select the **Settlement Type Map** drop-down, and then select **New**. This opens a new **Adyen SDR Settlement Type Map** window.
2. Fill in the fields. Each field name corresponds to a matching column header on the Adyen [Settlement Detail Report](https://docs.adyen.com/reporting/settlement-detail-report) CSV file, and must be populated with the script ID of its counterpart on your NetSuite transactions. The field groups refer to possible values in the **Type** column of the SDR CSV, such as **SETTLED** and **REFUNDED**.
3. Setting a saved search and PSP field ID for each of these types lets the bundle match lines with these types in the CSV to their corresponding transactions in NetSuite. Leave the saved searches for each type at their default values.

   > **Note:** Chargeback lines aren't matched to NetSuite transactions. They are marked **Match Not Needed** and posted to the **Chargeback Account**, so the chargeback fields on the map don't affect matching.
4. Select **Save** at the bottom of the page.

---

[Home](Home) · [← Previous: Setup and Installation](Setup-and-Installation) · [Next: Operations →](Operations)
