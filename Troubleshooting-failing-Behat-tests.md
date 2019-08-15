Options:
* Use the behat.local.yml.sample file to create behat.local.yml. Enter all relevant data.
* Test the behat steps manually.
* In the Behat test file (behat/features/*.feature), replace the `Then ...` with `Then show last response`. In behat.yml, add `show_cmd: '/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome %s'` under `extensions:`, `Behat\MinkExtension:`. You can also try `Then print last response`.
* Temporarily remove all Behat test files except the ones that are failing so repeated tests will run quicker. Remove all non-failing tests from the files that are left as well.
* Set breakpoints in features/bootstrap/FeatureContext.php