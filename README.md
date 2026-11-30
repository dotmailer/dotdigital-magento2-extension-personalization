# Dotdigital Personalization for Magento 2
[![license](https://img.shields.io/github/license/mashape/apistatus.svg)](LICENSE.md)

## Requirements
- PHP 7.4+
- Magento 2.4.2+

## Usage and support
Full support documentation and setup guides are available [here](https://personalization.help.dotdigital.com/en/articles/8548328-magento-2-extensions).

## Migration from Freshrelevance/Freshrelevanceddl
Merchants migrating from the `freshrelevance/freshrelevanceddl` module to the `dotdigital/dotdigital-magento2-extension-personalization` module should note the following:
- The `Freshrelevance/Freshrelevanceddl` PHP namespace is replaced by `Dotdigitalgroup\Personalization`
- Config keys previously stored with paths like `freshrelevance_ddl_` will be automatically migrated to matching paths like `dd_personalization_`.

## Data layer configuration

The data layer is configured via Stores > Configuration > Dotdigital Personalization > Digital Data Layer and product data settings. You can choose the following under "Enable Digital Data Layer":
- No (default) - no data layer output
- Minimal - outputs a basic data layer excluding linked products, category data, ratings data, and product attributes
- Full - outputs all data keys according to configuration (i.e. will output linked products if linked products exposure is enabled)

Some options for the data layer are accessed under the "Product data" group, because they apply to both data layer output and product data sync. For example, if you enable linked products exposure, the data layer will output linked products, and the product data sync will also include linked products.

## Product data sync

### Setup
- Ensure your Personalization Account ID is entered in Dotdigital Personalization script setup, and that the Personalization Script is enabled.
- In Stores > Configuration > Dotdigital Personalization > Product data sync setup, set "Enable integration" to "Yes".
- Copy the provided access token.
- Paste the token into your stores configuration in Dotdigital Personalization > Settings > Website Settings > Magento Settings and click "Connect".
- Then enable the stores of your choice.

### How it works
- At initial connection, Personalization calls back to the /V1/dd-personalization/store-webhooks API endpoint provided by this module, to fetch a list of stores.
- For each store you connect, a webhook base URL is now set and stored in Magento configuration.
- After connecting, Personalization will call back to the /V1/dd-personalization/products to fetch a list of products for each store.
- All products are now synced to Dotdigital.
- When products are updated in Magento, the module will send a webhook to Personalization to update the product data in Dotdigital.

## Contribution
You are welcome to contribute to Dotdigital for Magento! You can either:
- Report a bug: create a [GitHub issue](https://github.com/dotmailer/dotdigital-magento2-extension-personalization/issues/new) including description, repro steps, Magento and extension version numbers
- Request a feature on our [roadmap](https://roadmap.dotdigital.com)

You are also welcome to submit a pull request, if this helps illustrate a change or fix, but please note we are unable to merge commits from external authors (i.e. who are not Dotdigital employees) owing to an organization-level ruleset in GitHub. We will always try to give some kind of credit for adopted contributions in our CHANGELOG.md.

