# NPK with SAML SSO
NPK supports SAML integration for user authentication, and is extremely easy to configure with federated providers such as Okta or PingIdentity. In order to complete the integration, you need to have a function installation of NPK to start with. If you haven't gotten that far yet, see the Step-by-Step Setup Instructions.

## Configure your identity provider

At the bottom of your NPK deployment output, you'll see a number of 'outputs', among which you'll find your `saml_acs_url` and `saml_entity_id`. Copy these values, as we'll need them in the next steps.

![saml_output](https://user-images.githubusercontent.com/143415/156901175-4cfb322b-fa59-4854-bb56-7ad4a3d26c31.png)

Create a new, custom SAML application in your identity provider, and configure the ACS URL and Entity ID with the values you got from the deployment outputs. Your identity provider may not have the exact same field names as you see here, but they're usually pretty close.

![idp_config](https://user-images.githubusercontent.com/143415/156901213-b3646a92-ddf2-4ef0-a9bc-270991113fb0.png)

Once these values are populated, you'll see an area where you can define 'claims' or 'attributes'. Remove any that are present by default, and add a new one with the following values:

Name: http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress
Name Format: URI Reference
Value: user.email

![idp_attrs](https://user-images.githubusercontent.com/143415/156901241-179554bb-6593-40e2-b67e-d4312edeaeef.png)

Then save your configuration. Once the application is created in your identity provider, you should find a 'Metadata File' or 'Metadata URL'. Either download the file or copy the link (copying the link is preferred), and come back to your NPK installation.

![idp_metadata](https://user-images.githubusercontent.com/143415/156901277-1faed98f-8324-448c-bf6f-f0f5778707e6.png)

If you've copied the link address, update your npk-settings.json file to set `sAMLMetadataUrl` to the URL you copied. If you downloaded the file, save the contents to your CloudShell somewhere, and set `sAMLMetadataFile` to the absolute path of the XML file.

![npk_settings_saml](https://user-images.githubusercontent.com/143415/156901592-982e6337-bb9d-4bc8-8212-4ab4802719d3.png)

Once set, run `npm run deploy` to pick up the changes and apply them to your deployment. When finished, your NPK login page will show a 'Login with SAML' button that your users can click to log in with SAML!

![signin_with_saml](https://user-images.githubusercontent.com/143415/156901699-1b32af4e-99e2-4cb1-be4d-be0ee8a1de98.png)
