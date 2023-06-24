# The options-file
In the options-file, alternative values for quite some variables can be set, if defaults are unsatisfactory. The file is named freek_settings.conf and it is a normal text-file.

The file starts with a little self-documentation, then there are option-sections for co-fitting items.
Per option-line there are four fields related to the option:
Name, value, description and value-list.

The fields are separated by a triple underscore-sign, so one gets something like this:
varname___value___here is the description___val1,,val2,,val3

The value-list is often not used and thus omitted. It is advised to use lower case letters, so that no doubts about that can arise.

## Clarification of some special options

* freq-word-length___3___the minimal length of words used for frequency-count___
  
  The number 3 is assuming that you have noise-words generated; otherwise a more sensible number would be >= 7, or you get words like "the" "this" "that" and so on.

* port-number 5200 is used for production (end-user usage), and 5180 for development (by the programmer).

* max-content-items___15___the number of items in the content-list___

  This applies when the expert-fields are filled in, the third column shows the customized content.

* max-header-items___15___the number of items in the header-list___

  This applies when the expert-fields are NOT filled in, the third column shows the default header-extraction, like h1, h2, h3 etc.
