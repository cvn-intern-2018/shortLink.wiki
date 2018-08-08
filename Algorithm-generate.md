# **How to generate short URL**

- Key short URL: consist of 6 characters from string A: 'abcdefghilmnopqrstuvwxyzABCDEGHIJKLMNOPQRSTUVWXZ012345789-' except some characters in string B: 'kjY6F'. It includes 58 letters.
- We will save temporaryly with short_url field is a string be generated from Uuid. Then, we get this id and encode it.
- We convert id from factor 10 to factor 58, then mapping with each letter in string A. If the length of key short is less than 6, we random a number in the range [0- (length(B)-1)], mapping with each letter in string B and add before key short. Continue to do that until the length of key short equal 6.
- We update short_url field with above encode string.
- Because each letter in string B is not equal with each letter in string A, so generating result will not be duplicated.

### Example:
 - We got id is 129
 - We convert to factor 58
    - 129<sub>10</sub> = 58<sup>1</sup>x2 +  58<sup>0</sup>x13
    - Mapping with above string A, we have key: pc
    - Random 4 letters from string B and add before key short, key short can be: kjkjpc

- When access http://cus.dev.cybozu.xyz/kjkjpc on the browser, it finds in the database with WHERE short_url = 'kjkjpc' and redirect