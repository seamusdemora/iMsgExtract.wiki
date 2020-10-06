Welcome to the iMsgExtract wiki!

### Background 
This repo was forked from [Peter Kaminski's `baskup` repository](https://github.com/peterkaminski09/baskup). I used the code occasionally beginning in mid-2018. I felt `baskup` was useful, and inquired about collaborating. Never receiving a response from Mr. Kaminski, I wrote an ancillary script to calculate some statistics on the message histories in the text files produced by the `baskup` app. This ancillary script was never published. 

Apparently `baskup` was derived from [Matthieu Riegler's (@kyro38) work](https://github.com/kyro38). It's not listed in his GitHub repo, and isn't mentioned in any of [Matthiue's other online venues](http://matthieu.riegler.fr). 

### Current
In June 2020, I had occasion to use `baskup` again  - this time on a macOS Catalina system. The `baskup.app` had been removed - it could no longer be downloaded. Instead of a download link, there were "updates" to the GitHub page dated 12/19/2018 stating that Version 3.0 of `baskup.app` was "Under Construction". The script (`baskup.sh`) was still available in the GitHub repo, but had not been updated in 20 months. There was no mention of the `baskup` script being updated. When I ran the script in macOS Catalina, it failed immediately.  

I made a decision to fork the `baskup.sh` script, rename it as `imx.sh` as part of this `iMsgExtract` repo. The name change reflects my view that `baskup` never actually performed a "backup" at all. Rather, it extracted messages from the database, and put them in a series of text files grouped by telephone number. If someone wishes to consider this a "backup", they are of course free to do so, but the text files rendered by `baskup` cannot be used by the `iMessage` app. A proper backup would begin by simply copying the folders and files used by `iMessage` - the same files `baskup` used to create its text-file output.  

But of course these text files are useful for other purposes: they lend themselves to processing and analysis by 3rd-party applications. This is what I hope to achieve with the iMsgExtract project.

### Other References: 

A [quick search](https://duckduckgo.com/?q=imessage+database&t=hk&atb=v241-6ck&ia=web) revealed some other related and potentially interesting efforts at hacking the iMessage database: 

1. [Using SQL to Look Through All of Your iMessage Text Messages](https://spin.atomicobject.com/2020/05/22/search-imessage-sql/) 

2. [Here’s how you can access your entire iMessage history on your Mac](https://towardsdatascience.com/heres-how-you-can-access-your-entire-imessage-history-on-your-mac-f8878276c6e9) 

3. [Analyzing iMessage conversations](https://stmorse.github.io/journal/iMessage.html) 

4. [Q&A: Dates format in Message's chat.db](https://apple.stackexchange.com/questions/114168/dates-format-in-messages-chat-db) 

