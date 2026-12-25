# Experius ExtraCheckoutAddressFieldsTest


### Description
Example module for usage of the Experius ExtraCheckoutAddressFields module.


### Usage
Use this module as an example module of how to add extra address attributes to the Magento 2 Checkout.

In this example "digi_code" is used in the setup scripts.
Replace this attribute (code) to the requirements of your custom address attributes.

### GDPR anonymization (smile/gdpr-dump)

This module ships a [Smile GDPR Dump](https://github.com/Smile-SA/gdpr-dump) 5.x profile at `gdpr.yaml`. It anonymizes the example `digi_code` field on customer address EAV storage, quote addresses, and order addresses.

In your project-level GDPR Dump configuration, extend this profile (alongside `magento2`) using the Composer package install path:

```yaml
extends:
    - 'magento2'
    - 'vendor/experius/module-extracheckoutaddressfieldstest/gdpr.yaml'
```