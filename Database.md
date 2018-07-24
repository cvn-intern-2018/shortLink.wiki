### Overview

![](https://i.imgur.com/A23HqE6.png)

### Table 1: url

Describe the info of URL

* **id**: int(10) auto increment.

* **original_url**: TEXT(2048) original link, Maximum 2048 characters.

* **shorten_url**: VARCHAR(20) Maximum 20 characters when user use customize.

* **time_create**: TIMESTAMP Time each create short link.

> Primary key : **id**

### Table 2: url_info

* **id**: bigint(20) auto increment.

* **id_url**: int(10) foreign key of **id** in url table.

* **time_click**: TIMESTAMP Time of click short link.

* **browser**: VARCHAR(20) Name of browser has been open.

> Primary key : **id**

> Foreign key : **id_url** references url(**id**) 