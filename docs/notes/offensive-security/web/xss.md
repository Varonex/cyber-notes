# Cross-Site Scripting (XSS)

--8<-- "components/legal-disclaimers.md:active"

Cheat sheet reference: https://portswigger.net/web-security/cross-site-scripting/cheat-sheet

## Core Concept

Inject and execute arbitrary JavaScript in a victim's browser via unescaped input.

```html
<input id="txt" type="text"/>
<p id="res"></p>

<script>
    // Vulnerable: user input is interpreted as HTML
    res.innerHTML = txt.value;
</script>
```

- **Payload example**: `<img src=x onerror='alert()'/>`
- **Quick PoC functions**: `alert()`, `print()`, `confirm()`, `console.log()`

## Types of XSS

| Type | Description | Goes through server? |
| :--- | :--- | :--- |
| **Reflected** | Payload is injected via GET/POST and immediately reflected in the response without escaping. | Yes |
| **Stored** | Payload is saved server-side (comments, profiles, posts) and executed for every visitor. | Yes |
| **DOM-based** | Payload is processed **only** by client-side JS, never touching the backend (bypasses server-side WAFs). | No |

## Sources & Sinks

- **Source**: Untrusted entry point supplying attacker-controlled data.
- **Sink**: Dangerous function/property where that data is executed or rendered as HTML/JS.

### Common Sources

| Source | Type | Description |
| :--- | :--- | :--- |
| `document.cookie` | string | Cookies of the current page. |
| `document.documentURI` | string | Same as `location.href`. |
| `document.URL` | string | Same as `location.href`. |
| `document.referrer` | string | URL of the previous page. |
| `location.hash` | string | `#` fragment part of the URL. |
| `location.href` | string | Full URL. |
| `location.pathname` | string | Path after the domain name. |
| `location.search` | string | GET query string parameters. |
| `window.name` | string | Window name (persists across navigations / inter-domain). |

### Common Sinks

| Sink | Parameters | Description |
| :--- | :--- | :--- |
| `document.write()` / `writeln()` | `markup` | Writes raw HTML directly into the document stream. |
| `element.innerHTML` / `outerHTML` | `htmlString` | Parses and inserts raw HTML into the DOM. |
| `element.insertAdjacentHTML()` | `position, text` | Inserts raw HTML at a specified position relative to an element. |
| `eval()` | `code` | Executes a string as arbitrary JavaScript. |
| `Function()` | `arg..., body` | Creates and compiles a new function from a string. |
| `setTimeout()` / `setInterval()` | `code, delay` | Executes a string as JS if passed a string instead of a function. |
| `location` / `location.href` / `assign()` / `replace()` | `url` | Redirects; vulnerable to `javascript:` pseudo-protocol. |
| `script.src` | `url` | Loads and executes an external JavaScript file. |
| `jQuery` (`$()`, `.html()`, `.append()`) | `selector / html` | Parses raw HTML strings (e.g., `$(location.hash)`). |

## Quick Payloads by Context

| Context | Payload Example |
| :--- | :--- |
| **HTML body** | `<script>alert(1)</script>`<br>`<img src=x onerror=alert(1)>` |
| **HTML attribute** | `" onmouseover="alert(1)`<br>`"><script>alert(1)</script>` |
| **JavaScript string** | `'-alert(1)-'`<br>`</script><script>alert(1)</script>` |
| **URL / `href`** | `javascript:alert(1)` |
| **Event handler bypass** | `<svg onload=alert(1)>`<br>`<details open ontoggle=alert(1)>` |

## Remediation

- **Output encoding**: Context-aware escaping (HTML, attribute, JS, URL) before rendering user input.
- **Safe DOM APIs**: Use `textContent` / `innerText` instead of `innerHTML` / `outerHTML`.
- **Sanitization**: If raw HTML is required, sanitize with a proven library (e.g., **DOMPurify**).
- **CSP**: Enforce a strict `Content-Security-Policy` header to restrict inline scripts and untrusted sources.
- **Cookies**: Set `HttpOnly` (blocks `document.cookie` access) and `Secure` flags.
