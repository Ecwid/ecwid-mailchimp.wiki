Currently Ecwid-mailchimp itself has wrappers for a limited number of MailChimp API methods only.
However, it is very easy to extend the API and add support for any method you need:

1. Create a subclass of [MailChimpMethod](http://ecwid.github.com/ecwid-mailchimp/site/apidocs/com/ecwid/mailchimp/MailChimpMethod.html).

2. Mark the class with the [MailChimpMethod.Name](http://ecwid.github.com/ecwid-mailchimp/site/apidocs/com/ecwid/mailchimp/MailChimpMethod.Name.html) annotation. The annotation is used to specify the corresponding MailChimp API method name.

3. Add necessary fields to your class and mark them with the [MailChimpObject.Field](http://ecwid.github.com/ecwid-mailchimp/site/apidocs/com/ecwid/mailchimp/MailChimpObject.Field.html) annotation. 

To understand it better, have a look at an existing method implementation, for example [listBatchSubscribe](https://github.com/Ecwid/ecwid-mailchimp/blob/master/src/main/java/com/ecwid/mailchimp/method/list/ListBatchSubscribeMethod.java).

**Contributions are welcome!**