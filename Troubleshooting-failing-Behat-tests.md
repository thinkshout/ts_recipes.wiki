## Local development
* Use the behat.local.yml.sample file to create behat.local.yml. Enter all relevant data.
* Test the behat steps manually.
* In the Behat test file (behat/features/*.feature), replace the `Then ...` with `Then show last response`. In behat.yml, add `show_cmd: '/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome %s'` under `extensions:`, `Behat\MinkExtension:`. You can also try `Then print last response` -- particularly helpful on Circle.
* Temporarily remove all Behat test files except the ones that are failing so repeated tests will run quicker. Remove all non-failing tests from the files that are left as well.
* You can run a single behat feature by setting the `default: suites: default: paths:` in `behat/behat.yml` to a specific feature file, like `- %paths.base%/features/authentication.feature`
* You can also run a set of behat tests by passing in a tag: `robo test --tags=my_test`. These tags are located at the top of a test and preceeded by an @ symbol: `@my_test`.
* Set breakpoints in features/bootstrap/FeatureContext.php

## Local trouble where the error mentions "curl"
* "cURL error 6: Could not resolve" or "curl error 7: Connection refused": Try `brew uninstall --ignore-dependencies curl-openssl`
* "cURL error 60: SSL certificate problem: unable to get local issuer certificate": edit behat.local.yml to use an http rather than an https URL

## If tests are failing only on circle.
* First make sure you're trying the same tests in the same way on your local: Set your RoboFile.php `databaseSourceofTruth` to FALSE:

   ```
   class RoboFile extends \ThinkShout\RoboDrupal\Tasks
   {
   ...
     protected function databaseSourceOfTruth() {
       return FALSE;
     }
   }
   ```

   Sometimes tests pass on your local because you're using a database that adds content that a Behat test is looking for.

* SSH into circle to run the tests -- you can "Rerun job with SSH" to get access to the environment circle builds.

* To debug tests on circle, run:
   ```
   cd $CIRCLE_WORKING_DIRECTORY
   export PATH="./vendor/bin:../vendor/bin:/root/.composer/vendor/bin:$PATH
   behat --config [path/to/behat]/behat.ci.yml --profile ci --tags [a tag you want to test]
   ```

   You can also edit the feature directly to print out the last result:

   ```
   vi [path/to/feature]/myfeature.feature
   ```

   Find the line that's failing and place this:
   ```
   And print last response
   ```

   That prints the page you see to stdout so you can copy/paste into a file on your local machine and debug.

* Check the error logs. If something goes wrong, there might be a watchdog message. You can use drush to review these on Circle:

   ```
   drush watchdog:list
   ```