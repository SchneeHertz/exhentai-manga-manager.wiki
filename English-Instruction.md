## Instructions for using the software
### Library
1. In the settings, select the **Library Folder**, i.e. the folder where the manga archive or the manga image folder is stored, the requirements for the archive are as follows:
   * Supported zip, rar or 7z compression formats(there are some compressed packages because of the encoding reasons will fail to scan, it is recommended to unzip these packages and scan again)
   * Supported jpg, jpeg, png, webp, avif image formats
   * Compression-related functions are only supported on Windows_x64
2. The first time you import, click **Manual Scan** to start scanning the manga files in the library folder and extracting the covers
3. If you need to use a proxy to access the e-hentai or exhentai website, put your proxy server address into the settings, in a format similar to http://127.0.0.1:7890, Refer to https://github.com/TooTallNate/node-proxy-agent/blob/master/README.md
4. Wait for the scan to finish and click on **BatchGetMetadata**
   * If you have an account with exhentai, follow these steps to get the metadata
       1. Use a web browser to open the exhentai.org page that can be viewed normally
       2. Press F12 to bring up DevTools, switch to the Application page, expand Cookie in the left sidebar, then http://exhentai.org
       3. Copy the values of igneous, ipb_pass_hash, ipb_member_id to the input box of the settings
       4. Click **BatchGetExMetadata**
5. Support importing EX overall metadata database backup, [download link](https://sukebei.nyaa.si/view/3914574) [uploader page](https://sukebei.nyaa.si/user/gipaf23445)
   * If you have a large library, it is recommended to perform this step before BatchGetMetadata for the first time
   * If the library scan is before updating to 1.4.0, you need to perform **patchLocalMeta** first
   * In Settings - Advanced, **Import api_dump.sqlite**, select the downloaded and unzipped api_dump.sqlite file, and refer to the database download page for timeliness
6. When a new manga is added to the library folder, click Settings, **Manual Scan** to update the library
7. If you have more than one library folder, you can use [LSE](https://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html#Download) or the system's built-in [mklink](https://learn.microsoft.com/zh-cn/windows-server/administration/windows-commands/mklink) command to create symbolic links, connecting the other library folders to one of them. This enables efficient management of multiple libraries.


### Handling manga that failed to get metadata
1. Click on the cover of the manga on the home page to open the details dialog
2. Click **Edit Tag**
   * If you have the e-hentai or exhentai page address for that manga, the format is similar to http://exhentai.org/g/12345678/abcd123456
   * Fill in the eh/ex address input box, click on **Get Tag by Url**, then click on the **Show Tag**
   * If you don't have the page address for the manga, add tags on the right side of the details dialog, then click **Show Tag**
3. Usually, manga downloaded with EH's Archive Download function can automatically get the metadata by the default matching method, while manga downloaded by other methods have matching failure

### About Search
* Click on a tag on the right side of the detail dialog to quickly search for manga containing that tag
* Enter tags in the input box at the top of the home page, separating multiple tags with spaces, and enclosing tags containing spaces with "" in a format similar to "big breast" maid, then click Search
* Can be prefixed to the tag with the category, such as f:"big breasts", m:"condom"
* Add - before the search term to exclude it, for example "big breast" -maid or - "big breast" maid
* Add ~ before the search term to include additional results. For example, a b ~c will search for manga that satisfy (a and b) or c.
* Search for _tag-failed_ to display manga that have not gotten metadata correctly, _tagged_ for manga that have gotten metadata, and _non-tag_ for new manga that have not gotten metadata
* You can search English name, Japanese name, tag, status, category, and file path of manga
* In the settings to turn on or off the advanced search box, support for English and Chinese tags, support for multiple tags, but there are still unresolved problem

### About Reading
* Click the **Re|ad** button under the cover of the manga on the home page to enter reading mode
* After setting the image viewer program in the settings page, you can open the manga by clicking on **Read** button at the bottom left of the detail dialog box, I recommend using HoneyView, [OpenComic](https://github.com/ollm/OpenComic)
* Click on the cover of the detail dialog to open the built-in image viewer
   * Toggle scrolling mode and single page mode by click in the upper left corner, so on content and thumbnails
   * Read the manga by scrolling mode, use the mouse wheel to browse, press and hold the right edge of the picture to adjust the width of the picture
   * Read the manga by single/double page mode, mouse click on the page left and right to switch between the next page

### Keyboard Shortcuts
Global shortcuts display the menu bar when `Alt` is pressed, and the shortcuts for the built-in reader only work on the built-in reader page.
* `Esc`/`MouseButton3` Close current interface
* `Ctrl`+`E` Open settings
* `Ctrl`+`Q` Quit application
* `Ctrl`+`L`/`F6` Focus on search bar
* `Ctrl`+`S` Randomly sort current page of comics
* `Ctrl`+`+`/`Ctrl`+`=`/`Ctrl`+`WheelUp` Increase zoom level
* `Ctrl`+`-`/`Ctrl`+`WheelDown` Decrease zoom level
* `Ctrl`+`0` Reset zoom level 
* `F11` Switch to full screen mode 
* `Ctrl`+`M` Minimize application
* `F1` Open About page 

* `PageDown` In detail pages and built-in readers, jump to next comic book 
* `PageUp` In detail pages and built-in readers, jump to previous comic book 
* Built-in Reader Shortcuts:  
   * `→`/`↓` Next page in single-page and double-page mode, scroll down approximately one page in scroll mode.
   * `Ctrl`+`↓`/`Ctrl`+`→` Scroll down approximately one-tenth of a page in scroll mode.
   * `←`/`↑` Previous page in single-page and double-page mode, scroll up approximately one page in scroll mode.
   * `Ctrl`+`↑`/`Ctrl`+`←` Scroll up approximately one-tenth of a page in scroll mode.
   * `WheelUp` Previous page in single-page and double-page mode
   * `WheelDown` Next page in single-page and double-page mode
   * `Home` Jump to first page in all modes   
   * `End` Jump to last page in all modes   
   * `/` Insert an empty page at current position or cancel previously inserted empty pages in double-page mode, adjusting the order of double pages accordingly

### About the collection
* Click the **EditCollection** button on the home page to enter the collection editing page, the left side of the page shows the manga, which can be sorted by the search bar above and paginated below, and the right side of the page shows the existing collections
* Click the button on the top right corner to create a new collection and save it to exit the collection editing page
* After selecting an existing collection or creating a new collection, select the manga on the left side to add or remove the manga from the collection
* Drag the manga list on the right side to adjust the order of the manga in the collection
* When all manga in a collection are removed, the collection will be deleted when you save it
* The collection and normal manga will be displayed on the homepage at the same time, distinguished by the collection tag in the upper right corner
* When searching, if the manga in the collection meet the search criteria, the collection will be displayed
* When sorting, the information of the last manga in the collection will prevail

### Other
* The rating of E-hentai is displayed on the bottom side of the manga cover on the homepage, and can be changed
* Manga can be bookmarked by clicking the bookmark icon on the manga cover
* Right click on the manga cover can perform some functions in the detail dialog, such as get metadata, open manga directory, hide and delete manga, etc
* You can sort the manga on the home page by collection, bookmark, hide, add time, upload time, and rating
* Click the title of the detail dialog to jump to the E-hentai web page
* You can choose the default display of comments in the settings and switch the temporary display in the lower left button
* The **Hide Manga** button on the bottom left of the detail dialog box toggles whether the manga is displayed on the home page or not, and the hidden manga can be viewed by sorting "hidden only"
* The data files of the portable version are stored in the root of the software folder, you can transfer the existing data in the Roaming/software name folder (move cover folder, setting.json, bookList.json, collectionList.json files), after the transfer, you need to perform a **Manual Scan** to refresh the cover paths
* You can **Export** the metadata archive of the library based on the manga file Hash in the settings, and **Import** the archive after transferring the manga library or moving the files in the library.
* Right-click shortcut menu at cover, title, content and comments of the manga
* Click on the button on the left side of the search bar to open the folder tree view and select subfolders to browse
* The advanced settings can be set to use regular expressions to exclude files you don't want in the library. Regular expressions are useful but painful, so I hope you don't have to use this feature
* An example of **Exclude File**: ```.*(?<!.zip)$```: excludes all files with a non-zip suffix
* If you need to add multiple libraries to the software, you can use mklink to link multiple library folders to a single folder, and then add this folder to the software
* The menu bar is initially concealed, and pressing Alt will toggle its visibility.