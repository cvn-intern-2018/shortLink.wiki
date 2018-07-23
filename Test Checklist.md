### Overview
Describe test case for testing can happen in the web application Shortener URL.
### Feature

##### 1. Input Original URL or Create Customize Shortener URL

* Success

    * Input valid as URL defined by RFC-3986 in the textbox. 
    
    * Input shortened URL except for URL of the website.
    
* Failure 

    * Input invalid URL in the textbox. Don't flow rules for length, character, rules.
    
    * Value of textbox is empty but click on submit button "Short Link".
    
    * Get URL of the website go to create short URL.
    
    * Input customize shortener URL exists in the database.
    
    * When have hacker attack( ex: SQL injection,...)
    
##### 2. Redirect User To Original URL

* Success

    * Valid Original URL. When Short URL has been created. Click Short URL will redirect user new tabs to the web page of the original URL. 
    
* Failure

    * Input invalid URL.
    
     * When have hacker attack( ex: SQL injection,...)

##### 3. Analytics Data & Draw Chart UI

* Success

    * Add a plus appended at the end of the valid short URL to view the analytics data.
    
    * Displayed the analytics data on the chart with all-time special month have 28,29,30,31 days.
    
* Failure

    * Input invalid URL.

    *  When have hacker attack( ex: SQL injection,...)

##### 4. Support on Browser 

* Chrome 35+

* Firefox 31+

* Safari 7+

* Opera

* Microsoft Edge

* IE 11.1+