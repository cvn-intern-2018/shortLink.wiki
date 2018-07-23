### Overview

![](https://lh3.googleusercontent.com/mAebh-uM8WuBQX7uRxlGAxEJOUnbNT4g4wi8gIZzNrL8iBDDjG6YSFjQMqUJSMCBwH8n-EfoU5h7kHZibdzfd5A-FZW1Ys13yPcSLhsL-ZeZE-Z4vLIEFfNnzS3R6DTP3YwgsMmnHwHGzUe66d6r9-DGi7FGxXHhLSsCnlX8V14g5Lb5ibX9wBx0sajuwhKZvLJqoflczo8cWPMhwH0i-tLSwohS8Z6WRdV9GnT-BFky6UdaL5tISdxIi0FHEQted341GAN2dYC6V9EQr-eNq_5K8I_rNdE-_nFtZtbpuRcV_UIqMk9zJdJkpsLN9tHcWuAElmTIgU5Cy3nRScI8ys3Wav3-lVO8w6DY5iztDdhkyjlUOuTiQQk373HdmowyzY-IxeTD-rqhsgo2uu-NSTHLvRWzVkZ0iO_XCrIFjwOPrH98NRTgPXmKo-6bKNxuA41iCeVDoeAlfM5bCvhlWDZOLST_95dNtw_AKrR2c6kYthZzetlxwfFIb-y9E_cY3TUO7mr4DFZE7-dpcHmSoyLUn7u4x5DQibzcqvcJiThSfegWru0Ile-U8plsJC_GHHTQcqEkWQwsqbTAqBNzdoz6D200nUw41UTUtA=w440-h273-no)

### Table 1: url

Describe the info of URL

* **id**: int(10) auto increment.

* ulr: TEXT(1000) original link, Maximum 2048 characters.

* short_url: varchar(20)

* num_click: int(11) number of click.

* time_create: timestamp Time each create short link.


### Table 2: info

* **id**: bigint(20) auto increment.

* id_url: int(10) foreign key of **id** in url.

* time_click: timestamp Time of click short link.

* browser: tinyint(4)