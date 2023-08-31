# The options-file (freek_settings.conf)
In the options-file, alternative values for quite some variables can be set, if defaults are unsatisfactory. The file is named freek_settings.conf and it is a normal text-file.

[View the options-file, named: freek_settings.conf](https://github.com/some-avail/freekwensie/blob/main/mostfiles/freek_settings.conf)

The file starts with a little self-documentation, then there are option-sections for co-fitting items.
Per option-line there are four fields related to the option:
Name, value, description and value-list.

The fields are separated by a triple underscore-sign, so one gets something like this:
varname___value___here is the description___val1,,val2,,val3

The value-list is often not used and thus omitted. It is advised to use lower case letters, so that no doubts about that can arise.
The current option-file can be viewed here:


## Clarification of some special options

* port-number 5200 is used for production (end-user usage), and 5180 for development (by the programmer).

* ```pastebox-default___https://www.qwant.com/?&t=web&q=___the default weblink for the pastebox___```

  The default weblink / parentlink is usually a search-engine. Since Bing has been a bit buggy lately Qwant has been set as the new default. Just a few search-engines can be parsed, most are not parsable. They may be parsable with different parameters which I still have to investigate.

* freq-word-length___3___the minimal length of words used for frequency-count___
  
  The number 3 is assuming that you have noise-words generated; otherwise a more sensible number would be >= 7, or you get words like "the" "this" "that" and so on.

* max-content-items___15___the number of items in the content-list___

  This applies when the expert-fields are filled in, the third column shows the customized content.

* max-header-items___15___the number of items in the header-list___

  This applies when the expert-fields are NOT filled in, the third column shows the default header-extraction, like h1, h2, h3 etc.

* subs-not-in-childlinks___none___exclude these substrings from the child-links___bing.com,,qwant,,youtube,,jpg,,jpeg,,svg,,microsoft,,mp3,,mp4

  The value-list above has the same effect as the exclude-box in the grapical user-interface (GUI).

* max_short_items___18___maximal number of short items of intro-text___

  The introtext holds a short summary of the website-texts. Sometimes however, a lot of short mini-items shown first, like for example a menu or so. In that case max_short_items maximizes the number of short items; that is, the first longer line is being searched and the introtext continues from there.

