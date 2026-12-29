# Subscription Revenue by Porter Metrics

Understand your recurring revenue in Stripe. Claude follows MRR, churn, payments and payouts and explains what moved. It only reads: it never charges, refunds or changes a subscription.

## What you can ask

- "What is our MRR and what moved it this month?"
- "Which plan has the highest churn?"
- "Why do my payouts not match my sales?"
- "How much did we refund last quarter, and on which products?"
- "Which subscriptions are past due?"
- "Connect my Stripe account."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `churn` and `reconcile`.
- **Skills:** stripe reporting and stripe audit, and Porter setup with blends, exports and reports.
- **Agents:** an analyst. It does not change anything.

## What it can do in your account

The plugin connects to Porter's server, which uses the official Stripe API with the access you grant when you sign in. Through it, Claude can:

- **Read** payments, customers, subscriptions, invoices, refunds, disputes and payouts.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Nothing here can charge, refund, pay out or change a subscription.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-subscription-revenue --marketplace portermetrics/claude-porter-subscription-revenue-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the Stripe account you want to use.

Support: support@portermetrics.com
