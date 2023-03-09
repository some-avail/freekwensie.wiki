## Freekwensie-documentation

### Setting up noise-words for your language.

Freekwensie (fkw) thanks its name to the important function of counting word-freqencies. The freqs give an important clue what a website is about. From FKW 0.75 onward, FKW can filter noise-words from showing up in the freq-list. Noise-words are words that are used so frequently that they give no clue what the website is about, like the words: the, an, have, is, can etc.

Before, FKW listed only words with lenghth >= 7 to avoid the most used noise-words, but now a noise-words-list can be generated and used to prevent them from showing up in the freq-lists. The lenghth is >= 3 from now on.

To set up noise-words, click on the button in top-right. A new tab will open, named noisework. On the left you see list of source-files you use before you can go on. So the procedure is as follows:
* create a source-file of the format: noise\_sources\__**language\_subject**_.dat;  so for example noise\_sources\_chinese\_generic.dat for the chinese language, not for a specific subject.
* you must feed html-docs to the generator for it to create a noise-words-list. For a generic list you must pick from diverse sources. An example-line is: 0___some-web-addres.html, or: 1___other-web-address/html. For the zero / type-0 docs only the named doc is fed to the generator, for the one / type-1 docs all the sublinks of the doc are fed to the generator. The separator is a triple underscore. By using a 1, you could do with 3 to 5 (or more) links depending on your quality-requirements.
* fill in the treshold-fraction (>0 and <1) and the maximal number of links to be processed (for type-1 weblinks) and run pre-calculate to test the cofig. As you can see, the total nr. of links will be calculated. This total is used to calculate the threshold-number > 1 (aot the fraction). The meaning of the treshold-nr is that is it indicates the minimal number of docs a word must appear in for it to be added to the noise-words-list. Usually a threshold-nr of 10 or more is required to generate reliable noise-words. 
* run button Generate noise-file to generate the list: noise\_words\__**language\_subject**_.dat. So the only difference is words in stead of sources as compared to the source-file.
* reload freekwensie to view the new noise-list and test if it gives good results.





