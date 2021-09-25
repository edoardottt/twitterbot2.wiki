| Command | Description |
| ------- | ------- |
| `python twitterbot2.py -t` | Start the bot liking and retweeting tweets in its timeline and user's timeline. It also starts a web server on `IP:8000`. |
| `python twitterbot2.py -k word-here` | Start the bot liking and retweeting tweets grabbed from term searching and user's timeline. It also starts a web server on `IP:8000`. |
| `python twitterbot2.py -v` | Print the version. |
| `python twitterbot2.py -h` | Print help. |
| `python twitterbot2.py -s USER` | It shows the statistics for the user `USER` (only user in the database, so the bots used). |
| `python twitterbot2.py -oj USER` | It writes the statistics using JSON format for the user `USER` (`ALL` for all the users) in `twitterbot2-output/USER.json` |
| `python twitterbot2.py -oc USER` | It writes the statistics using CSV format for the user `USER` (`ALL` for all the users) in `twitterbot2-output/USER.csv` |
| `python twitterbot2.py -oh USER` | It writes the statistics using HTML format for the user `USER` (`ALL` for all the users) in `twitterbot2-output/USER.html` |