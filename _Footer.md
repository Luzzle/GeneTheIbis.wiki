## Command List

### Standard Commands

* **!socials** - Posts the TrashCanArmy linktree in chat
* **!discord** - Posts the TrashCanArmy Discord invite in chat
* **!sponsor** - LonelyKidsClub sponsor plug!
* **!merch** - Provides a link to purchase merch from the TCA shop
* **!id** - Posts Anthony and Dart's RL id's in chat
* **!pikalu** - Links to Pikalu's twitch channel
* **!artumeus** - Links to Emily's twitch channel
* **!donate** - Links to TheTrashCanArmy donation page
* **!anthony** - Anthony's command
* **!dart** - Dart's command
* **!silvrback** - Silvr's command
* **!cheat** - Cheat on your significant other
* **!dom** - Doms custom command
* **!geramus_** - Can I play?
* **!ghazzly** - Ghazzly's command
* **!howtoplay** - How to play
* **!hype** - Spams emotes
* **!insta** - Links to the TCA instagram account
* **!lurk** - Thanks for the lurk!
* **!luzzluz** - bad
* **!raid** - RAID
* **!rank** - Ranks the boys
* **!scrappycocoband** - Links to the SCCB spotify
* **!silvrdiscord** - Links to silvrs discord
* **!steam** - Links to Anthony's and Dart's steam accounts
* **!tiktok** - Links to the TCA tiktok account
* **!woosh** - WOOOSH


### Custom Systems

_Quote System_
* **!quote [optional parameter]** - Parameter is the the quote number, if not provided, quote is randomized, otherwise it checks the number to the total number of quotes and if the number is within the bounds returns the quote.
* **!addquote [quote]** - Checks if the user is a mod, then checks if the quote parameter is empty. If all areas of the criteria is fulfilled it adds the quote to the database.

_Custom Command System_
* **![custom command]** - For each message sent the bot checks if it matches with a custom command, if so it then returns the response connected.
* **!addcommand [command name] [command response]** - Checks if the user is a mod, then checks if both parameters are not empty. If it succeeds it then adds the command to the database.

_Queue System_
**Note**: This system is stored locally in memory to reduce latency server side
* **!queue** - Returns the current queue
* **!joinqueue** - Adds the user that sent the message to the current queue
* **!popqueue** - Checks if the user is a mod and if successful removes the first user in the queue

_Misc Stuff_
* **!bodyslam** - exactly what it sounds like
* **!divorce** - divorces the sender from the target, full marriage system still under development
* **!highfive** - also speaks for itself
* **!penis** - hehe penis length go brrr
* **!uptime** - returns the current stream uptime
* **!followage** - returns the current following time for the sender