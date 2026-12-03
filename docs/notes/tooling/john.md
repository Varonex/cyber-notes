# John The Ripper

--8<-- "components/legal-disclaimers.md:cracking"

Offline password cracking utility.
Features lots of utility tools (`*2john`) to convert anything to exploitable and crackable hash.

```bash
john [OPTIONS] file
```

!!! tip "Cache"
	John stores its cache in `~/.john`. You can remove this folder to get back to a fresh start, especially `~/.john/john.pot`.

## Top Options

- `--fork=[n]` : Fork processes to fasten the crack.
- `--format=[f]` : Format to use.
- `--incremental` : Incremental. Only if despaired.
- `--list=WHAT` : Lists all available values of an option (eg `--list=formats` to show all hash formats, `--list=rules` to list all rules, ...).
- `--pot=[f]` : Redirect the pot entries to somewhere else.
- `--rules[=[r]]` : Ruleset to test.
- `--show` : Shows cracked hashes from a file.
- `-w=[f]`, `--wordlist=[f]` : Wordlist.

### File format

```bash
user:hash

# Or

hash
```

### Formats

> **Goal** : Precise which hash algorithm must be used to crack.

```bash
john --format=... file.txt
```

Top formats :
-  `raw-*` : Raw algo hash (raw-sha1, raw-md5, ...)
- `bcrypt`
- `NT`
- `LM`
- `netntlmv2`
- `krb5tgs`

!!! warning "Always remember to precise the hash format !"
	John will use the easiest format to crack, or even not guess the proper format. Use the different formats at your advantage to make sure it will work with the proper algorithm.

### Wordlist

> **Goal** : Use a custom wordlist.

```bash
john -w=wordlist file.txt
john --wordlist=wordlist file.txt
```

### Showing the result

> **Goal** : Show the cracked passwords.

```bash
john --format=... --show file.txt
# account_b:password_value:hash
# account_b:password_value:hash
# ...
```

### Showing metadata

> **Goal** : Gather intel on what happened during the crack.

```bash
# Shows formats in the file
john --show=formats file.txt

# Shows invalid formats
john --show=invalid file.txt
```

## Cleaning the cache

> **Goal** : Clean the cache to recrack files.

```bash
rm ~/.john/john.pot
```

You can also use `--pot=/dev/null` to redirect the pot to nowhere.
## Extractors

Extractors exist to produce exploitable hashes from different contexts. The most common ones are:

- `keepass2john` : Master password hash from a KeyPass db.
- `office2john` : Gets office formats password hash (word, ...).
- `pdf2john` : Gets PDF password hash.
- `ssh2john` : Gets ssh keys password hash.
- `unshadow` : Unshadows `/etc/shadow` (combined with `/etc/passwd`).
- `zip2john` : Gets zip password hash.

To find all of them:
```bash
compgen -c | sort -u | grep -E "2john"
whence -pm "*2john*" # Works on kali, with zsh
ls /usr/share/john/*2john* # All scripts that are not symlinked in PATH
```