# Client URL (curl)

--8<-- "components/legal-disclaimers.md:active"

Quick HTTP client utility. Creates various types of requests and receive their response.

```bash
curl [OPTIONS] target_url
```

## Top Options

- `-d [d]` : Data (in body).
- `-e` : Referer.
- `-H [v]` : Pass a custom value string.
- `-I` : Show **only** the header.
- `-i` : Show header.
- `-L` : Follow redirections.
- `--mail-from [a]` : FROM mail address for SMTP.
- `--mail-to [a]` : TO mail address for SMTP.
- `-s` : Silent.
- `-T` : Upload file. In HTTP, corresponds to a `PUT` method.
- `-X` : Method. In HTTP, corresponds to the verb.

!!! tip "Upload from file"
	Some header/data options can be used with the value `@` in front, so that curl uploads the desired file instead of reading the value as a literal.

## HTTP Get & Post

> **Goal** : Send a GET, POST request.

```bash
# GET.
curl https://google.com

# POST.
curl -X POST -H "Content-Type: application/json" -d '{"key": 1}' https://google.com

# Read from file.
curl -X POST -d @content https://google.com
```

## Mail interaction

> **Goal** : Send a mail

```bash
curl --mail-from "src@addr" --mail-to "dst@addr" -T mailcontent smtp://mailserver.com
```