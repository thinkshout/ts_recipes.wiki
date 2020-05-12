Options:
* Use the behat.local.yml.sample file to create behat.local.yml. Enter all relevant data.
* Test the behat steps manually.
* In the Behat test file (behat/features/*.feature), replace the `Then ...` with `Then show last response`. In behat.yml, add `show_cmd: '/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome %s'` under `extensions:`, `Behat\MinkExtension:`. You can also try `Then print last response` -- particularly helpful on Circle.
* Temporarily remove all Behat test files except the ones that are failing so repeated tests will run quicker. Remove all non-failing tests from the files that are left as well.
* You can run a single behat feature by setting the `default: suites: default: paths:` in `behat/behat.yml` to a specific feature file, like `- %paths.base%/features/authentication.feature`
* You can also run a set of behat tests by passing in a tag: `robo test --tags=my_test`. These tags are located at the top of a test and preceeded by an @ symbol: `@my_test`.
* Set breakpoints in features/bootstrap/FeatureContext.php

If tests are failing only on circle.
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