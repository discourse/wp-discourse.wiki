##Common Settings

After installing and enabling the plugin, go to the plugin's settings page (found under `Settings->Discourse` on the WordPress dashboard.) To connect your WordPress site to your Discourse forum fill in the values for:

- **Discourse URL** (the base URL of your Discourse site)
- **API Key** (found under `Admin->API` of your Discourse site)

The **Publishing username** setting has a default value of `system`. As long as you haven't renamed the `system` user on your Discourse site, that default will be fine. You can also use the username of any administrator on your Discourse forum.

With these settings in place, scroll to the bottom of the wp-discourse settings page and click on **Save Changes**. This will generate a notice telling you whether or not you are now connected to Discourse.

##Publishing Settings

The **Published category** setting sets the default Discourse category into which your WordPress posts will be published. This can be adjusted for each individual post.

**Force category update** updates the plugin's list of categories that are available on the Discourse site.

##Comment Settings

To enable Discourse comments on your WordPress site select the **Use Discourse Comments** checkbox. To control _which_ comments appear on your site, adjust the settings for **Min number of replies**, **Min score of posts**, **Min trust level**, **Bypass trust level score**, and **Only import comments liked by a moderator**.

##SSO Settings

Check the **Enable SSO** checkbox to enable single sign on between your WordPress site and your Discourse forum. For SSO to work, the value for the **SSO Secret Key** setting must match the value for **sso secret** that is entered on your Discourse.

The SSO settings for Discourse are entered in the `Admin->Settings->Login` section.

- The **sso secret** value must match the value of the **SSO Secret Key** from your WordPress settings.
- The **sso url** is the URL of your WordPress login page. Unless you have reconfigured that on WordPress, the login page will be found at `http://yourdomain.com/login` or `https://yourdomain.com/login`.

You must also check the checkboxes for **enable sso** and **enable sso provider**.
