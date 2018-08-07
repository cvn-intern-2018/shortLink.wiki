   * [Class diagram](#<a-name="class-diagram"->class-diagram)
   * [Table](#<a-name="description">-description)
# Specification
 
## <a name="class diagram" >Class diagram

![](https://i.imgur.com/1vc3eEQ.png)

## <a name="description"> Table

### url

```
CREATE TABLE `url` (
  `id` bigint(20) UNSIGNED NOT NULL,
  `url_original` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `url_shorten` varchar(20) COLLATE utf8mb4_unicode_ci NOT NULL,
  `short_type` tinyint(4) NOT NULL,
  `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

ALTER TABLE `url`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `url_url_shorten_unique` (`url_shorten`);
  
  ALTER TABLE `url`
    MODIFY `id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=6;
```
**Description url table**

* **id**: BIGINT(20) unsigned auto increment.

* **url_original**: TEXT(2048) original link, Maximum 2048 characters.

* **url_shorten**: VARCHAR(20) Maximum 20 characters when user use customize.  
    * encode : 6 characters.
    * customize : 1-20 characters.

* **short_type**: TINYINT Type of shorten link.
    * Value 0: Encode link.
    * Value 1: Customize link.

* **created_at**: TIMESTAMP Time each create short link.


### access

```
 
CREATE TABLE `access` (
  `id` bigint(20) UNSIGNED NOT NULL,
  `url_id` bigint(20) UNSIGNED NOT NULL,
  `browser` tinyint(4) NOT NULL,
  `clicked_time` text COLLATE utf8mb4_unicode_ci NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

ALTER TABLE `access`
  ADD PRIMARY KEY (`id`),
  ADD KEY `access_url_id_foreign` (`url_id`);
  
ALTER TABLE `access`
  ADD CONSTRAINT `access_url_id_foreign` FOREIGN KEY (`url_id`) REFERENCES `url` (`id`);


```
**Description access table**

* **id**: BIGINT(20) unsigned auto increment.

* **url_id**: BIGINT(20) unsigned auto increment.

* **browser**: TINYINT(4)
    * 1: Chrome.
    * 2: Firefox.
    * 3: Opera Desktop.
    * 4: Safari.
    * 5: Microsoft Edge.
    * 6: Internet Explore.
    * 0: Others browsers...

* **clicked_time**: TEXT Time of access shorten url 

