# Dir B(uster)

--8<-- "components/legal-disclaimers.md:active"

 In-URL subdirectory finder. Aggregates wordlists and test them on a target to see if the page exists.

```bash
dirb protocol://ip/fqdn [...WORDLIST] [OPTIONS]
```

## Top Options

- `-c [v]` : Set a cookie string.
- `-H [h]` : Add a header to the request.
- `-i` : Case insensitive search.
- `-l` : Print header location when something is found.
- `-N [c]` : Ignore responses with this HTTP code.
- `-o` : Save output to disk.
- `-r` : Disables recursion.
- `-t` : Don't append a `/` at the end of every tried subdir.
- `-u [u:p]` : `user:password` credentials.
- `-X [x]` : Extension to append.
- `-x [x]` : Expects the extension to be within the wordlist.
- `-z [ms]` : Added time between requests, in millis.

## Find subdirs

> **Goal** : Find subdirectories via a wordlist.

```bash
dirb http://192.168.1.1 # Use default wordlist
dirb http://192.168.1.1 word1,word2 # Use two wordlists. No space between wordlists!

dirb http://192.168.1.1 word -r -o res.txt # Use one wordlist, with no recusrive search, and output everything to res.txt

dirb http://192.168.1.1 -X php # Postfix every entry with .php
```