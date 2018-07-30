   * [Class diagram](#<a-name="class-diagram"->class-diagram)
   * [Table](#<a-name="description">-description)
## Specification
 
### <a name="class diagram" >Class diagram

![](https://i.imgur.com/jJw1sfI.png)

### <a name="description"> Table


* **id**: int(10) auto increment.

* **url_original**: TEXT(2048) original link, Maximum 2048 characters.

* **url_shorten**: VARCHAR(20) Maximum 20 characters when user use customize.  

* **short_type**: TINYINT Type of shorten link.
    * Value 0: Encode link.
    * Value 1: Customize link.
* **url_info**: LONGTEXT Save info of url in format ( n-yyyymmddhhmmss )
    * n: number of browser:
        * 1: Chrome.
        * 2: Firefox.
        * 3: Opera Desktop.
        * 4: Safari.
        * 5: Microsoft Edge.
        * 6: Internet Explore.
        * 0: Others browsers...
    * yyyy: year
    * mm: month
    * dd: day
    * hh: hour
    * mm: minute
    * ss: second
* **created_at**: TIMESTAMP Time each create short link.

> Primary key : **id**


```
 CREATE TABLE `url` (
   `id` bigint(20) UNSIGNED NOT NULL,
   `url_original` text COLLATE utf8mb4_unicode_ci NOT NULL,
   `url_shorten` varchar(20) COLLATE utf8mb4_unicode_ci NOT NULL,
   `short_type` tinyint(4) NOT NULL,
   `url_info` longtext COLLATE utf8mb4_unicode_ci NOT NULL,
   `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
 )  ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
 
  ALTER TABLE `url`
     ADD PRIMARY KEY (`id`),
     ADD UNIQUE KEY `url_url_shorten_unique` (`url_shorten`);
```