## Overview
- [ ] Install latest version of the site locally with PHP 5.6 
- [ ] Run cron, clear logs, review site. Check for errors and warnings and note in task.
- [ ] Update core to Pantheon 7.61 (PHP 7.2 compat release)[https://github.com/pantheon-systems/drops-7] via `drupal-org-core.make`.
- [ ] Upgrade local to PHP 7.2.
- [ ] Rebuild site locally, run cron, clear logs, review site. Look for new errors/warnings. 

### Begin updating `drupal-org.make`:
- [ ] Review the [TS Recipes PHP7](https://github.com/thinkshout/ts_recipes/wiki/PHP-7-Updates) doc and patch, update, and apply security related updates. Update the source doc as needed.
- [ ] Note the results of the above work in this task using [this format](https://github.com/thinkshout/splc/issues/176#issuecomment-437535622). 
- [ ] Review the [PHP7 Update spreadsheet](https://docs.google.com/spreadsheets/d/13QIGHoWVbMZ-63qNioupHrZwRMyTy2Z_66ecgRdzSsw/edit#gid=594166102) for any issues and update accordingly.
- [ ] Rebuild site locally, run cron, clear logs, review site. Look for new errors/warnings. 
- [ ] Repeat until there are no further errors/warnings, all automated test notices are fixed/explained/noted, and the site is ready for client review and deployment.

## Release Steps - Dev and Test
- [ ] Merge PHP7 branch into master.
- [ ] Update core (upstream updates) on Pantheon dev if pending.
- [ ] Clone the Pantheon repo locally, update `pantheon.yml` in root to PHP7.2, push, verify.
- [ ] Deploy git code from master to dev on Pantheon.
- [ ] Log into dev, run `drush @dev-MYSITE.pantheonsite.io  updb` to apply updates on dev.
- [ ] Verify that the Pantheon test PHP version is 7.2.
- [ ] Run cron, clear logs, review site. Check for errors and warnings.
- [ ] Refresh test using live db and files. 
- [ ] Deploy dev code to test. Do *NOT* check the 'Run update.php?' flag.
- [ ] Log into test with `Drush uli`
- [ ] Run `drush @test-splc.pantheonsite.io  updb` to apply updates on test.
- [ ] Go to reports and run cron, clear logs, and then ensure that everything looks correct.
- [ ] Turn over to client for content/site inspection.

## Live Deploy
- [ ] Ensure client has a 'No updates' window. If they have edge-caching, extend to 30 minutes.
- [ ] Run backups on live at the beginning of the no-updates window. 
- [ ] Refresh test db from live and run `drush @test-MYSITE.pantheonsite.io  updb` to apply updates.
- [ ] Deploy to live. Do *NOT* check the 'Run update.php?' flag.
- [ ] Run `drush @live-MYSITE.pantheonsite.io  updb` to apply updates.
- [ ] Go to reports and run cron, clear logs, and then ensure that everything looks correct.
- [ ] Restore cache settings. 
