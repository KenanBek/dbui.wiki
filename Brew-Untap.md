The very first version of `dbui` used the following cask:

```shell script
brew tap kenanbek/dbui https://github.com/KenanBek/dbui
```

But it turns out that cask URL is case-sensitive, hence `https://github.com/KenanBek/dbui != https://github.com/kenanbek/dbui`.

And this prevents upgrade to the new versions.

To fix this, you will need to first uninstall `dbui`:

```shell script
brew uninstall dbui
```

And then, untap `kenanbek/dbui`:

```shell script
brew untap kenanbek/tap
```

After this is done, try to tap and install with the most recent version:

```shell script
brew tap kenanbek/dbui https://github.com/kenanbek/dbui
brew install dbui
```

Once this is done, all future version might be install (upgraded) with `brew upgrade dbui`.
