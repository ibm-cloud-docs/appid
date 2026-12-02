---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-02"

keywords: app log in, login widget, sign in, default screen, forgot password, mfa, multi-factor authentication, sign up, reset password, facebook, google, identity provider, social log in, saml, authentication, authorization, cloud directory

subcollection: appid

---

{{site.data.keyword.attribute-definition-list}}


# Using the {{site.data.keyword.appid_short_notm}} Login Widget
{: #login-widget}

{{site.data.keyword.appid_full}} provides a default sign-in UI called the Login Widget. Users can select their preferred identity provider to sign in. For Cloud Directory, the Login Widget also supports sign-up, forgot password, and multi-factor authentication (MFA) flows.
{: shortdesc}

## Understanding the Login Widget
{: #widget-understanding}

One of the best parts of the Login Widget is that you can start using {{site.data.keyword.appid_short_notm}} before you implement any of your own authentication UIs - which makes the developer onboarding experience that much easier.

### What is the default Login Widget behavior?
{: #widget-default}

By default, the Login Widget is enabled to use Facebook, Google, and Cloud Directory. You can change the behavior at any time by choosing which identity providers that you want to configure as an option. When more than one identity provider is enabled, the Login Widget presents a screen where the user can make their identity provider selection. But, if you have a single provider that is enabled, users do not see the previously mentioned selection screen. They are taken directly to the identity provider to begin the sign-in process.

For example, if you're using the default - Facebook, Google, and Cloud Directory - users see the screen. If you enable Facebook only, user's are taken directly to Facebook for authentication.



### Which screens can be displayed for each provider?
{: #widget-options}

When you use Cloud Directory, {{site.data.keyword.appid_short_notm}} is able to provide you with the extended functionality of user management. The extended functionality also applies to the Login Widget's capabilities. User's that are stored in Cloud Directory can take advantage of the functionality such as signing up or resetting their password directly in the Login Widget. Check out the following table to see which screens you can display for each type of identity provider.

| Login Widget screen | Social identity provider | Enterprise identity provider | Cloud Directory |
| ------------------- | ------------------------ | ---------------------------- | --------------- |
| Sign in | ![Checkmark icon](../../icons/checkmark-icon.svg) | ![Checkmark icon](../../icons/checkmark-icon.svg) | ![Checkmark icon](../../icons/checkmark-icon.svg) |
| Sign up | | | ![Checkmark icon](../../icons/checkmark-icon.svg) |
| Forgot password | | | ![Checkmark icon](../../icons/checkmark-icon.svg) |
| Change password | | | ![Checkmark icon](../../icons/checkmark-icon.svg) |
| Account details | | | ![Checkmark icon](../../icons/checkmark-icon.svg) |
{: caption="The Login Widget screens that each identity provider can display" caption-side="top"}


### Customizing an SSO login flow
{: #widget-custom-sso}

After a successful authentication, App ID creates a session cookie with encrypted access and identity tokens that your apps can use for authentication. Another way to customize the flow is to send an access token to your browser so that any browser app can use the token in its Ajax request.


## Customizing the Login Widget
{: #widget-customize}

The Login Widget is dynamic. You can customize the look and feel or identity provider configuration, and the changes are applied immediately. You do not need to update your application code or redeploy your app in any way!
{: shortdesc}

Do you need more customization than the Login Widget provides? You can implement your own, fully customized UI for user sign in, sign up, reset password, and other flows to create an experience that's unique to your app. To get started, check out [branding your app](/docs/appid?topic=appid-branded).
{: tip}

To customize the screen:

1. Open the {{site.data.keyword.appid_short_notm}} service dashboard.
2. Select the **Login Customization** section. You can modify the appearance of the Login Widget to align with your company's brand.
3. Upload your company's logo by selecting a PNG or JPG file from your local system. The recommended image size is 320 x 320 pixels. The maximum file size is 100 Kb.
4. Select a header color for the widget from the color picker, or enter the hex code for another color.
5. Inspect the preview pane, and click **Save Changes** when you are happy with your customizations. A confirmation message is displayed.
6. In your browser, refresh your login page to verify your changes.


## Displaying the Login Widget with the Node.js SDK
{: #widget-display-nodejs}

You can call preconfigured screens with the [Node.js server SDK](https://github.com/ibm-cloud-security/appid-serversdk-nodejs){: external}.
{: shortdesc}

Add a post route to your app that can be called with the username and password parameters and log in by using the resource owner password.

   ```javascript
   app.post("/form/submit", bodyParser.urlencoded({extended: false}), passport.authenticate(WebAppStrategy.STRATEGY_NAME, {
   successRedirect: LANDING_PAGE_URL,
   failureRedirect: ROP_LOGIN_PAGE_URL,
   failureFlash : true // allow flash messages
   }));
   ```
   {: codeblock}

`WebAppStrategy` allows users to sign in to your web apps with a username and password. After a successful login, a user's access token is stored in the HTTP session and is available during the session. After the HTTP session is destroyed or expired, the token is invalid.
{: tip}



### Sign up
{: #widget-nodejs-signup}

1. Configure your Cloud Directory [settings](/docs/appid?topic=appid-cloud-directory#cd-settings) in the console. Both **Allow users to sign up to your app** and **Allow users to manage their account from your app** must be set to **On**.
2. Place the following code in your application. When a user attempts to sign up for your application, the login widget is called and displays your custom sign-up page.

   ```javascript
   app.get("/sign_up", passport.authenticate(WebAppStrategy.STRATEGY_NAME, {
   successRedirect: LANDING_PAGE_URL,
   show: WebAppStrategy.SIGN_UP
   }));
   ```
   {: codeblock}



### Forgot password
{: #widget-nodejs-forgot-password}

1. Configure your Cloud Directory [settings](/docs/appid?topic=appid-cloud-directory#cd-settings) in the console. **Allow users to manage their account from your app** must be set to **On**.
2. In the **Reset Password** tab of the service dashboard, be sure that **Forgot password email** is set to **On**.
3. Place the following code in your application to pass the *show* property to `WebAppStrategy.FORGOT_PASSWORD`. When a user requests that their password to your app be updated, the login widget is called and the process starts.

   ```javascript
   app.get("/forgot_password", passport.authenticate(WebAppStrategy.STRATEGY_NAME, {
   successRedirect: LANDING_PAGE_URL,
   show: WebAppStrategy.FORGOT_PASSWORD
   }));
   ```
   {: codeblock}



### Change details
{: #widget-nodejs-change-details}

1. Configure your Cloud Directory [settings](/docs/appid?topic=appid-cloud-directory#cd-settings) in the console. Both **Allow users to sign up to your app** and **Allow users to manage their account from your app** must be set to **On**.
2. In the **Password changed** tab of the service dashboard, set **Password changed email** to
3. Place the following code in your application to pass the *show* property to `WebAppStrategy.FORGOT_PASSWORD` to launch the change details form.

   ```javascript
   app.get("/change_details", passport.authenticate(WebAppStrategy.STRATEGY_NAME, {
   successRedirect: LANDING_PAGE_URL,
   show: WebAppStrategy.CHANGE_DETAILS
   }));
   ```
   {: codeblock}



### Change password
{: #widget-nodejs-change-password}

1. Configure your Cloud Directory [settings](/docs/appid?topic=appid-cloud-directory#cd-settings) in the console. Both **Allow users to sign up to your app** and **Allow users to manage their account from your app** must be set to **On**.
2. In the **Password changed** tab of the service dashboard, set **Password changed email** to
3. Place the following code in your application to pass the *show* property to `WebAppStrategy.FORGOT_PASSWORD` to launch the change details form.

   ```javascript
   app.get("/change_password", passport.authenticate(WebAppStrategy.STRATEGY_NAME, {
   successRedirect: LANDING_PAGE_URL,
   show: WebAppStrategy.CHANGE_PASSWORD
   }));
   ```
   {: codeblock}
