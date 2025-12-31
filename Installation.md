## Using an external service
You can use either CommaFeed or NewsBlur for this purpose.

1. Create an account on CommaFeed: https://www.commafeed.com/#/register
1. Add some RSS feeds to your CommaFeed account
1. In the "rssreader.koplugin" folder, `rssreader_configuration.sample.lua` → rename/copy to `rssreader_configuration.lua`
1. Fill the commafeed part in this file: update username and password, and change the `active = false` to `active = true`
1. Copy the "rssreader.koplugin" folder into your plugins folder and restart KOReader
1. On the plugin's main screen, you can use the CommaFeed 1 option to display your feeds.