# Specification

## 1. Screen
![](https://i.imgur.com/E2dYQ1y.png)

## 2. Summary
    User can input original URL and press Shorten button to have short URL,
 or can also customize yourself short URL if this short URL is not exists.

## 3. Item Description
 - Item-1: Input original text
 - Item-2: placeholder texts, it will be hidden if user input link
 - Item-3: Button submit short URL
 - Item-4: Domain of website short URL
 - Item-5: Textbox to enter customize text
 - Item-6: Original URL, default is hidden
 - Item-7: Short URL area, default is hidden
 - Item-8: Short URL area generate by algorithm
 - Item-9: Short URL area is customized by user, default is hidden
 - Item-10: Short URL
 - Item-11: Copy button, to copy short URL into buffer
 - Item-12: Icon chart, press to view access chart on browsers
 - Item-13: Label notify error when short URL already exists, default is hidden

 ## 4. Operation
  * When Item-3 is clicked:
    * When input into Item-1, Item-2 is hidden
    * If Item-1 is invalid, a error notification is showed as ***5. Error*** catalogue
    * If Item-1 is valid, Item-6 and Item-7 is showed
        * If original url do not exist in database, short URL will be generated and showed in Item-8
        * If original url existed in database, its will access in database and show in Item-8   and can also Item-9 (One original link can have maximum 2 short link,one is generated, one is customized)
  * When Item-5 is entered, condition is Item-1 is entered
    * If it existed in databse, Item-13 is showed
    * If not, customize URL is saved in database and Item-6 and Item-9 are showed
 
  * When click Item-10: It will redirect to original URL in new tab
  * When click Item-11: Short URL is coped into buffer. You can paste into path to redirect to original URL
  * When click Item-12, a new screen appear in new tab. In this screen, we will see information of short link(total click, creation time,...) and chart of this short link

  ## 5. Error

    When user click Shorten button, a error notification is showed if one of these case occurs:
- Input original text is empty
![](https://i.imgur.com/ji3IN59.png)

- Contain space between URL
![](https://i.imgur.com/xwaPjiB.png)

- Contain all number in textbox
![](https://i.imgur.com/JMcsedy.png)

- Contain UTF-8 characters
![](https://i.imgur.com/SDf1Zyd.png)
