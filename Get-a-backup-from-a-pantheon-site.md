Install this function (Terminus Backup Get) in ~./zshrc and then restart your terminal.

To grab the production database for learning-to-give the command is:

```
tbg learning-to-give live
```

```
tbg() {
  drush sql-drop
  dburl=$(terminus backup:get $1.$2 --element="db");
  wget -Odatabase.sql.gz "$dburl" ;
  echo "Unzipping file...";
  gunzip -f database.sql.gz ;
  $(drush sql-connect) < database.sql;
}
```