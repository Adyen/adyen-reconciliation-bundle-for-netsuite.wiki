[Home](Home) · [← Previous: FAQ and Troubleshooting](FAQ-and-Troubleshooting)

# Release Notes and Revision History

## v1.8.1 — 19 October 2026

- Added a new "Adyen SDR Details - Amount Differences" search to the bundle.
- Removed two old, unused SuiteScript 1.0 suitelets from the bundle.

## v1.8.0 — 30 September 2026

- Improved authentication process for multi-subsidiary organizations.
- Upgraded remaining SuiteScripts from API 2.0 to API 2.1.

## v1.7.9 — 27 August 2026

- Fixed an issue where the SDR Deposit Creation Errors banner length was too long.
- Updated the Undeposited Funds account detection to warn when transactions are set to an account not containing (instead of only starting with) "Undeposited".

## v1.7.8 — 22 June 2026

- Added a new Subsidiary field to the Settlement Detail Report custom record type.
- Updated the Adyen SDR Integration Settings suitelet for multi-subsidiary usage.

## v1.7.7 — 12 May 2026

- Re-enabled the Rematch Transactions button in view mode on SDR records.
- Improvements to execution logs.

## v1.7.6 — 21 April 2026

- Updated filter operator for when PSP is mapped to the "otherrefnum" field.
- Improved SDR status transitions for when final transaction is manually matched.

## v1.7.5 — 24 March 2026

- Implemented support for Adyen credential API Keys instead of password.
- Adyen SDR Integration Settings record has a new API Key GUID text field.

## v1.7.4 — 20 January 2026

- Updated the dialog popup library used on Settlement Type Mapping records.
- NetSuite 2026.1 testing validation.

## v1.7.3 — 22 December 2025

- Implemented a more secure way of storing the Adyen reporting user password.
- Improved handling of SDR warning banners that are over the 100,000 string limit.

## v1.7.2 — 26 November 2025

- Implemented the "Download SDR" button to let users export the SDR CSV file.
- Improved the manual SDR upload code by replacing deprecated JS methods.

## v1.7.1 — 21 October 2025

- Fixed the missing video link for the "Match Manually" button instructions.
- If empty, the SDR Metadata column now shows blank instead of "undefined".

## v1.7.0 — 30 September 2025

- Added a new "Class" column to SDR records so that the Class value from related transactions can be set on the resulting Bank Deposit transaction fee lines.
- NetSuite 2025.2 compatibility testing.

## v1.6.10 — 28 August 2025

- Implemented execution logging in the Adyen - SDR Profile - User Event script.
- NetSuite 2025.2 compatibility testing.

## v1.6.9 — 28 July 2025

- Added a banner message to the Adyen Integration Settings suitelet that shows whether the credentials entered can successfully connect to Adyen.
- NetSuite 2025.2 compatibility testing.

## v1.6.8 — 7 May 2025

- Improved execution point logging on the Poll for New SDR scheduled script.
- Implemented a new "Earliest SDR Batch Needed" parameter in the polling script.

## v1.6.7 — 26 February 2025

- Improved SDR CSV parsing to correctly handle cells that contain commas.
- Fixed an error with deposit creation banners exceeding the 100,000 character limit.
- Converted externally sent transaction types to regular Settled / Refunded types.

## v1.6.6 — 6 January 2025

- Implemented a new "Match Manually" button on Adyen SDR Detail records.
- Implemented new SDR Detail user event script to improve SDR status transitions.

## v1.6.5 — 10 December 2024

- Added support for importing daily batch and external SDRs from Adyen.
- Added new "Maximum Day Difference for Matching" field to SDR Profile record.

## v1.6.4 — 18 November 2024

- Warn users about invalid field IDs entered in PSP fields on Settlement Type Map.
- Updates to Adyen SDR file name parsing during polling process.

## v1.6.3 — 11 September 2024

- Improvements to bank deposit error and warning banners.
- Upgraded searches in the Control Panel suitelet to use SuiteQL instead.

## v1.6.2 — 22 July 2024

- Improvements to bank deposit error detection warning banners.
- Added support for matching on Modification Merchant Reference as well.

## v1.6.1 — 20 May 2024

- If the bank deposit creation process fails because the expected total does not match the actual total, the error message details are now displayed on the SDR record.
- Resolved a potential logging error in the Receive SDR map/reduce script.

## v1.6.0 — 25 April 2024

- Changed the subtab on the transaction that the SDR Detail sublist shows on from Related Records to Custom.
- When matching transactions, a transaction is no longer considered already matched if the SDR Detail it is linked to no longer has a valid Settlement Detail Report associated with it.
- The "Export Execution Logs" buttons now sort execution logs by log internal ID.

## v1.5.9 — 19 March 2024

- Various improvements to execution logging and error reporting messaging.
- When the "Retry Deposit Creation" button is clicked, previous error messages are cleared.

## v1.5.8 — 16 January 2024

- Bank Deposit Creation: don't try to deposit "DepositCorrection" type lines.
- Settlement Detail Records: allow non-administrators to extract error logs.

## v1.5.7 — 15 December 2023

- Receive SDRs: extended the script timeout limit from 5 to 15 minutes.
- Receive SDRs: added the "MiscCosts" Match-Not-Needed transaction type.

## v1.5.6 — 10 November 2023

- Improved performance of bank deposit creation map/reduce script.
- Added the "Adyen Help" button to Settlement Detail Records.
- Added a red error banner to show deposit creation errors more clearly on SDRs.
- Added an "Export Execution Logs" button for when an SDR is in an error status.

## v1.5.5 — 23 October 2023

- Added the "Bank Deposit Class" field to the Adyen SDR Profile record in NetSuite. If set, this Class value is set on Bank Deposit transactions created by this bundle.

## v1.5.4 — 13 September 2023

- Exposed the "Error Creating Deposit" field on the Deposits tab of SDRs with improved information when creation of the bank deposit fails.
- Added a "Retry Deposit Creation" button to make it easier to trigger bank deposit creation after it has previously failed (shown when SDR status is Error Creating Deposits).

## v1.5.3 — 21 August 2023

- Added the "Total Deposit Amount" field to the Settlement Detail Report record in NetSuite. This field is set automatically when bank deposits are generated for an SDR.

## v1.5.2 — 20 July 2023

**Fixed**

- When an error occurs in the Adyen - Create Bank Deposit - MR script, the Adyen - Create Bank Deposit V1 script is no longer triggered.

## v1.5.1 — 19 June 2023

**New**

- Added the **Use Next Date for Evening Deposits** field to the [SDR Profile fields](SDR-Profile-Fields#adyen-sdr-profile-fields). When checked, for an order with a settlement time after 5:00 PM Pacific time, the Deposit Date on the SDR is set to the next day.

## v1.5.0 — 13 June 2023

**New**

- Added the **Invoice Deduction Account** mapping field to the [SDR Profile fields](SDR-Profile-Fields#adyen-sdr-profile-fields). Set this field to the Expense Account that the Invoice Deduction SDR line should map to.

---

[Home](Home) · [← Previous: FAQ and Troubleshooting](FAQ-and-Troubleshooting)
