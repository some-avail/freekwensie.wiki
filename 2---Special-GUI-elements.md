# Picklists
From 0.82 upward, some text-boxes have been upgraded to picklists; this goes for the paste-box and the expert-fields.
 * the picklists are populated from the respective files in the folder "lists", which you can customize with your own weblinks.
 * list-options can be shown by clearing the box and then arrow-down to show and pick the options.


# Include / exclude child-links

When retrieving child-links from a website, an additional filter can be set. The Include-box holds substrings from which the child-link must contain at least one. The subs are separated by a double comma, like: substring1,,substring2

This translates as: substring1 OR substring2 MUST be present for the child-link to be included in the list.

The exclude-box holds substrings which are excluded from the list. The subs are again separated by a double comma, like: substring1,,substring2

This translates as: Child-links with either sub1 OR sub2 OR sub3 will be excluded from the list.


# Freqs: alternative frequency-counting
This alternative counting  (FKW-version >= 0.79) is usefull in cases where many similar words are grouped as different ones, for example:  computer, Computer, computers and Computers are all separately frequency-counted under Normal counting.

The following values can be chosen:
* Normal counting, (default value) in which neither letter-case nor tailing characters are grouped.
* All lower case, in which all letters are converted to lower-case and thus a single grouping arises.
* Clip tailing -s, in which the last word-letter is clipped if it is an s, thus creating a grouping of singular and plural words for the English language.
* L.case + clipping, in which both upper options are combined two create a single grouping.

# Expert-boxes for special contents-listing
Normally, the third column contains the contents-list generated from the header-tag h1, h2, h3 etc. However, some websites - like bibliotecapleyades.net - use alternative headers. To create an alternative contents-list you can enter custom-tags for start- and end-positions. 

As an example we can take the following (a website with information on history either fake or real, for the reader to decide):
[https://www.bibliotecapleyades.net/esp_baalbek.htm](https://www.bibliotecapleyades.net/esp_baalbek.htm)

There you can use as start-tag: `size="4"` and as end-tag: `</font>`

After that, hit the profile-button, and the alternative headers are generated in the third column.
