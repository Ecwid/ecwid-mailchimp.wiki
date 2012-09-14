Ecwid-mailchimp provides access to [MailChimp API v1.3](http://apidocs.mailchimp.com/api/1.3/) methods from Java code.

Refer to the [javadoc pages](http://ecwid.github.com/ecwid-mailchimp/site/apidocs/index.html) to learn how to use Ecwid-mailchimp.

Currently Ecwid-mailchimp itself has wrappers for a limited number of MailChimp API methods only.
However, it is very easy to extend the API and add support for any method you need:

1. Create a subclass of [MailChimpMethod](http://ecwid.github.com/ecwid-mailchimp/site/apidocs/com/ecwid/mailchimp/MailChimpMethod.html).

2. Mark the class with the [MailChimpMethod.Name](http://ecwid.github.com/ecwid-mailchimp/site/apidocs/com/ecwid/mailchimp/MailChimpMethod.Name.html) annotation. The annotation is used to specify the corresponding MailChimp API method name.

3. Add necessary fields to your class and mark them with the [MailChimpObject.Field](http://ecwid.github.com/ecwid-mailchimp/site/apidocs/com/ecwid/mailchimp/MailChimpObject.Field.html) annotation. 

For example, look at the [_listBatchSubscribe_ method implementation](https://github.com/Ecwid/ecwid-mailchimp/blob/master/src/main/java/com/ecwid/mailchimp/method/list/ListBatchSubscribe.java) to understand it better.

***

Ecwid-mailchimp is accessible as maven artifact, just add the following dependency declaration to your pom:

    <dependency>
        <groupId>com.ecwid</groupId>
        <artifactId>ecwid-mailchimp</artifactId>
        <version>1.2</version>
    </dependency>