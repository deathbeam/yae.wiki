For distribution on the Google Play Store you have to [sign your APK](http://developer.android.com/tools/publishing/app-signing.html). You can also sign your JAR to prevent users from modifying data of your game and hacking it.

To sign your APK or JAR, simply add something like this to `config.yml`

```yaml
  sign:
    storeFile: "/path/to/your/keystore"
    storePassword: "yourStorePassword"
    keyAlias: "yourAlias"
    keyPassword: "yourKeyPassword"
```

And now, let's explain them:

  * **storeFile**: Put here **absolute** path to your keystore file. To generate your own keystore file you can run `keytool` from command line.
  * **storePassword**: The store password you specified when you created your .keystore file
  * **keyAlias**: The key alias you specified when you created your .keystore file
  * **keyPassword**: The key password you specified when you created your .keystore file

