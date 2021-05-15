Table of Contends
* [The data structure](#the-data-structure)
* [The inside of the main program](#the-inside-of-the-main-program)
* [The updater](#the-updater)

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
group 
*-*
</pre>
Each row represents a column in the table.
| number | cover | id | title | author | pages | status | times read | rating | tags |
|-|-|-|-|-|-|-|-|-|-|
| the number<br>in the list | the URL to<br>the cover | the id on <br>nHentai | the tile<br>of the <br>doujin | the author<br>of the<br>doujin | how much<br>pages the<br>doujin has | the current<br>status<br>(plan to read,<br>reading, completed) | How many<br>times the<br>doujin was<br>read | the rating<br>of the<br>doujin | the tags<br>on nHentai |

The last file is a copy of the current running version of nHentaiDatabase.  

## The inside of the main program
Disclaimer: Im not a professional programer (Im currently a 16 year old German). I tried my best to create clean code but sadly my main class is a little messy (ca. 3570 lines). But my defense is that it takes around 2000 lines only to initialize all the swing components.

As you already read i build my program with Java Swing. I know it is very old and not very fast. But who cares. ¯\_(￣ｰ￣)_/¯  
The good thing on Swing is that it is really old --> lots of tutorials for me. : )  
Also Swing is highly customizable. I wrote for a lot components my own renderers so i can accomplish the desires look (Who needs a finished look and feel ; ) ).
When you have Questions about my code or found a bug you can get in contact with me via the [Issues](https://github.com/PhilippBleimund/nHentaiDatabase/issues) or write me on [discord](https://discordapp.com/users/406540701762060318/).  

To see all the classes and Methods you can simply go to [this](https://philippbleimund.github.io/) page.

## The updater
In the following diagram you can see the communication between the updater and nHentaiDatabase.

<img src="https://svgshare.com/i/XJv.svg">