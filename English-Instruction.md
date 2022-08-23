## Instructions for using the software
### Library
1. In the settings, select the library folder, i.e. the folder where the manga archive or the manga image folder is stored, the requirements for the archive are as follows:
   * Supported zip, rar or 7z compression formats(there are some compressed packages because of the encoding reasons will fail to scan, it is recommended to unzip these packages and scan again)
   * Supported jpg, jpeg, png, webp, avif image formats
   * Compression-related functions are only supported on Windows_x64
2. The first time you import, click Force Rebuild Comic Library to start scanning the comic files in the library folder and extracting the covers
3. If you need to use a proxy to access the e-hentai or exhentai website, put your proxy server address into the settings, in a format similar to http://127.0.0.1:7890, Refer to https://github.com/TooTallNate/node-proxy-agent/blob/master/README.md
4. Wait for the scan to finish and click on Batch Get Metadata
   * If you have an account with exhentai, follow these steps to get the metadata
       1. Use a web browser to open the exhentai.org page that can be viewed normally
       2. Press F12 to bring up DevTools, switch to the Application page, expand Cookie in the left sidebar, then http://exhentai.org
       3. Copy the values of igneous, ipb_pass_hash, ipb_member_id to the input box of the settings
       4. Click Batch Get EX Metadata