Clone the repo/PR and make sure npm, composer & yarn are installed.

Run:
- composer install
- yarn install --frozen-lock
- yarn run build
- yarn run dist

This should create the plugin zip file.


To clean cache and make the changes from Staging appear in the Plugin - use Transients plugin to delete the Transients (tiob_sites)