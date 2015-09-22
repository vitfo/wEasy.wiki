## Localization

For application localization the Wicket framework uses resource bundles. Localized strings are stored in .properties files.

At the moment wEasy is localized to English and Czech languages. If the user has Czech locale, button's, link's, label's, … texts are in Czech language. If the user has some other locale, texts are in English.

To localize the application find all .properties files. The files named somename_cs.properties contains Czech translation and are used just if the user has Czech locale. The files named somename.propertis are used by default. If you plan to use just one language, you can delete all somename_cs.properties files and change somename.properties that they would contain text in your preferred language. If you want wEasy to be multilingual, just add .properties in other languages. E.g. for German add somename_de.properties.

**Example (localization for LoginPage):**

LoginPage.properties

    form.email=Email
    form.password=Password
    loginForm.email.Required=Email is required\!
    loginForm.password.Required=Password is require\!
    form.submit=Submit
    link.register=Register
    form.login.failed=Incorrect login\!

LoginPage_cs.properties

    form.email=Email
    form.password=Heslo
    loginForm.email.Required=Nezadali jste email\!
    loginForm.password.Required=Nezadali jste heslo\!
    form.submit=Odeslat
    link.register=Registrovat
    form.login.failed=Chybn\u00E9 p\u0159ila\u0161ovac\u00ED \u00FAdaje\!

In Java code you can get localized message by calling `getString("key")` method. In .html files by using tag `<wicket:message key="key"/>`

More about Wicket localization can be found [here](https://ci.apache.org/projects/wicket/guide/7.x/guide/i18n.html).
