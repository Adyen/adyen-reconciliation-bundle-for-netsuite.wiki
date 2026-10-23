[![Provide Feedback](https://img.shields.io/badge/Provide%20Feedback%20for%20Document-Open%20Form-blue)](https://github.com/Adyen/adyen-reconciliation-bundle-for-netsuite/issues/new)

---

[Home](Home) · [Next: Setup and Installation →](Setup-and-Installation)

# Adyen NetSuite Reconciliation Bundle

## Admin Guide

| Document detail        | Value  |
| ---------------------- | ------ |
| Latest Release Version | 1.8.1  |
| Document Version       | v.1    |

## Introduction

The Adyen NetSuite reconciliation bundle automates your bank reconciliation process. The bundle pulls in an Adyen [Settlement Detail Report](https://docs.adyen.com/reporting/settlement-detail-report) (SDR), uses the [PSP reference](https://docs.adyen.com/get-started-with-adyen/payment-glossary#psp-reference) and record type to match to transactions in NetSuite, and then creates deposits to NetSuite accounts.

## How it works

1. The bundle polls Adyen for new Settlement Detail Reports on a schedule.
2. Each line on the SDR is matched to a NetSuite transaction using the PSP reference and record type (Settled, Refunded, Chargeback, Reversed).
3. When all lines are matched, the bundle creates Bank Deposit transactions, including fee, commission, markup, scheme and interchange lines.

## Documentation sections

### [Setup and Installation](Setup-and-Installation)

- [Before you begin](Setup-and-Installation#before-you-begin)
- [Step 1: Install the bundle](Setup-and-Installation#step-1-install-the-bundle)
- [Step 2: Create the Integration Settings record](Setup-and-Installation#step-2-create-the-integration-settings-record)
- [Step 3: Set up SDR Profiles](Setup-and-Installation#step-3-set-up-sdr-profiles)

### [SDR Profile Fields](SDR-Profile-Fields)

- [Adyen SDR Profile fields](SDR-Profile-Fields#adyen-sdr-profile-fields)
- [Create a new Settlement Type Map](SDR-Profile-Fields#create-a-new-mapping)

### [Operations](Operations)

- [Poll for new Settlement Detail Reports](Operations#polling-for-new-settlement-detail-reports)
- [Check status](Operations#check-status)
- [Manually upload a Settlement Detail Report](Operations#manually-upload-a-settlement-detail-report)

### [FAQ and Troubleshooting](FAQ-and-Troubleshooting)

- [FAQ](FAQ-and-Troubleshooting#faq)
- [Troubleshooting](FAQ-and-Troubleshooting#troubleshooting)

### [Release Notes](Release-Notes)

- [Release notes and revision history](Release-Notes)

---

[Home](Home) · [Next: Setup and Installation →](Setup-and-Installation)
