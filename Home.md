Welcome to the iMsgExtract wiki!

### Background 
This repo was forked from [Peter Kaminski's `baskup` repository](https://github.com/peterkaminski09/baskup). I used the code occasionally beginning in mid-2018. I felt `baskup` was useful, and inquired about collaborating. Never receiving a response from Mr. Kaminski, I wrote an ancillary script to process the text files produced by the `baskup` app. These were never published. 

### Current
In June 2020, I had occasion to use `baskup` again on a macOS Catalina system. The `baskup` app had been removed - it could no longer be downloaded. Instead were "updates" to the GitHub page dated 12/19/2018 stating that Version 3.0 of `baskup` was "Under Construction". The script (`baskup.sh`) was still available in the GitHub repo, but had not been updated in 20 months. There was no mention of the `baskup` script being updated, yet when I ran the script in macOS Catalina, it failed immediately.  

I made a decision to fork the `baskup` script, and rename it `iMsgExtract`. The name change reflects my view that `baskup` never actually performed a "backup" at all. Rather, it extracted messages from the database, and put them in a series of text files grouped by telephone number. If someone wishes to consider this a "backup", they are of course free to do so, but the text files rendered by `baskup` cannot be used by the `iMessage` app. A proper backup would begin by simply copying the folders and files used by `iMessage` - the same files `baskup` used to create its text-file output.  

But of course these text files are useful for other purposes: they lend themselves to processing and analysis by 3rd-party applications. This is what I hope to achieve with the iMsgExtract project.
