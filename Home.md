# Specification

## 1. Screen
![](https://i.imgur.com/a/0KkVOw2.png)

## 2. Summary
    User can input original URL and press Shorten button to have short URL, or can also customize yourself short URL if this short URL is not exists.

## 3. Item Description
 - Item 1: Input original text
 - Item 2: placeholder texts
 - Item 3: Button submit short URL
 - Item 4: Domain of website short URL
 - Item 5: Textbox to enter customize text
 - Item 6: Label instruction manual
 - Item 7: Short URL
 - Item 8: Copy button, to copy short URL into buffer
 - Item 9: Icon chart, press to view access chart on browsers

 ## 4. Operation
  * When user enter text into Item 1, Item 2 is hidden
  * Then click on Shorten button, if original URL is valid, short URL is showed in Item 7 and original URL is showed in Item 10
  * If user enter string in Item 5 and then click on Shorten button, if this string existed in database, a error notify is showed. If not, short URL in Item 7 is combination of Item 4 and Item 5
  * Click on Item 7 will redirect original link on new tab
  * User can press Copy button to copy short URL into buffer and click on icon Item 9 to view chart in new screen

  ## 5. Error

    When user press Shorten button, a error notify is showed if one of these case occurs:
- Input original text is empty
![](https://i.imgur.com/ji3IN59.png)

- Contain space between URL
![](https://i.imgur.com/xwaPjiB.png)

- Contain all number in textbox
![](https://i.imgur.com/JMcsedy.png)

- Contain UTF-8 characters
![](https://i.imgur.com/SDf1Zyd.png)
