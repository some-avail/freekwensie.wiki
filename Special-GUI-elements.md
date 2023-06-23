# Include / exclude child-links

When retrieving child-links from a website, an additional filter can be set. The Include-box holds substrings from which the child-link must contain at least one. The subs are separated by a double comma, like: substring1,,substring2

This translates as: substring1 OR substring2 MUST be present for the child-link to be included in the list.

The exclude-box holds substrings which are excluded from the list. The subs are again separated by a double comma, like: substring1,,substring2

This translates as: Child-links with either sub1 OR sub2 OR sub3 will be excluded from the list.


# Freqs: alternative frequency-counting
The following values can be chosen:
* Normal counting (default value) in which neither letter-case nor tailing characters are grouped.
* All lower case in which all letters are converted to lower-case and thus a single grouping arises.



