Ah you are a developer great!

So you can do the following:
`ConsoleColorAPI.sendSuccess(prefixState, prefix, message, frame, line);`
There a message is output in green.
prefixState is the state whether the message should contain a prefix from you.
prefix you can make null if you have the state off if not you have to put a string here
message, should be self explaining
frame is if the message with the prefix should have a frame
line is if you want to leave space between frame and so (only works if frame on)


If you want to set the language of the player use
`LanguageSQL.setLanguage(player, <de-DE;en-US>);`
You can only chose one of them and without the <> and the ;.

If you want to getthe language of the player use
`LanguageSQL.getLanguage(player);`
You can get the language from the player.


## Coins
`MySQL.getCoins(player);`
`MySQL.getCoins(string);`
`MySQL.setCoins(player);`
`MySQL.setCoins(string);`
`MySQL.addCoins(player);`
`MySQL.addCoins(string);`
`MySQL.removeCoins(player);`
`MySQL.removeCoins(string);`