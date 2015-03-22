# Login Modules[&para;](#Login-Modules)

The following diagram depicts how our three custom login modules currently work together on our website to achieve login with redirect back to the page the person was on when they clicked the login button/link.

`Note the use of two folders for our custom modules: web and web2 `

![](https://raw.githubusercontent.com/RefreshCache/arena-cccev-web-collection/downloads/misc/Cccev2012CustomLoginModulesDiagram.png)

## SimpleLoginLogout.ascx[&para;](#SimpleLoginLogoutascx)

This page simply uses your current Arena portal's configured "Login Page" and also allows you to define a "user portal" page (ie, a page that has a module that let's the user edit his record, email, phone, etc.)  Leave the user portal module setting blank to not link to such a page.

## HasselhoffLogin.ascx[&para;](#HasselhoffLoginascx)

We only set the following module settings:

*   CreateAccountPage - Page for creating an account.  Your standard new account page.
*   SendAccountInfoPage -  The standard page for retrieving password (Request Information page).

## FacebookLogIn.ascx/.cs[&para;](#FacebookLogInascxcs)

*   Facebook App ID -- your church's Facebook developer App ID.
*   Forgot Password Page (required) -- this should point to your standard  "Request Information" page that has the module to retrieve/reset your password.*   Forgot Username Page (required) -- same as above.
*   User Profile Page -- don't set this unless you want to force people to be redirected to this configured page _instead of_ the page from where they are coming from.