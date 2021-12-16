# Changes to properties

An existing property `PAYPAL_HYPERWALLET_OPERATOR_CREDIT_NOTES_ENABLED`, has changed its default value as a part of the 4.6.1 release. This property controls the processing of operator credit notes upon exporting invoice documents from Mirakl.
* If set to `true`, operator credit notes will be exported
* If set to `false`, they won't

**This property will now have a default value of `false`.**

**You will have to change its value depending on whether you were processing operator credit notes before in instance**, so make sure it is set correctly before proceeding.
* If you required processing operator credit notes before, set it to `true`
* If you were not, no changes are needed
