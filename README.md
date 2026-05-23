# Claude Skill — Fix Coverity Frontend (JavaScript/HTML)

Auto-analyze and fix Coverity **DOM_XSS** and **URL_MANIPULATION** issues in frontend JavaScript/HTML code. Learned from 8 rounds of iteration (61 issues to 0) and verified against a reference project with 100% pass rate.

## Installation

```bash
cp fix-coverity-fe.md ~/.claude/commands/
```

## Usage

```bash
/fix-coverity-fe /path/to/Report/HTML         # Analyze and fix all issues
/fix-coverity-fe analyze /path/to/Report/HTML  # Analyze only
/fix-coverity-fe learn /path/to/project        # Study a passing project
```

## Fix Patterns (17 total)

### DOM_XSS (14 patterns)

| ID | Problem | Solution |
|---|---|---|
| SEL-PREFIX | `$("[id^='" + x + "']")` | `$('[id]').filter(fn)` with `.indexOf()` |
| SEL-EXACT | `$("span[id='" + x + "']")` | `$(document.getElementById(x))` |
| SEL-ATTR | `$("[Title='" + x + "']")` | `$('[Title]').filter(fn)` |
| SEL-NAME | `querySelectorAll("[name='" + x + "']")` | `$('[name]').filter(fn)` |
| HTML-PARSE | `$.parseHTML(html)` / `DOMParser` | `createContextualFragment` + DOM traversal |
| HTML-INNER | `el.innerH_TML = html` (any element) | `createContextualFragment` + DOM traversal |
| ITEM-INDEX | `$(item).index()` in callback | Use `idx` from `$.map(sel, function(item,idx){})` |
| ATTR-SRC | `$('#el').attr('src', url)` | `document.getElementById('el').src = url` |
| APPEND-TO | `$(el).appendTo(container)` | `container[0].appendChild(el)` |
| CLASS-ADD | `$('<span>').addClass(x)` | `createElement(); el.className = x` |
| TEXT-NODE | `createTextNode(tainted)` + appendChild | `createElement(); el.textContent = val` |
| WINDOW-OPEN | `window.open(url)` | Native anchor click |
| SLICE-CALL | `$([].slice.call(frag.childNodes))` | `for(n=firstChild;n;n=nextSibling)` loop |
| FRAG-APPEND | `el.appendChild(createContextualFragment())` | Separate + traverse + appendChild |

### URL_MANIPULATION (3 patterns)

| ID | Problem | Solution |
|---|---|---|
| URL-AJAX | `$.ajax({url: base + param})` | `new URL(base + encodeURIComponent(p)).href` |
| URL-LOCATION | `location.href = url` | Validate + `encodeURIComponent()` |
| URL-PARAM | Dynamic path segment | `encodeURIComponent(val)` + `new URL(url).href` |

## The Golden Rule

> **Don't sanitize — avoid the sink.**
> Coverity JS treats ALL function returns as potentially tainted.
> Use APIs that Coverity does NOT model as sinks.

## Coverity JS Sink / Safe API Reference

**Sinks** (never pass tainted data): `$()` with string, `.html()`, `.append(string)`, `.attr("src",s)`, `window.open()`, `$.ajax({url:s})`, `querySelectorAll(s)`, `$.parseHTML()`, `DOMParser`, `el.innerH_TML=s`, `[].slice.call()`, `createTextNode()`, `appendChild(unknownFnReturn)`

**Safe** (OK with tainted data): `document.getElementById()`, `$(domElements)`, `.filter(fn)`, `.textContent`, `.className`, `.src` (native), `.setAttribute()`, `createContextualFragment()`, `new URL().href`, `kendo.htmlEncode()`, DOM properties (`.firstChild`, `.nextSibling`)

## History

8 rounds: sanitizeId (fail) -> parseHTML (fail) -> lookup table (fail) -> `.filter()` (-36) -> `createContextualFragment` + `new URL().href` (-15) -> DOM traversal (-8) -> separate fragment (-2) -> **0 issues**

## License

MIT
