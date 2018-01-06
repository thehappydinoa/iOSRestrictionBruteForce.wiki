1. Find iOS backups

- [Windows 7, 8, or 10](/thehappydinoa/iOSRestrictionBruteForce/wiki/Find-iOS-backups-in-Windows-7,-8,-or-10)
- [macOS](/thehappydinoa/iOSRestrictionBruteForce/wiki/Find-iOS-backups-on-your-Mac)

2. Search for the file [`398bc9c2aeeab4cb0c12ada0f52eea12cf14f40b`](/thehappydinoa/iOSRestrictionBruteForce/blob/master/docs/398bc9c2aeeab4cb0c12ada0f52eea12cf14f40b) within the backup

3. Open with preferred [XML](https://wikipedia.org/wiki/XML) editor or browser

Will look similar to this:
```xml
<plist version="1.0">
<dict>
    <key>RestrictionsPasswordKey</key>
    <data>r3JS9BgcHea1hxFIeAAR7z0Il2w=</data>
    <key>RestrictionsPasswordSalt</key>
    <data>osz+8g==</data>
</dict>
</plist>
```

4. Copy `RestrictionsPasswordKey` and enter it when asked for a Secret Key

5. Copy `RestrictionsPasswordSalt` and enter it when asked for a Salt
