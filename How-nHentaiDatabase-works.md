Table of Contends
* [The data structure](#the-data-structure)
* [The inside of the main program](#the-inside-of-the-main-program)
* [The updater]

## The data structure
nHentaiDatabase uses two separate folders. The more known one is the installation folder.  
Within this folder the program runs.  

The more important folder is the appdata folder. (different names on Windows, Linux and MacOS). In this folder all the magic happens.  
The folder structure looks like this:  
<pre>
📦nHentaiDatabase
 ┣ 📂randomPhotos
 ┃ ┣ 📜0_low.jpg
 ┃ ┣ 📜0_medium.jpg
 ┃ ┣  ...
 ┃ ┣ 📜199_low.jpg
 ┃ ┣ 📜199_medium.jpg
 ┣ 📂savedPhotos
 ┃ ┣ 📜177013_low.jpg
 ┃ ┣ 📜177013_medium.jpg
 ┃ ┣ 📜177013_original.jpg
 ┣ 📂userData
 ┃ ┣ 📜nHentaiDatabaseCompleted.nhdb
 ┃ ┣ 📜nHentaiDatabasePlanToRead.nhdb
 ┃ ┣ 📜nHentaiDatabaseReading.nhdb
 ┃ ┣ 📜nHentaiDatabaseSettings.nhdb
 ┃ ┗ 📜updateInformation
 ┗ 📜nHentaiDatabase v1.5.9.jar
</pre>

In `📂randomPhotos` are 200 random generated pictures saved. They are used for the SFW mode in nHentaiDatabase.  
In `📂savedPhotos` are all the covers of the doujins saved nHentaiDatabase located.  

The extensions `_low`, `_medium` and `_original` represent the different use cases of the pictures.  
`_low` is used in the table and `_medium` is displayed when a entry gets inspected.

In `📂userData` all three tables are located. Also the settings and some information for the update procedure.
The contends of the table save files look like following: 
<pre>
null
https://t.nhentai.net/galleries/987560/cover.jpg
177013
METAMORPHOSIS
shindol
225
plan to read
0
10
group, stockings, anal, schoolgirl uniform, nakadashi, blowjob, ahegao, incest, double penetration, dark skin, x-ray, impregnation, mind break, mmf threesome, pregnant, story arc, drugs, prostitution, piercing, blackmail, gyaru, deepthroat, snuff, already uploaded, vomit, full body tattoo, moral degeneration, 
*-*
</pre>
Each row represents a column in the table.
| number | cover | id | title | author | pages | status | times read | rating | tags |
|-|-|-|-|-|-|-|-|-|-|
| the number<br>in the list | the URL to<br>the cover | the id on <br>nHentai | the tile<br>of the <br>doujin | the author<br>of the<br>doujin | how much<br>pages the<br>doujin has | the current<br>status<br>(plan to read,<br>reading, completed) | How many<br>times the<br>doujin was<br>read | the rating<br>of the<br>doujin | the tags<br>on nHentai |

The last file is a copy of the current running version of nHentaiDatabase.  

## The inside of the main program

To see all the classes and Methods you can simply go to [this](https://philippbleimund.github.io/) page.

<img src="">