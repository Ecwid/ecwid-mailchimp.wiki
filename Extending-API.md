Currently Ecwid-mailchimp itself has wrappers for a limited number of MailChimp API methods only.
However, it is very easy to extend the API and add support for any method you need:

1. Create a subclass of [MailChimpMethod](http://ecwid.github.com/ecwid-mailchimp/site/apidocs/com/ecwid/mailchimp/MailChimpMethod.html).

2. Mark the class with the [MailChimpMethod.Method](http://ecwid.github.com/ecwid-mailchimp/site/apidocs/com/ecwid/mailchimp/MailChimpMethod.Method.html) annotation. The annotation specifies the corresponding MailChimp API method name and the API version to be used to execute the method.

3. Add necessary fields to your class and mark them with the [MailChimpObject.Field](http://ecwid.github.com/ecwid-mailchimp/site/apidocs/com/ecwid/mailchimp/MailChimpObject.Field.html) annotation. 

To understand it better, have a look at an existing method implementation, for example [lists/batch-subscribe](https://github.com/Ecwid/ecwid-mailchimp/blob/master/src/main/java/com/ecwid/mailchimp/method/v2_0/lists/BatchSubscribeMethod.java).

**Contributions are welcome!**

## Integration tests

Contributors are encouraged (not required though) to write [integration tests](https://github.com/Ecwid/ecwid-mailchimp/tree/master/src/test/java/com/ecwid/mailchimp/method) proving that the API methods they implement work as expected.

In order to run the existing tests it should be enough to do the following:

1. Add the following properties to '~/.m2/settings.xml':

                        <properties>
                                <mailchimp.test.apikey>5749383366976d104bb745f95b888765-us5</mailchimp.test.apikey>
                                <mailchimp.test.listid>849cd04cbe</mailchimp.test.listid>
                        </properties>

2. Run the test using the following command line:

    mvn test