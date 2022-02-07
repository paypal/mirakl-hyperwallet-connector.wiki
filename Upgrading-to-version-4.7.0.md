# Changes to properties

Two new environment variables have been added as part of the 4.7.0 release to control the behavior of the notifications retry mechanism:

  * `PAYPAL_HYPERWALLET_RETRY_NOTIFICATIONS`: Whether or not Hyperwallet notifications should be retried when an error occurs (e.g. connection issues).
    * If set to true, any notification that fails is stored in the database and automatically restarted up. This is the **default value**.
    * If set to false, notifications are not stored or retried.
 * `PAYPAL_HYPERWALLET_MAX_AMOUNT_OF_NOTIFICATION_RETRIES`: Sets the number of retries a Hyperwallet notification operation can be retried before it is discarded. Whenever a notification is discarded, an email is sent to the integrators so it can be analyzed and addressed.
    * Can be set to any positive integer. The default value is `5`.
 * `PAYPAL_HYPERWALLET_RETRY_FAILED_NOTIFICATIONS_CRON_EXPRESSION`: The cron expression to trigger periodically the Failed Notifications Retry Job.
    * The default value is `* 0/15 * * * ? *`. There is an issue with this default value since it triggers the execution of the job too many times. Therefore it's necesary to override this value and set the value of the environment variable to `0 0/15 * * * ? *`
