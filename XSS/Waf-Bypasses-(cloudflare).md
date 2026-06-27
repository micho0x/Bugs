# HTML Injection → XSS: Understanding the WAF Instead of Fighting It

---

## Finding the Entry Point

While browsing the site normally with Burp Suite running in the background, I noticed something odd in the proxy history. When I used the search feature, the visible URL in the browser wasn't where the actual search was happening — there was a separate background request going to a different endpoint that wasn't exposed in the UI at all:

```
GET /no-result/?query=<your_search_term>
```

This endpoint was handling the "no results" logic and reflecting the `query` parameter back into the page — something like *"No results for: **your_term**"*. You'd never find it just by looking at the site. Burp caught it.

First thing I did was throw an HTML tag at it:

```
/no-result/?query=<b>test</b>
```

The text came out **bold**. No encoding, no stripping — the value was being dropped raw into the DOM. That confirmed **HTML Injection**. The server had zero input validation, zero output encoding, and no client-side sanitization either. Whatever you sent, the browser rendered.

---

## Hitting the WAF

The next goal was obvious — escalate to XSS. I started with the basics:

```html
<script>alert(1)</script>
<img src=x onerror=alert(1)>
<svg onload=alert(1)>
```

All blocked. Cloudflare was catching every classic payload immediately.

I tried a bunch of known bypasses — different tags, obfuscation, encoding tricks. None of them got through.

---

## Actually Reading What the WAF Was Doing

Instead of throwing random payloads, I slowed down and started paying attention to *exactly* what was triggering the block.

I tried:

```html
<svg/onload=confirm>
```

**Not blocked.**

Interesting. So the WAF had no problem with `<svg>` or `onload` or even the function name `confirm` on its own. It let that through fine. The problem was the moment I added parentheses:

```html
<svg/onload=confirm()>
```

**Blocked.**

So the WAF was pattern-matching on **function calls** — specifically the combination of a JS function name followed immediately by `()`. That's the signature it was looking for.

But `<svg/onload=confirm>` without `()` doesn't actually execute anything useful — it just passes the event object as an argument reference, nothing runs.

---

## The Bypass

Now that I knew *what* the WAF was detecting — a function name directly followed by `(` — I just needed to break that pattern in a way the browser would still execute.

JavaScript allows **whitespace between a function name and its parentheses**. Spaces, tabs, newlines — the parser doesn't care. This is completely valid JS:

```javascript
prompt
(1)
```

The browser sees `prompt(1)`. A regex looking for `prompt(` as a continuous string doesn't.

So the payload became:

```
prompt%0a(1)
```

Where `%0a` is the URL-encoded newline character. The WAF scans the request, doesn't find `prompt(` as a continuous match, and lets it through. The browser decodes it, sees `prompt\n(1)`, and executes it.

---

## Why the Quotes Around the Attribute Matter

The final payload looked like this:

```html
<svg onload="prompt%0a(1)">
```

The `"..."` around the attribute value aren't just style — they're actually what makes the bypass work at the HTML level.

Without quotes, HTML parsers end an attribute value at the first whitespace character. Since `%0a` decodes to a **newline** (which *is* whitespace), an unquoted attribute would get cut off right there:

```html
<svg onload=prompt   ← attribute ends here
(1)">               ← this becomes garbage outside the attribute
```

The browser would only see `onload=prompt` — a reference, not a call — and nothing executes.

Wrapping it in `"..."` tells the parser that everything between the quotes is the attribute value, **including the newline**. So the browser correctly reads the full expression `prompt\n(1)` as the event handler and executes it.

The newline breaks the WAF's pattern. The quotes protect the newline from breaking the HTML parser. Both pieces are necessary.

---

## Summary

| Layer | Status |
|---|---|
| Input validation | None |
| Output encoding | None |
| Client-side sanitization | None |
| WAF | Present — bypassed with `%0a` |

The WAF was the only defense, and it was looking for function calls as continuous strings. Splitting `prompt(1)` across a newline was enough to evade it, while HTML quotes kept the payload structurally valid for the browser.
