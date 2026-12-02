---

copyright:
  years: 2017, 2026
lastupdated: "2026-12-02"

keywords: profile, custom attributes, predefined attributes, attributes, app users, app interaction, personalized experience, access user info, identity provider information, access token, authentication, user sign in, java, node, user, preferences

subcollection: appid

---

{{site.data.keyword.attribute-definition-list}}



# Storing and accessing user profile attributes in {{site.data.keyword.appid_short_notm}}
{: #profiles}

{{site.data.keyword.appid_full}} lets you build user profiles that store attributes gathered from how users interact with your app, from identity providers, or added programmatically on their behalf. Access these profiles at runtime to deliver personalized experiences, with predefined attributes from identity tokens and custom attributes that you define.
{: shortdesc}


## Understanding profiles
{: #profile-understand} 

A user profile is all the information that is known about a specific user - compiled into one JSON object and stored by {{site.data.keyword.appid_short_notm}}. There are two types of information, or attributes, that can be obtained and stored in a profile: `predefined` and `custom`. Predefined attributes are specific to the identity of your user and are returned by an identity provider when your user signs in to your app and can include information such as their name or age. Custom attributes are used to store additional information about your users. They can be set by you or learned about the user as they interact with your app. Custom attributes might include an assigned role, a food preference, or a preferred aisle seat on an airplane.

![{{site.data.keyword.appid_short_notm}} user profiles](images/user-profile-makeup.svg){: caption="User profile information flow" caption-side="bottom"}


You can store up to 100 KB of information for each user.
{: note}

### How do I get the user profile information?
{: #profile-endpoint}

Several different ways exist in which you can access user information, and several different reasons why you would want to. The endpoint that you choose to call can vary depending on your use case.

If you need to work with an API, check out the following image and corresponding information to see how the information is pulled.

![{{site.data.keyword.appid_short_notm}} user profile endpoint options](images/user-profile-endpoints.svg){: caption="Endpoint options that can be used to access user information" caption-side="bottom"}

`/oauth/v4/<tenantID>/token`
:   After a successful authentication, you receive access and identity tokens that contain the most common user information - a name, picture, or email for example. If you want to add additional information, you can use [custom claims-mapping](/docs/appid?topic=appid-customizing-tokens) to configure App ID to inject the information to the token before it is returned to you.

`/oauth/v4/<tenantID>/userinfo`
:   If you need to see an in-depth view of the user profile information that is returned by an identity provider, you can call the [`/userinfo` endpoint](https://us-south.appid.cloud.ibm.com/swagger-ui/#/Authorization_Server_V4/userInfo). It's recommended to use this endpoint only if the information cannot be mapped to the token as it requires additional network calls.

`/api/v1/attributes`
:   If your application requires reading and updating custom profile attributes for a currently logged in user, then you can use the /attributes endpoint. For example, the user wants to update a food preference.

`/management/v4/<tenantID>/users`
:   If you're building administrative interfaces or processes that might apply to multiple users, you can use the App ID management API. Specifically, you can use the `/users` endpoint.

The easiest ways to work with user information are by using the GUI or an SDK. With those options, all the API calls are done behind the scenes for you.
{: tip}



## Accessing attributes at run time
{: #profile-access-runtime}

After successful user authentication, your app receives access and identity tokens from {{site.data.keyword.appid_short_notm}}. The service automatically injects a subset of attributes into your access and identity tokens. If the information isn't in the token, you can use any of the following endpoints to find the information.

### Accessing the `/userinfo` endpoint
{: #profile-predefined-access}

To see the information about your users that is provided by your configured identity providers, you can access your predefined attributes.
{: shortdesc}

1. Be sure that you have a valid access token with an `openid` scope. You can verify that your token is valid by using the `/introspect` endpoint.

2. Make a request to the [`/userinfo` endpoint](https://us-south.appid.cloud.ibm.com/swagger-ui/#/Authorization_Server_V4/userInfo){: external}. If new tokens are not explicitly passed to the SDK, {{site.data.keyword.appid_short_notm}} uses the last received tokens to retrieve and validate the response. Passing an identity token is optional, but passed is used to validate the response.

   ```sh
   GET https://<region>.appid.cloud.ibm.com/oauth/v4/<tenantID>/userinfo
   Authorization: 'Bearer <accessToken>'
   ```
   {: codeblock}
   {: curl}

   ```java
   AppID appId = AppID.getInstance();

   appId.getUserProfileManager().getUserInfo(accessToken, identityToken, new UserProfileResponseListener() {
      @Override
      public void onSuccess(JSONObject userInfo) {
      // retrieved attribute "name" successfully
      }

      @Override
      public void onFailure(UserInfoException e) {
      // exception occurred
      }
   });
   ```
   {: codeblock}
   {: java}

   ```javascript
   let userProfileManager = UserProfileManager(options: options)

   let accessToken = req.session[WebAppStrategy.AUTH_CONTEXT].accessToken;
   let identityToken = req.session[WebAppStrategy.AUTH_CONTEXT].identityToken;

   // Retrieve user info and validate against the given identity token
   userProfileManager.getUserInfo(accessToken, identityToken).then(function (profile) {
      // retrieved user info successfully
   });

   // Retrieve user info without validation
   userProfileManager.getUserInfo(accessToken).then(function (profile) {
   // retrieved user info successfully
   });
   ```
   {: codeblock}
   {: javascript}

   Example output:
   ```json
   "sub": "cad9f1d4-e23b-3683-b81b-d1c4c4fd7d4c",
   "name": "John Doe",
   "email": "john.doe@gmail.com",
   "picture": "https://lh3.googleusercontent.com/-XdUIqdbhg/AAAAAAAAI/AAAAAAA/42rbcbv5M/photo.jpg",
   "gender": "male",
   "locale": "en",
   "identities": [
      {
            "provider": "google",
            "id": "104560903311317789798",
            "profile": {
               "id": "104560903311317789798",
               "email": "john.doe@gmail.com",
               "verified_email": true,
               "name": "John Doe",
               "given_name": "John",
               "family_name": "Doe",
               "link": "https://plus.google.com/104560903311317789798",
               "picture": "https://lh3.googleusercontent.com/-XdUIqdbhg/AAAAAAAAI/AAAAAAA/42rbcbv5M/photo.jpg",
               "gender": "male",
               "locale": "en",
               "idpType": "google"
            }
      }
   ]
   ```
   {: screen}

3. Verify that the `sub` claim exactly matches the `sub` claim in the identity token. If these do not match, do not use the returned information. To learn more about token substitution, see the [OIDC specification](https://openid.net/specs/openid-connect-core-1_0.html#TokenSubstitution){: external}.

If changes are made by an external identity provider, you can get the updated information when your users log in again. Your new tokens retrieve the most up-to-date data.
{: tip}


### Accessing the `/attributes` endpoint
{: #profile-attributes-access}

Depending on your configuration, attributes are encrypted and saved as part of a user profile when a user interacts with your application. The interaction might be a user signing in or setting a preference in your app. To access the attributes, pass an access token through an API method.
{: shortdesc}

```sh
curl -X GET 'https://<region>.appid.cloud.ibm.com/api/v1/attributes' 
-H 'Accept: application/json' 
-H 'Authorization: Bearer <accessToken>' 
```
{: codeblock}
{: curl}

```java
void setAttribute(@NonNull String name, @NonNull String value, UserAttributeResponseListener listener);
void setAttribute(@NonNull String name, @NonNull String value, @NonNull AccessToken accessToken, UserAttributeResponseListener listener);

void getAttribute(@NonNull String name, UserAttributeResponseListener listener);
void getAttribute(@NonNull String name, @NonNull AccessToken accessToken, UserAttributeResponseListener listener);

void deleteAttribute(@NonNull String name, UserAttributeResponseListener listener);
void deleteAttribute(@NonNull String name, @NonNull AccessToken accessToken, UserAttributeResponseListener listener);

void getAllAttributes(@NonNull UserAttributeResponseListener listener);
void getAllAttributes(@NonNull AccessToken accessToken, @NonNull UserAttributeResponseListener listener);
```
{: codeblock}
{: java}

```javascript
const userProfileManager = require("ibmcloud-appid").UserProfileManager;
userProfileManager.init();
var accessToken = req.session[WebAppStrategy.AUTH_CONTEXT].accessToken;

// get all attributes
userProfileManager.getAllAttributes(accessToken).then(function (attributes) {

        });

// get single attribute
userProfileManager.getAttribute(accessToken, name).then(function (attributes) {

        });

// set attribute value
userProfileManager.setAttribute(accessToken, name, value).then(function (attributes) {

        });

// delete attribute
userProfileManager.deleteAttribute(accessToken, name).then(function () {

        });
```
{: codeblock}
{: javascript}


## Setting custom attributes
{: #profile-set-custom}

You can add information about your users to their profile such as a role or preference, by setting a custom attribute. To set custom attributes before a user signs in to your application, see [preregistering future users](/docs/appid?topic=appid-preregister).
{: shortdesc}

By default, custom attributes are modifiable and can be updated by using an {{site.data.keyword.appid_short_notm}} access token from a client application. Without taking proper precautions, either the user or the application can update custom attributes immediately following the first user sign-in, if they have an access token. Doing so can potentially lead to unintended consequences. For example, a user might change their role from user to admin, which might expose administrative privileges to malicious users.
{: important}

1. Go to the **User profiles > Settings** tab of the {{site.data.keyword.appid_short_notm}} dashboard.

2. Toggle custom attributes to **Enabled**.
3. Obtain access and identity tokens with the API.

   1. Obtain your tenant ID, client ID, secret, and OAuth Server URL from your credentials.

   2. Encode your client ID and secret by using a base64 encoder.

   3. Use the following code examples to retrieve your tokens. The grant type that you use to obtain your token can differ depending on the type of authorization that you're working with. For a detailed list of options, check out the [swagger documentation](https://us-south.appid.cloud.ibm.com/swagger-ui/#/Authorization%20Server%20-%20Authorization%20Server%20V4/oauth-server.token){: external}.

      ```sh
      curl -X POST 'https://<region>.appid.cloud.ibm.com/oauth/v4/<tenantID>/token' \
      -H 'Authorization: Basic base64Encoded{<clientID>:<clientSecret>}' \
      -H 'Accept: application/json' \
      -F 'grant_type=password' \
      -F 'username=testuser@test.com' \
      -F 'password=testuser'
      ```
      {: codeblock}
      {: curl}

      ```java
      AppID.getInstance().signinWithResourceOwnerPassword(getApplicationContext(), username, password, new TokenResponseListener() {
         @Override
         public void onAuthorizationFailure (AuthorizationException exception) {
            //Exception occurred
         }

         @Override
         public void onAuthorizationSuccess (AccessToken accessToken, IdentityToken identityToken, RefreshToken refreshToken) {
            //User authenticated
         }
      });
      ```
      {: codeblock}
      {: java}

      ```javascript
      // Declare the API you want to protect
      app.get("/api/protected",

         passport.authenticate(APIStrategy.STRATEGY_NAME, {
         session: false
         }),
         function(req, res) {
         // Get full appIdAuthorizationContext from request object
         var appIdAuthContext = req.appIdAuthorizationContext;

         appIdAuthContext.accessToken; // Raw access_token
         appIdAuthContext.accessTokenPayload; // Decoded access_token JSON
         appIdAuthContext.identityToken; // Raw identity_token
         appIdAuthContext.identityTokenPayload; // Decoded identity_token JSON
         appIdAuthContext.refreshToken; // Raw refresh_token
         ...
         }
      );
      ```
      {: codeblock}
      {: javascript}



4. By using the `attributes` endpoint, make a PUT request.

   ```sh
   curl -X PUT "https://<region>.appid.cloud.ibm.com/api/v1/attributes/<attributeName>" \
   -H "Authorization: Bearer <token>" \
   -d "<attributeValue>" 
   ```
   {: codeblock}
   {: curl}

   ```java
   appId.getUserProfileManager().setAttribute(name, value, useThisToken, new UserProfileResponseListener() {
      @Override
      public void onSuccess(JSONObject attributes) {
      // attributes received in JSON format on successful response
      }

      @Override
      public void onFailure(UserAttributesException e) {
      // exception occurred
      }
   });
   ```
   {: codeblock}
   {: java}

   ```javascript
   const userProfileManager = require("ibmcloud-appid").UserProfileManager;
   userProfileManager.init();

   var accessToken = req.session[WebAppStrategy.AUTH_CONTEXT].accessToken;

   userProfileManager.setAttribute(accessToken, name, value).then(function (attributes) {
      // attributes returned as dictionary
   });
   ```
   {: codeblock}
   {: javascript}
