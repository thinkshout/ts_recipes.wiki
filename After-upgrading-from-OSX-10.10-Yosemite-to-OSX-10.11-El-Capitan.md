Get your local environment working again.

Homebrew:
```sh
# Change the ownership and permissions of /usr/local back to your user account.
sudo chown -R $(whoami):admin /usr/local

# Reinstall the command line developer tools.
xcode-select --install
```

