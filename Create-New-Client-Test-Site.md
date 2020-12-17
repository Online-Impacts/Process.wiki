## Create Site

_We are following these [general instructions](https://www.hostinger.com/tutorials/how-to-migrate-wordpress) using **Method 3**._

1. Log into [Hostinger cPanel](https://hpanel.hostinger.com) and [create a new site](https://hpanel.hostinger.com/hosting/onlineimpacts.org/domains/add-website).
2. Add domain:
    * If the client already has a live site, create the new site on an onlineimpacts.org subdomain (ex: client_name.onlineimpacts.org).
    * If the domain is new, use the client's domain as the website url.
3. Use the password generator built in to create a random password and store away for safe keeping (you can always reset the password if need be).
4. Submit
    * If you don't see the site popup in the cPanel right away, it can take a few minutes.
5. Go to the [Site List](https://hpanel.hostinger.com/hosting/) and manage the site you just created.

## Installing WordPress

1. In cPanel under your new site, go to `Website` > `Auto Installer` and select `WordPress`.
2. Settings:
  * Choose `https://`
  * Administrator Username: `oi_admin`
  * password: _use the magic wand icon password generator and save in a safe place_
  * Administrator Email: `cto@onlineimpacts.org` (or your online impacts email address)
  * Website Title: Your client's name (but this doesn't much matter because we'll be overwriting this on the boilerplate migration)
  * Language: Choose appropriate language of the website
  * Database: Create New Database
  * Updates: Update only to minor version
3. Go to `Advanced` > `SSL`
4. Click `Setup` and install the certificate
5. Go to `WordPress` > `Dashboard` and turn on `Force HTTPs`.
6. Go to `https://boilerplate.onlineimpacts.org/wp-admin/admin.php?page=ai1wm_export` and click `Export To…` and `File`.
7. Once export is done, Download Boilerplate
8. Log into WordPress (ex: `https://MY_SITE.onlineimpacts.org/admin`
9. Go to `All-In-One WP Migration` > `Import` and `Import From File`
10. Choose the export you created on the boilerplate site.

## Moving from Test to Live:

_TODO_