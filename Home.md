### General info
Ecwid-mailchimp provides access to [MailChimp API v1.3](http://apidocs.mailchimp.com/api/1.3/) methods from Java code.

Refer to the [javadoc pages](http://ecwid.github.com/ecwid-mailchimp/site/apidocs/index.html) to learn how to use Ecwid-mailchimp.

Currently Ecwid-mailchimp itself has wrappers for a limited number of MailChimp API methods only.
However, it is very easy to [[extend|Extending-API]] the API and add support for any method you need.

### Sample code
Here is some sample code showing how to use the wrapper. 
Suppose you want to subscribe a person to your list. That's easy:

	public static class MergeVars extends MailChimpObject {
		@Field
		public String EMAIL, FNAME, LNAME;

		public MergeVars() { }
		
		public MergeVars(String email, String fname, String lname) {
			this.EMAIL = email;
			this.FNAME = fname;
			this.LNAME = lname;
		}
	}
	
	public void subscribe() throws Exception {
		MailChimpClient mailChimpClient = new MailChimpClient();
		
		ListSubscribeMethod listSubscribeMethod = new ListSubscribeMethod();
		listSubscribeMethod.apikey = "******";
		listSubscribeMethod.id = "******";
		listSubscribeMethod.email_address = "vasya-pupkin@example.com";
		listSubscribeMethod.double_optin = false;
		listSubscribeMethod.update_existing = false;
		listSubscribeMethod.merge_vars = new MergeVars("vasya-pupkin@example.com", "Vasya", "Pupkin");
		
		mailChimpClient.execute(listSubscribeMethod);
	}

### Maven integration

Ecwid-mailchimp is accessible as maven artifact, just add the following dependency declaration to your pom:

    <dependency>
        <groupId>com.ecwid</groupId>
        <artifactId>ecwid-mailchimp</artifactId>
        <version>1.3.0.2</version>
    </dependency>