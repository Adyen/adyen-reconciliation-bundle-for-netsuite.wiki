[Home](Home) · [← Previous: Home](Home) · [Next: SDR Profile Fields →](SDR-Profile-Fields)

# Setup and Installation

## Before you begin

Before you start setting up the reconciliation bundle, make sure that you:

1. [Add your payout account and currency](https://docs.adyen.com/account/manage-payout-account-details#add).
2. [Subscribe to the Settlement Detail Report](https://docs.adyen.com/reporting/automatically-get-reports).
3. Have a **Report user** API credential with the **Merchant Report Download role**, and [generate an API key](https://docs.adyen.com/development-resources/api-credentials#generate-api-key) for it. Copy the key when you generate it: you can't view it again after you leave the page. See [Create a Report service user API credential](https://docs.adyen.com/reporting/automatically-get-reports) for the full steps.

## Step 1: Install the bundle

1. Log in to your NetSuite Customer Center.
2. Go to **Customization** > **SuiteBundler** > **Search & Install Bundles**.
3. Search for the **ADYEN - Bank Deposit Reconciliation** bundle (ID 226682).
4. Select the name of the bundle. This opens the **Bundle Details** window.
5. Select **Install**. This opens the **Preview Bundle Update** window.
6. Select **Install Bundle**. The bundle installation may take a few minutes.

> **Note:** If no results show up when searching for the bundle, or if there is no **Install** button, the bundle hasn't been shared with your account yet. Contact the [Adyen Support Team](https://ca-test.adyen.com/ca/ca/contactUs/support.shtml?form=other) and provide your NetSuite account number.

## Step 2: Create the Integration Settings record

The bundle authenticates with Adyen using your Report user's **API key**. New setups must use an API key.

1. Log in to your NetSuite Customer Center.
2. Go to **Setup** > **Integration** > **Adyen Integration Settings**.
3. Enter the following:

| Field | Description |
| ----- | ----------- |
| Domain Prefix | Enter either `ca-test` for testing or `ca-live` for production. |
| Report User Name | The username of your Adyen [API credential](https://docs.adyen.com/development-resources/api-credentials) of type **Report user**. Find it in your Adyen [Customer Area](https://ca-test.adyen.com/) under **Developers** > **API credentials**. |
| Reporting User API Key | The [API key](https://docs.adyen.com/development-resources/api-credentials#generate-api-key) generated for that Report user. NetSuite stores it securely. Once saved, the field shows blank: leave it blank when you save other changes, and the stored key is kept. |
| Subsidiary | Only shown in OneWorld (multi-subsidiary) accounts. If your subsidiaries use different Adyen company accounts, save one set of credentials per subsidiary: select the subsidiary, enter its credentials, and save. Each SDR Profile then uses the credentials for its own subsidiary. |

4. Select **Save**.

When the page reloads, it tests the credentials against one of your SDR Profiles and shows the result in a banner at the top of the page:

- **Credentials validated for merchant account …** — the bundle can download reports from Adyen.
- **There is a problem with your Reporting User credentials … Received response: 401** (or another code) — Adyen rejected the request. Check the API key and that the Report user has the **Merchant Report Download role**.
- **The credentials test could not reach *prefix*.adyen.com …** — NetSuite refused to send the request. The usual cause is that the **Domain Prefix** was changed after the API key was entered: the key is registered against the domain shown when it was entered, so re-enter the API key and save.

The banner also shows which settings record was used, which helps if you have credentials for more than one subsidiary. The test only runs once at least one SDR Profile exists, so you may need to complete [Step 3](#step-3-set-up-sdr-profiles) and come back to this page to check your credentials.

> **Note:** The page also shows a read-only **(Deprecated) Reporting User Password** field. It only matters if you set up the bundle before API keys were supported (v1.7.5). The bundle still uses a saved password when no API key has been entered, but we recommend replacing it with an API key. Once an API key is saved, it is always used instead of the password.

## Step 3: Set up SDR Profiles

1. Log in to your NetSuite Customer Center.
2. Go to **Transactions** > **Bank** > **Adyen SDR Profile** > **New**.
3. Fill in the [Adyen SDR Profile fields](SDR-Profile-Fields#adyen-sdr-profile-fields).
4. Select **Save**.

> You must create a separate SDR Profile for each subsidiary and currency.

---

[Home](Home) · [← Previous: Home](Home) · [Next: SDR Profile Fields →](SDR-Profile-Fields)
