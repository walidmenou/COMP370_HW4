Used cUrl to download the data from kaggle using the command they suggest on the website.

Used `ls -l` to determine the size of the file: 4870970
Used `head -n 1` to look at the header of the csv fie and determine the fileds: `"title","writer","pony","dialog"`
Used `cut -d',' -f1 clean_dialog.csv | uniq | wc -l` to count the number of unique episodes in the csv file: 197

In the file there are some unexpected characters, that we might expect to clean before the analysis as it could cause some issues, for example non-speech dialogue (e.g [something], ""Doc"", ...).
