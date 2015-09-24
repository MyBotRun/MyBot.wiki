* **V1**
 * Initial version

*  **V1.1**
 * Hog Riders added
 * Raid when camp > 90% 
 * Upgrade wall function fixed and optimized
 * Implemented a pause/un-pause function (activate using keyboard key "pause")
 * Adjustable slider to change the time between clicking "Next" when searching to eliminate out of sync issues
 * Added the ability to halt attack mode and only Train/dontate troops
 * Optimised Coding and reduced many lines for efficiency
 * GUI Improvments including tool tips added to functions giving an explanation as to what they do
 * Auto upgrading walls fix/optimizations
 * Ability to set a reserved amount of Gold/Elixir that remains untouched from auto wall upgrade
 * Locate Town Hall button fixed
 * Fix TH Detection
 * Folders restructured
 * Giant Donation bug fixed
 * More error checks to reduce out of sync and incorrect bot running, such as misclicks
 * Fixed the issue when the bot started when not at the village screen
 * Fixed Random training of Barbarian
 * Fixed issue When searching for a raid a random troop was sometimes deployed
 * Halt Attack (stay online/collect/donate troops)
 * Bully Mode added

*  **V1.1.1**
 * Quick fix for Village Search.

* **V1.2**
 * Add time for wait device connect
 * Add time u want end battle , default is 40s(for save king, queen)
 * Add Minion
 * Add atk only with full barrack(choice)
 * Add pause button
 * Fix bug bot run time
 * Fix bug auto wall
 * More powerfull train troop
 * when you got out of sync then you got in main screen again ... the bot attack already
 * Fix bug bully mode , recreate and redesign it for easy understand
 * Fix many bug on 1.1

* **V1.2.1**
 * Fix some issues which may have caused the bot to still wait for full army and not continuing to train anything else(custom troop)
 * Makethe auto device connect more effective

* **V2.0**
 * Complete GUI overhaul
 * New bot users no longer need to manually resize BlueStacks (simply launch the bot and BlueStacks and the bot will do the rest)
 * Fixed an issue where users would experience the Bot to hang upon launching
 * The ability to manually activate your Hero special abilities after your preferred time frame
 * The ability for your Hero's special ability to activate automatically activate when low health is detected
 * Improved attack option (TH outside)
 * Added Wizards as an extra troop
 * Added search reduction setup (resources will drop after x number of searches)
 * Added option to raid after troop capacity reaches "x%"
 * Donation chat requests now detect spaces between words
 * Bot checks for donation requests and recognizes them almost instantly
 * Added option for trophies (now includes minimum & maximum)
 * Added new Army composition
 * Added ability for the bot to not train troops (select "0" for Archers, Barbarians, Goblins)
 * Improved the battle end option which sometimes would return home with false Gold/Elixir detected changes
 * Improved stats page with more detailed information showing you exactly how your bot is performing.
 * Optimized certain functions to reduce the "out of sync" issue
 * Stats page overhaul giving much more detail as to how your bot is performing
 * Many other minor bug fixes

* **V3**
 * New image detection system in place
 * Auto detect collectors
 * Auto detect all barracks including dark barracks
 * Attack now (see a base you want to target and with a click of a button the bot will initiate the attack sequence)
 * Brand new donation system with the ability to whitelist/blacklist keywords
 * Improved character recognition
 * Much faster donation filling requests
 * Train all troops
 * Super fast village searching (default is 0 seconds)
 * Fixed wallbreaker detection bug
 * Much improved zooming out
 * Faster troop training
 * Smartest ever seen training system which will auto fill empty slots with archers ensuring your army camps are always full
 * Smart automatic attack modes (select weak base and it will still look for dead bases, select dead bases and the bot will also look for weak bases)
 * Auto detect your Town Hall (no more manually selecting it)
 * Lightning attack on DE storage now implemented
 * Added option to use Heroes to auto drop trophies
 * Boost spell factory option added wit hthe ability to select how many spells should be created before being used
 * Building coordinates now saved in a seperate config file so you can now share your bot settings with your friends
 * Auto upgrade building option added
 * Heroes automatically restore health by activating special abilities if not used in battle
 * Advanced troop deployment options added (drop troops on the redline, near Gold collectors/Elixir collectors & DE pumps
 * Brand new Weak Base feature which detects village Mortar and Wizard Towers
 * Removed GUI skin for lighter feel and better performance
 * Removed Bot preloader
 * Changed GUI to include tabbed options as apposed to buttons for future features

* **V3.0.1**
 * Hot Fixs
 * Fixed some stability issues
 * Fixed DonateCC not recognising text
 * More checks added to detect if Army Camp is full

* **V3.0.2**
 * Added automatic checks to ensure end user meets correct NET Framework version/VS ++

* **V3.0.3**
 * Fixed "cannot locate next button" issue
 * Fixed bug that sometimes made BS disconnect due to false reading on inactivity
 * Fixed rare case of the bot sometimes clicking on "boost" when not requested

* **V3.0.4**
 * Fixed train archer issue
 * Fixed train loop issue
 * Fixed train when boosted issue
 * No more bot not zoomout
 * Fastest detect "Device Connect" , dont worry, bot can see you connect by other device right away
 * Auto connect after "Coc Error Stop.."
 * Fastest detect OOS for comeback attack as soon as possible (previous 1 min, now only 3 ---> 10s)
 * Shorten tab descriptions so no scroll needed
 * Fix auto activate heroes by health , now it's possible to drop heroes in first wave
 * Change village search to make compatible bully mode and trophy mode and weak base mode
 * Fix remain troop with smart attack , no more troops not deploy
 * Fix problem with smart attack and number side = 1

* **V3.1**
 * FIX - Train HOGS after May 11 Update from SuperCell
 * FIX - Issues with chat request not read
 * FIX-  Issue with chat - stuck in donation
 * FIX - Unable to zoom out COC in bluestacks
 * FIX - Queen ability auto engage
 * FIX - Detection of some troops like dragons
 * FIX - Miss click on "Surrender" / "End battle"
 * FIX - Mod spend Gems to upgrade building
 * FIX - ArmyCamp not available
 * FIX - DropTrophy don't wait for 70% army when not using DeadBase attack
 * FIX - GUI: VillageSearch Delay starts at 0 second by default
 * Improve - Pushbullet
 * Improve - the Wall detection and Upgrade
 * Improve - the waiting for mainscreen
 * Improve - the Building upgrade with the minimun to save like walls.
 * Improve - Train Only 25 troops each time
 * Improve - the Pause/Stop button
 * Improve - RedArea zone detection
 * Improve - Don't click on the ClanCastle when already full (no Gems window)
 * Improve - DonateCC - dont click below the black area to prevent CoC close.
 * Improve - DonateCC - detect when Donate screen is partly hidden
 * Add - PushBullet remote and more stats
 * Add - Unbreakable mode - farm defenses
 * Add - Clan Castle option: Balance between the donation and castle use
 * Add - AttackReport: loot info after attack on log and on GUI more accurate
 * Add - GUI: Profile option to load/save config.ini
 * Add - GUI: Take Loot Snapshot can include Loot Info in filename
 * Updated: GUI tab PushBullet to Notify
 * Updated: GUI Credits

* **V3.1.1**
 * Fix - Bug OOS each search
 * Fix - PushBullet - AlertPBVillage and AlertPBLastAttack now available

* **V3.1.2**
 * Fix - Bug STOP button did not respond correctly.
 * Fix - PushBullet - Send a blank screenshot when drop trophies
 * Fix - PushBullet - AlertPBLastRaidTxt now available

* **V3.1.3**
 * Fix - PushBullet - Error: "Variable not declared"

* **V3.1.4**
 * Fix - Bot stuck at check main screen

* **V3.1.5**
 * Fix - Train loop and not attack
 * Fix - Stop button work immediately
 * Add- Train now can wait to full if it detected camp nearly full --> save time
It mean, when see camp nearly full: ex: 210/200 , it will not do other process(donate, collect,...), and only forcus on train for wait it full then attack
 * Improved - memory management
 * Improved - PushBullet, add "Delete All Messages"

* **V3.1.6**
 * Fix - Loop at the main screen.
 * Fix - If you stop it while its in that loop state it tries to attack your own base.
 * Fix - If you stop the bot while searching it starts spamming.
 * Fix - HALT ATTACK OPTION BREAKS.

* **V3.1.7**
 * Fix - PushBullet - Message for Wall upgrades with Gold or Elixir separated
 * Fix - PushBullet - Reduced number of calls/pushes to the PushBullet servers :-)
Note: If you don't use PushBullet, you can use v3.1.6 also.

* **V3.1.8**
 * Fix - Hide BlueStacks screen not working for some

