# Changes to properties

A new environment configuration, `PAYPAL_HYPERWALLET_KYC_AUTOMATED`, has been included as a part of the 4.6.1 release. This property controls the update of the required statuses for the documents in Mirakl.
* If set to `true`, the HMC will update those fields
* If set to `false`, the requirement statuses will not be updated

This property has a default value of `false`.

**You will have to change its value depending on the KYC flow that is being applied on your instance**, so make sure it is set correctly before proceeding.
* If you have an **automated** KYC flow, set it to `true`
* If you have a **managed** KYC flow, set it to `false`
