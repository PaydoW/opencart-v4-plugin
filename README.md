# Paydo Payment Gateway for OpenCart v4

Accept payments through PayDo's hosted checkout, or let customers select an individual PayDo payment method in OpenCart before redirecting them to PayDo.

Module version: **2.0.1**. The store settings below use the English field names shipped with the module; Russian and Ukrainian translations are also included.

## Before you start

- An OpenCart **4.0+** store, using the PHP version required by your OpenCart release, with PHP cURL and JSON available.
- A PayDo merchant account with an approved payment project for this store and the payment methods/currencies you intend to accept.
- A publicly reachable store URL with valid HTTPS. The store server must be able to connect to `api.paydo.com`, and customers must be able to open `checkout.paydo.com`.
- Access to **Extensions → Installer** and permission to modify the PayDo payment settings in OpenCart.
- A backup of the store files and database before installation or an update.

Subscription carts are not supported. Payment method availability on PayDo can depend on the project, currency, payer location, and processor configuration. Synchronization does not enable a method in your PayDo account or filter the OpenCart list by each shopper's country/currency.

## 1. Prepare the PayDo project

### Find your credentials

In the PayDo merchant panel, open **Projects → Projects List → Details** for the project that will process this store's payments. Copy its **Public Key** and **Secret Key**. If your panel uses the earlier navigation, open **Overview → Project (website) details → General information**. See the [PayDo Invoice API documentation](https://docs.paydo.com/merchant-account-new/invoice-api).

Use both keys from the same project. Keep the Secret Key private. It is used by the module to sign invoice requests; customers do not enter it.

For individual methods, also obtain the project's UUID (**Project ID**, called `applicationIdentifier` in the API). This is different from its Public Key, an invoice ID, or a numeric payment method ID. Project details and the **Payment Methods** section show which methods are enabled. See [Get available payment methods](https://docs.paydo.com/merchant-account-new/payment-method-api/get-available-payment-methods).

### Obtain a JWT token only if you will synchronize individual methods

In the PayDo business account, open **Settings → JWT Tokens → Add new token**. Select the JWT token type, set a name and expiry date, configure any IP restrictions, and complete the requested two-factor authentication. Copy the token when it is created; it is shown only once. If IP restrictions are configured, allow the store server's outgoing IP. See PayDo's [authentication token creation instructions](https://docs.paydo.com/sample-code-and-tutorials/check-balance).

Paste the token itself into the module's **JWT Token** field, without adding `Bearer `. The module supplies the authorization header. The token must have access to the project used for synchronization. If the required credentials or methods are unavailable in your account, contact your PayDo account manager or [PayDo support](https://paydo.com/contacts-page-customer-support/).

The JWT token and Project ID are needed for method synchronization only. They are not required for the general Hosted Page flow, and JWT is not used to create or verify invoices.

## 2. Install the module in OpenCart

1. Download **`paydo.ocmod.zip`** from the appropriate [GitHub release](https://github.com/PaydoW/opencart-v4-plugin/releases). Use the installation asset, rather than GitHub's automatically generated source archive.
2. In OpenCart, open **Extensions → Installer**, click **Upload**, and select `paydo.ocmod.zip`.
3. When the upload finishes, find **Paydo Payment Gateway Extension** in the installer list and click **Install**.
4. Open **Extensions → Extensions**, select **Payments**, and find **Paydo Payment Gateway**.
5. Click **Install** for the payment method, then **Edit**.

Do not extract the archive into an additional wrapper folder. The installer package contains `install.json`, `admin/`, and `catalog/` at its root and installs under `extension/paydo/`.

## 3. Configure the OpenCart payment settings

Open **Extensions → Extensions → Payments → Paydo Payment Gateway → Edit**.

| Field | Required when | What to enter or select |
| --- | --- | --- |
| **Public Key** | All payment modes | Public Key from the PayDo project that will process payments. |
| **Secret Key** | All payment modes | Secret Key from the same project. Both key fields are required to save the settings. |
| **Separate payment methods** | Optional; default Disabled | Keep **Disabled** for one general PayDo checkout option. Set **Enabled** to choose individual methods below. |
| **PayDo Hosted Page** | Separate payment methods is Enabled | Set **Enabled** to offer the general PayDo page alongside individual methods. It may be disabled if at least one individual method is selected. |
| **Project ID** | Synchronizing individual methods | Project UUID from PayDo project details. |
| **JWT Token** | Synchronizing individual methods | JWT token with access to that project. Replace it when expired or revoked before synchronizing again. |
| **Sync payment methods** | Synchronizing individual methods | Click **Sync from PayDo** to load the project's enabled methods. |
| **Enabled PayDo methods** | Offering individual methods | Check the methods customers should see. Synchronizing the list does not select methods automatically. |
| **IPN URL** | Automatic order updates in all modes | Read-only URL generated by the module. Copy it into the PayDo project's Checkout IPN settings; see the next section. |
| **Order Status for Pending Payment** | All payment modes | Choose your unpaid/waiting status, for example **Pending**. |
| **Order Status for Successful Payment** | All payment modes | Choose the status used after verified payment, for example **Processing** or **Complete**. |
| **Order Status for Failed Payment** | All payment modes | Choose your failure status, for example **Failed**. |
| **Sort Order** | Optional | Numeric position among checkout payment providers; lower values appear earlier. |
| **Status** | All payment modes | Select **Enabled** to offer PayDo at checkout. |

Set the three order statuses explicitly to match your fulfillment process; do not assume the initial defaults distinguish pending, paid, and failed orders. Click **Save** after configuration.

### General Hosted Page

Leave **Separate payment methods → Disabled**. Customers choose PayDo in OpenCart, click **Pay Now**, and choose an available payment method on the PayDo page. No Project ID, JWT token, or method synchronization is needed. The module omits `paymentMethod` when creating the invoice.

### Individual methods, including card acquiring

1. Set **Separate payment methods → Enabled**.
2. Enter **Project ID** and **JWT Token** for the processing project.
3. Click **Sync from PayDo** and wait for the synchronization result.
4. Under **Enabled PayDo methods**, select the methods you want to offer. Use the search field to find a method by name or ID.
5. Keep **PayDo Hosted Page → Enabled** if you also want the general PayDo option, or disable it to offer selected methods only.
6. Click **Save**. At least one individual method or the Hosted Page option must remain enabled.

Each selected method appears under PayDo in the checkout payment picker. The module checks the selected numeric ID against the saved enabled list and sends it as `paymentMethod` in the invoice request. Re-synchronize after PayDo changes the project's available methods, review your selections, and save again.

For card payments, select the card/acquiring method returned for your own project; do not copy a method ID from another store or an example. Customers enter card details and complete any required 3DS authentication on PayDo's page. This module does not embed card fields in the store checkout.

Method logos supplied by PayDo appear beside names in the standard OpenCart payment picker. Missing or unreachable logos leave the method name visible. Custom checkout extensions or themes may need their own handling of the supplied `image` field.

## 4. Configure Checkout IPN in PayDo

1. Copy the complete **IPN URL** from the OpenCart module settings. For a store at the domain root, it has this form:

   ```text
   https://your-store.example/index.php?route=extension/paydo/payment/paydo.callback
   ```

   Copy the generated value rather than constructing it yourself, especially for stores installed in a subdirectory.

2. In PayDo, open the same project's **IPN** / **IPN settings** section. Add or edit the notification destination and select **Checkout** notifications, rather than Refund or FX notifications.
3. Paste the copied URL and save. Use the same callback for Hosted Page, card acquiring, and other selected methods. See PayDo's [Checkout IPN configuration](https://docs.paydo.com/merchant-account-new/payment-lifecycle/integration-flows/server-to-server/69f21b99ef0bd6d4e42e9125/69f21bfc4e68294bca180e58).
4. Ensure PayDo can send JSON POST requests to this URL without HTTP authentication, a maintenance page, a browser challenge, or a redirect. Check the store's configured catalog URL if the generated address has the wrong domain, path, or scheme.

There are no separate success/failure URL fields in the module's admin form. The module supplies the customer return URLs when creating an invoice. Returning to the store's success page does not itself mark the order as paid.

### How an order is confirmed

The module matches the IPN to its stored order/invoice relation and reads the invoice from PayDo API v3. It checks the invoice ID, order ID, amount, currency, and known transaction identifiers before applying the configured success or failure status. Card and alternative-method notifications share this verification flow.

If verification is temporarily unavailable, the module retries the invoice request up to three times during that callback. If verification still cannot complete, or the invoice is still pending, it responds with **HTTP 503** and `Retry-After: 60`, allowing PayDo to redeliver the notification. There is no module cron job to configure. After three callbacks that fail to retrieve the invoice, the module adds a manual-review note to the order history.

Verified paid/failed callbacks return HTTP 200. Duplicate notifications do not repeat the same status transition, and a late failure notification cannot downgrade an invoice already recorded as paid. Malformed or mismatched callbacks are rejected without changing the order; inspect the logs rather than treating HTTP 200 alone as payment confirmation.

## 5. Check the integration with a test payment

The module has no **Test mode**, **Sandbox**, or API URL setting. Ask PayDo which project, methods, and payment details are approved for testing. If PayDo has not provided a test facility for your project, a payment through the configured project may be a real charge; agree on the amount and method before testing.

1. Use a staging store with a publicly reachable callback. Configure its PayDo project and IPN destination as above.
2. Add a low-value, non-subscription product and proceed through checkout with valid payer information. Use a currency enabled for the project/method. For the first check, use the store's base currency and verify both the amount and currency displayed on PayDo before paying.
3. Select PayDo or one of your configured individual methods and click **Pay Now**. Confirm that the customer reaches `checkout.paydo.com` and the selected method is offered.
4. Complete payment using the test procedure provided by PayDo, including any required authentication.
5. In PayDo, confirm the payment result. In OpenCart, open **Sales → Orders**, view the order, and check its status and history. The order must reach **Order Status for Successful Payment** after IPN verification, not merely after the browser returns.
6. Test the general Hosted Page and each individual method you plan to offer. Also test a declined/cancelled attempt using PayDo's approved procedure. A failure status requires a verified failure; closing the payment page alone is not proof of failure.
7. Check the OpenCart error log and callback delivery result before making the integration available to customers.

If an order already has an invoice, repeating checkout may reuse it only when the method, amount, currency, and payment state permit it. To test a different method or a new attempt after a terminal result, create a fresh order. Do not remove stored invoice records to force a retry.

## Updating an existing installation

1. Back up `extension/paydo/` and the database, including the settings and PayDo invoice table. Note your current key, method, and status configuration.
2. Update the installed files from the new **`paydo.ocmod.zip`** using the installer workflow supported by your OpenCart installation. If the installer refuses an already-installed package, follow your store's extension-update procedure or have the administrator replace the contents of `extension/paydo/` from the package after the backup.
3. **Do not uninstall the PayDo payment method to update it.** Its uninstall action deletes the saved PayDo settings and invoice table.
4. Open **Paydo Payment Gateway → Edit** once. The upgrade routine adds missing defaults/database columns and registers the checkout-logo event while retaining existing settings and invoice records. Review the settings and click **Save**.
5. If the store domain or path changed, copy the new **IPN URL** into the PayDo project. Re-synchronize methods if needed and perform a fresh test payment.
6. Clear the relevant theme/extension caches if your installation uses them. This package does not contain an OCMOD modification file; use your store's modification refresh procedure only if other installed modifications require it.

Version **2.0.1** updates documentation and package metadata only; payment behavior is unchanged from 2.0.0. Existing stores keep their saved payment mode.

## Troubleshooting

Open **System → Maintenance → Error Logs** in OpenCart, or the error-log location configured for your installation, and look for entries beginning with `Paydo`. Check server/PHP logs when a request fails before the module can log it. There is no separate debug switch in this module.

| Symptom or message | What to check |
| --- | --- |
| PayDo is missing from checkout | Install both the extension package and payment method; set **Status → Enabled**. Subscription carts are excluded. If **Separate payment methods** is enabled, keep Hosted Page or at least one synchronized method selected, then save. |
| `This field is required.` | Fill both **Public Key** and **Secret Key** from the same PayDo project. |
| `Warning: You do not have permission to modify these settings!` | Ask the store administrator to grant the relevant admin user group modify permission for `extension/paydo/payment/paydo`, then sign in again if required. |
| `Enter Project ID and JWT Token first.` | Fill both fields before **Sync from PayDo**. They are synchronization credentials, not the Public/Secret Key pair. |
| `PayDo rejected the JWT token. Check the token and try again.` | The sync endpoint returned 401/403. Check expiry, project access, and any token IP restrictions. Paste the token without a `Bearer ` prefix. |
| `The specified PayDo project was not found.` | Check the project UUID; do not use a Public Key, invoice ID, or payment method ID. |
| `PayDo returned no enabled payment methods.` | Verify enabled methods for the project in PayDo. Synchronization does not activate methods there. |
| `PayDo could not validate the synchronization request.` | Check the Project ID/token and ask PayDo to inspect the request if the sync endpoint continues returning 422. |
| `Could not connect to PayDo.` / `PayDo is temporarily unavailable. Please try again later.` | Check outbound HTTPS, PHP cURL, DNS, CA certificates, and PayDo availability. Consult `Paydo methods sync HTTP error: ...` or the transport error in the log. |
| `PayDo returned an invalid response.` | The sync endpoint did not return valid JSON. Check proxy/firewall responses and contact support with the time and HTTP status. |
| `Enable PayDo Hosted Page or select at least one PayDo payment method.` | Select at least one checkout option before saving separate-method mode. |
| `The selected PayDo payment method is no longer available. Please return to checkout and choose another method.` | Reopen the payment picker. Check saved enabled methods; re-synchronize, review selections, and save if the project changed. |
| `PayDo could not create the payment invoice. Please try again later.` | Check the project's key pair, activation, method/currency availability, and `Paydo API HTTP error: ...` or transport/JSON errors in the log. |
| `Payment is already being prepared. Please try again in a moment.` | Another request holds this order's payment lock. Wait for it to complete before retrying. |
| `A PayDo payment for this order already exists and cannot be reused safely. Please contact the store before trying again.` | Reconcile the existing payment in PayDo first. The method, total, currency, or state may have changed; use a fresh order for a new test. |
| Browser shows success but the order stays pending | Verify the actual PayDo result and Checkout IPN destination. Check callback delivery, HTTP 503 retries, and `Paydo callback rejected: ...` logs. Browser navigation is not confirmation. |
| `stored invoice relation mismatch`, `amount mismatch`, `currency mismatch`, or `transaction identifier mismatch` in callback logs | Compare the stored order/invoice, amount/currency, transaction ID, and PayDo project. Do not manually mark paid until the discrepancy is reconciled. |
| `Paydo invoice verification requires manual review: ...` in order history | Repeated invoice API verification failed. Check connectivity and the payment in PayDo; arrange IPN redelivery through PayDo support if needed. |
| Logos are missing | Open and save the module settings after updating to register the event; re-synchronize logos. Check image availability, browser mixed-content/CSP errors, and custom checkout compatibility. |

When contacting [repository support](https://github.com/PaydoW/opencart-v4-plugin/issues) or [PayDo support](https://paydo.com/contacts-page-customer-support/), provide the module/OpenCart/PHP versions, payment mode, time of the attempt, order/invoice/transaction references, HTTP status, and relevant sanitized logs. Remove Secret Keys, JWT tokens, payer details, and card data from screenshots and reports.

## Build and verification

The release workflow in [`.github/workflows/release.yml`](.github/workflows/release.yml) packages these paths at the ZIP root:

```text
admin/
catalog/
install.json
README.md
CHANGELOG.md
LICENSE
```

To build locally from the repository root using the same inputs:

```sh
mkdir -p dist/2.0.1
zip -r dist/2.0.1/paydo.ocmod.zip admin catalog install.json README.md CHANGELOG.md LICENSE
unzip -t dist/2.0.1/paydo.ocmod.zip
php tests/paydo_behavior_test.php
```

Build a fresh archive so an existing ZIP cannot retain obsolete files. Exclude local metadata such as `.DS_Store` from the package. Verify that `install.json` reports **2.0.1** and that the packaged README and changelog match the release. The GitHub tag for this version is **`v2.0.1`**; creating/pushing tags or publishing a release can trigger the existing release workflow.

The behavior tests use local stubs; passing them does not replace a real store/PayDo integration test.

## Contributing and license

Report issues or propose changes through the [GitHub repository](https://github.com/PaydoW/opencart-v4-plugin). This project is distributed under the **MIT License**; see [LICENSE](LICENSE).
