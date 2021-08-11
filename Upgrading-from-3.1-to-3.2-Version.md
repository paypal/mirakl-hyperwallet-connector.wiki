# Changes to Property Configuration 

The following property files have been modified:

* infrastructure/src/main/resources/infrastructure.properties

* invoices/src/main/resources/invoices.properties

* kyc/src/main/resources/kyc.properties

* reports/src/main/resources/reports.properties

* sellers/src/main/resources/sellers.properties

* web/src/main/resources/application.properties

In most cases, the modification has been to enable the use of an environment variable to set the property value, instead of having to modify the property value directly in the property file. 

## infrastructure.properties

There are properties modified. Now the values of the properties are taken from environment variables. Add the environment variable value with your current custom value of the property.

New Environment Variables

* PAYPAL_HYPERWALLET_MAIL_RECIPIENT

* PAYPAL_HYPERWALLET_MAIL_FROM

* PAYPAL_RABBITMQ_HOST

* PAYPAL_RABBITMQ_PORT

Updated Properties in _infrastructure/src/main/resources/infrastructure.properties_

`mail.notifications.recipients       = ${PAYPAL_HYPERWALLET_MAIL_RECIPIENT:recipient1@test.com}`
`mail.notifications.from             = ${PAYPAL_HYPERWALLET_MAIL_FROM:from@email.com}`
`spring.rabbitmq.host                = ${PAYPAL_RABBITMQ_HOST:queue}`
`spring.rabbitmq.port                = ${PAYPAL_RABBITMQ_PORT:5672}`

## invoices.properties

For enabling operator commissions or creditNotes now you need to setup its corresponding environment variables. By default they are enabled. If you disabled them, update the environment variables accordingly.

The extract invoice job takes the cron expression from the new environment variable , the default value remains the same.

New Environment Variables

* PAYPAL_HYPERWALLET_OPERATOR_COMMISSIONS_ENABLED

* PAYPAL_HYPERWALLET_OPERATOR_CREDIT_NOTES_ENABLED

* PAYPAL_HYPERWALLET_EXTRACT_INVOICES_CRON_EXPRESSION

Updated Properties in _invoices/src/main/resources/invoices.properties_

`invoices.operator.commissions.enabled                     = ${PAYPAL_HYPERWALLET_OPERATOR_COMMISSIONS_ENABLED:true}`
`invoices.operator.creditNotes.enabled                     = ${PAYPAL_HYPERWALLET_OPERATOR_CREDIT_NOTES_ENABLED:true}`
`invoices.extractinvoices.scheduling.cronexpression        = ${PAYPAL_HYPERWALLET_EXTRACT_INVOICES_CRON_EXPRESSION:1 0 0 1/1 * ? *}`

## kyc.properties

The cronjob expression for extract document job is now configured through an environment variable. If you changed the default value, set your custom value on the environment variable.

New Environment Variables

* PAYPAL_HYPERWALLET_EXTRACT_DOCUMENTS_CRON_EXPRESSION

Updated Properties in _kyc/src/main/resources/kyc.properties_

`kyc.documentsextract.scheduling.cronexpression       = ${PAYPAL_HYPERWALLET_EXTRACT_DOCUMENTS_CRON_EXPRESSION:1 30 0 1/1 * ? *}`

## reports.properties

The Braintree reporting environment property is now configured through an environment variable. You must provide the sandbox value for testing/development and production value for production.

New Environment Variables

* PAYPAL_BRAINTREE_REPORT_ENVIRONMENT

Updated Properties in _reports/src/main/resources/reports.properties_

`reports.braintree.environment          = ${PAYPAL_BRAINTREE_REPORT_ENVIRONMENT}`

## sellers.properties

The extract sellers, extract professional sellers and bank account job cron expressions are now set using their corresponding environment variables:

When customising the cron expressions, remember to copy your custom value and set it into the environment variable.

New Environment Variables

* PAYPAL_HYPERWALLET_EXTRACT_SELLERS_CRON_EXPRESSION

* PAYPAL_HYPERWALLET_EXTRACT_PROFESSIONAL_SELLERS_CRON_EXPRESSION

* PAYPAL_HYPERWALLET_BANK_ACCOUNT_EXTRACT_CRON_EXPRESSION

Updated Properties in _sellers/src/main/resources/sellers.properties_

`sellers.extractsellers.scheduling.cronexpression             = ${PAYPAL_HYPERWALLET_EXTRACT_SELLERS_CRON_EXPRESSION:0 0 0 1/1 * ? *}`
`sellers.extractprofessionalsellers.scheduling.cronexpression = ${PAYPAL_HYPERWALLET_EXTRACT_PROFESSIONAL_SELLERS_CRON_EXPRESSION:0 0 0 1/1 * ? *}`
`sellers.bankaccountextract.scheduling.cronexpression         = ${PAYPAL_HYPERWALLET_BANK_ACCOUNT_EXTRACT_CRON_EXPRESSION:0 30 0 1/1 * ? *}`

## application.properties

The JSON Web Key set (JWK Set) property value is now taken from an environment variable. The default value is https://uat-api.paylution.com/jwkset.

When pointing to production change it to https://api.paylution.com/jwkset.

New Environment Variables

* PAYPAL_HYPERWALLET_KEY_SET_LOCATION

Updated Properties in _web/src/main/resources/application.properties_

`hyperwallet.api.hwKeySetLocation                   = ${PAYPAL_HYPERWALLET_KEY_SET_LOCATION:https://uat-api.paylution.com/jwkset}`

