[Home](Home) · [← Previous: Home](Home) · [Next: SDR Profile Fields →](SDR-Profile-Fields)

# Setup and Installation

## Before you begin

Before you start setting up the reconciliation bundle, make sure that you:

1. [Add your payout account and currency](https://docs.adyen.com/account/manage-payout-account-details#add).
2. [Subscribe to the Settlement Detail Report](https://docs.adyen.com/reporting/automatically-get-reports).

## Step 1: Install the bundle

1. Log in to your NetSuite Customer Center.
2. Go to **Customization** > **SuiteBundler** > **Search & Install Bundles**.
3. Search for the **ADYEN - Bank Deposit Reconciliation** bundle (ID 226682).
4. Select the name of the bundle. This opens the **Bundle Details** window.
5. Select **Install**. This opens the **Preview Bundle Update** window.
6. Select **Install Bundle**. The bundle installation may take a few minutes.

> **Note:** If no results show up when searching for the bundle, or if there is no **Install** button, the bundle hasn't been shared with your account yet. Contact the [Adyen Support Team](https://ca-test.adyen.com/ca/ca/contactUs/support.shtml?form=other) and provide your NetSuite account number.

## Step 2: Create the Integration Settings record

1. Log in to your NetSuite Customer Center.
2. Go to **Setup** > **Integration** > **Adyen Integration Settings**.
3. Enter the following:

| Field | Description |
| ----- | ----------- |
| Domain Prefix | Enter either `ca-test` for testing or `ca-live` for production. |
| Report User Name | The name of your Adyen [API credential](https://docs.adyen.com/development-resources/api-credentials) for reporting. You can either [create a new one](https://docs.adyen.com/development-resources/api-credentials#new-credential) with type **Reporting**, or use your existing one. Find it in your Adyen [Customer Area](https://ca-test.adyen.com/) under **Developers** > **API credentials**. The relevant API credential is of type **Reporting**. |
| Report User Password | The [basic authentication password](https://docs.adyen.com/development-resources/api-credentials#basic-authentication) for your Adyen API credential for reporting. |

4. Select **Save**.

## Step 3: Set up SDR Profiles

1. Log in to your NetSuite Customer Center.
2. Go to **Transactions** > **Bank** > **Adyen SDR Profile** > **New**.
3. Fill in the [Adyen SDR Profile fields](SDR-Profile-Fields#adyen-sdr-profile-fields).
4. Select **Save**.

> You must create a separate SDR Profile for each subsidiary and currency.

---

[Home](Home) · [← Previous: Home](Home) · [Next: SDR Profile Fields →](SDR-Profile-Fields)
