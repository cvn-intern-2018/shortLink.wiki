


# 1 Specification
* [Screen](#screen)
* [Summary](#summary)
* [Item Description](#<descriptions)
* [Operation](#operation)
* [Internal specification](#intenalspec)
    * [Schema, data](#schema)
    * [Parameters of request](#parameters)
* [Check list](#checklist)

## <a name="screen"> 1.1 Screen



![](https://i.imgur.com/ynSZYNp.png)



## <a name="summary">1.2 Summary

> Display analytics data of Shortener  URL.

## <a name="description">1.3 Item descriptions

* Item 1: Popup tag shows original link.
* Item 2: The original link displays the first 64 characters.
* Item 3: Button click to copy original URL.
* Item 4: Popup notification.
* Item 5: Shorten link (text color is blue).
* Item 6: Button click to copy shorten URL (Background color is blue).
* Item 7: Time creates of shortening the link ( dd - mm - yyyy ).
* Item 8: Total clicks of shortening the link.
* Item 9: Drop-down menu to select time-frame will be analyzed. Include 2 hours, day, week, month, all time. (Default all time).
* Item 10: Image icon.
* Item 11: Number clicks in time_frame.
* Item 12: Space of chart( include **item 13** & **item 14**).
* Item 13: Name of the browser.
* Item 14: Number clicks of the browser.

## <a name="operation">1.4 Operation

* When opening the browser, add "+" sign to the end of the Shorten URL or click *item analyze* in Home screen to access the analysis page.

Example:  ![](https://i.imgur.com/Jpcdmv8.png)

* **Item 1** is hidden in default.
* When you mouse on **Item 2**, **Item 1** will appear.
* When you lick **item 3**:
    * Opacity of item 3 is decreased by 50%.
    * **Item 4** will show in 0.5s.
    * Content of **Item 4** is "Original link is saved in buffer".
    * Original link is saved in the buffer.
* When you lick **Item 6**:
    * Opacity of **Item 6** is decreased by 50%.
    * **Item 4** will show in 0.5s.
    * Content of **Item 4** is "Original link is saved in buffer".
    * Original link is saved in the buffer.
* When total clicks of ( **Item 8** ) are 0:
    * **Item 9** is hidden.
    * Content of **Item 11** is "No data to analyze"
    * **Item 12** is hidden.
    * **Item 13** & **Item 14** are hidden.
* When you select timeframe in Item 9:
    * If the sum of clicks in this timeframe is 0:
        * Chart of **Item 12** is empty.
        * **Item 13** & **Item 14** are hidden.
    * **Item 11** show the sum of number clicks in timeframe.
    *  Chart in **Item 12** will be changed. 
    
#<a name="intenalspec"> 2 Internal specification
  
## <a name="schema">  2.1 Schema, data
### Schema
> "access" table

   * Click [here](https://github.com/cvn-intern-2018/shortLink/wiki/Database) for more infomation.
    
   

### Data
> Operation on table 'access'

* SELECT
```
    SELECT FROM access WHERE id = id
    
```
* UPDATE
```
    UPDATE access SET clicked_time = new_clicked_time WHERE id = id AND browser = browser
```
##  <a name="parameters"> 2.2 Parameters of request

> List

* GET /
  <table>
    <th>Change type</th>
    <th>Parameters</th>
    <th>Value</th>
    <th>Note</th>
    <tr>
      <td>Modify</td>
      <td>url_shorten</td>
      <td>string</td>
      <td>url_shorten is needed to analyze</td>
    </tr>
  </table>

# 3 <a name="checklist">Checklist

## Show statistics of URL
* Success
    * Show correct information of URL
* Fail
    * Show incorrect information of URL
## Copy to buffer
* Success
   * Url_original or url_shorten are copied in the buffer.
    * Message "Success" has appeared when copy successfully
* Fail
    * Cannot copy in the buffer.
    * Message "Success" has appeared although copy fallible.
    * Message "Success" has appeared when copy successfully
## Show chart of URL
* Success
    * Show correct info of chart when change timeframe.
* Fail
    * Show incorrect info of chart when change timeframe.