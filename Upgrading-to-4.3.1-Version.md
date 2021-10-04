## New environment variable
### Name and value
Add a new environment variable named PAYPAL_MIRAKL_OPERATOR_TIME_ZONE, by default its value is `UTC`.
### Where shall I add the environment variable?
When running a docker installation add the value in your `.env` file. Otherwise, if you're running the connector as a regular Java app, 
add the environment variable in your environment using `export PAYPAL_MIRAKL_OPERATOR_TIME_ZONE=YourTimeZone`.
### Where can I get my Mirakl Operator time zone?
Ask to your Mirakl support to get your Mirakl Operator time zone. 
### What are the possible values to be set on PAYPAL_MIRAKL_OPERATOR_TIME_ZONE environment variable?
[Here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) there is a list containing all the time zones and its names.
When needed further information, you could check [ZoneId Java documentation](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/time/ZoneId.html).