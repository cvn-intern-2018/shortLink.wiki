### Overview

![](https://i.imgur.com/yCHOxI5.png)

### Table 1: url

Describe the info of URL

* **id**: int(10) auto increment.

* ulr: TEXT(1000) original link, Maximum 2048 characters.

* short_url: varchar(20)

* num_click: int(11) number of click.

* time_create: timestamp Time each create short link.


### Table 2: info

* **id**: bigint(20) auto increment.

* id_url: int(10) foreign key of **id** in url table.

* time_click: timestamp Time of click short link.

* browser: tinyint(4)