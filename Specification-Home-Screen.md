# Specification

## 1. Screen
![](https://i.imgur.com/fRDuTYC.png)

## 2. Summary
User can inputs original URL and clicking on Shorten button to have short URL


## 3. Item Description
 - Item-1: Input original text
 - Item-2: Placeholder text
 - Item-3: Label for Item-4, Item-5
 - Item-4: Label domain of website
 - Item-5: Textbox to enter customize text
 - Item-6: Label notify error for original URL
 - Item-7: Label notify error for custom URL
 - Item-8: Button submit short URL
 - Item-9: Groupbox for shorten result
 - Item-10: Label for Item-11
 - Item-11: Original link
 - Item-12: Label for Item-13, Item-17
 - Item-13: Groupbox short URL 
 - Item-14: Short link
 - Item-15: Copy button
 - Item-16: Icon chart

 
 ## 4. Operation
  * By default, Item 6,7,9 are hidden
  * If Item-1 is empty, Item-2 is shown. When user inputs some characters into Item-1, Item-2 is hidden
  * When user clicks on Item-8:
    * If Item-1 is [invalid](#invalid), Item-6 is shown
    * If Item-5 is empty
      * If original URL (Item-1) has existed in the database with generating type, it accesses in the database and show all in Item-13 (One original link can have more than 1 short link, one is generated, others are customized)
      * If not, key short will be generated. We check until key short doesn't has in database and show in Item-13

    * If Item-5 is not empty (minimun is 7 and maximum is 20 letters): Only input alphabet character, number, underline and horizontal line(horizontal line not be placed at the first of string)
      * If customize URL(Item-6) has existed in the database, Item-7 is shown
      * If not, customize URL is saved in database and show in Item-13 
 
  * When user clicks on Item-14: It will redirect to original URL 
  * When user clicks on Item-15: Short URL is copied into the clipboard. 
  * When the user clicks on Item-16, a new screen appears in a new tab. In this screen, we will see information of short link(total click, creation time,...) and chart of this short link
  * In addition, you can add plus character(+) at the end of short URL to view data analytic chart


 ## <a id="invalid">5. Valid URL Rule</a>
  - The correct URL structure includes
    - Internet Protocol (optional)
    - Domain and sub-domain (require)
    - Path (optional)
  - In which, path include follow rules
    - Not contain space letter between URL

