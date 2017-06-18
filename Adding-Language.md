## Method 1
Download all files in [here](https://github.com/awcjack/payday-2-cWIP-text/tree/master/0riginal) and edit the text from game (all file in json) to your language.

### Extra file: 

font.txt : **json format**<br />
　id : special identifier for the font<br />
　required : true or false<br />
　method : paydaymods or link<br />
　id_or_link : identifier(only if method is paydaymods) or **direct download** link(only if method is link)<br />
　link_for_revision : link for revision(only if method is link)<br />

git.txt : link for checking update & update

language.txt = just language name (If required font for displaying it, please add another name for reading)

loading.txt = Loading text in loading screen (entering heist)

revision.txt = local revision file

Pack everything and send to your user!!!

### Update:
[Template](https://github.com/awcjack/payday-2-cWIP-text/tree/master/0riginal)
edit the json file and revision.txt(larger number)
make sure link in git.txt is correct <br />
　github : https://raw.githubusercontent.com/[username]/[repository]/master/[folder_name(base_on_how_you_put_your_file)]/


## Method 2 (Better)
Editing procedure same as Method 1

Releasing process change to pull request of [my list](https://github.com/awcjack/payday-2-cWIP-text/blob/master/list.txt)
Adding table in "language" <br />
　tag : directory name<br />
　language : name<br />
　git : prefix link of your file<br />

### Update
Same as above 