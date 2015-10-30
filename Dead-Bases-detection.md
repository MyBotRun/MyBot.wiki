Code made by @AtoZ and @DinoBot:

Image Search  for a Dead (Inactive ) Village is made with several images , previous captured ,  in the file checkDeadBase.au3 you can see the code and the folder \Images\ too see the images.

***


 * The meaning of **E12F9**  - "E"lixir Level "12" Full F"ill "9"  

 * The meaning of **E12F7**  - "E"elixir Level "12" 1/3 "F"ill "7" 

You can see to level 6/7/8/9 @AtoZ made only with 100% Filled, 10/11/12 haves 3x % Filled **( 1/3 , 2/3 and 3/3 )**

***

$ZombieFileSets  - Variant Image to use organized as per Folder

@AtoZ made Folders with different kind of captures ( images ) each image use a specific tolerance , made 4 SET (folders) :
- ELIX1
- ELIX2
- ELIX3
- ELIX4

`Global $ZombieFileSets=4`

The BOT will use all 4 SETs( folders)

**This quote is from old Forum TBC.**

> SETA = Original PLUS NEW images (Thanks to Dinobot): Collectors 6 and up are now included.

> SETB= 2 side cut imgs.

> SETC= Condensed SetB imgs, less loops.


***

`$ZSExclude`

**This quote is from old Forum TBC :**

> $ZSExclude  = Exclude lowest collector level for ZombieSearch. 

> LowestCollector: $ZSExclude=0 means Search Lv6 up. Recommended Th9 = 2-3 (Start Elixir Lv9)


* $ZSExclude = 0 , search for for Collectors => Level 6 
* $ZSExclude = 1 , search for for Collectors => Level 7
* $ZSExclude = 2 , search for for Collectors => Level 8
* $ZSExclude = 3 , search for for Collectors => Level 9 

**This quote is from old Forum TBC :**
> $ZSexclude values will depend on your TH level. Basically every step excludes a collector based from the lows and fills.

> Recommended settings TH9= 2-3, TH8=1-2, TH7=0-1.
