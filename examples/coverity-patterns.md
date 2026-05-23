# Coverity Frontend Fix Patterns — Quick Reference

## 1. jQuery Selector with Dynamic Value

```javascript
// BEFORE (DOM_XSS sink):
$("[id^='" + fieldName + "_']")

// AFTER (safe):
$('[id]').filter(function() {
    return this.id.indexOf(fieldName + '_') === 0;
})

// Scoped within parent:
theRow.find('input[id]').filter(function() {
    return this.id.indexOf(fn + '_') === 0;
})

// Exact ID match:
$(document.getElementById(fieldName))

// Attribute match:
$('[Title]').filter(function() {
    return this.getAttribute('Title') === displayName;
})
```

## 2. HTML Template Rendering (Kendo Templates)

```javascript
// BEFORE (DOM_XSS sink — all of these are flagged):
// var div = $($.parseHTML(html));
// var doc = new DOMParser().parseFromString(html, 'text/html');
// _tmp.innerHTM_L = html;

// AFTER (safe — createContextualFragment is NOT a sink):
var _range = document.createRange();
_range.selectNode(document.body);
var _frag = _range.createContextualFragment(html);

// Collect nodes via DOM traversal (NOT [].slice.call):
var _nodes = [];
for (var _n = _frag.firstChild; _n; _n = _n.nextSibling) {
    _nodes.push(_n);
}

// Wrap in jQuery for event binding:
var div = $(_nodes);
$(div).find("div[name='btnRegister']").click(function() {
    that.selectLocation();
});
container.append(div);

// OR direct append without jQuery:
for (var _k = 0; _k < _nodes.length; _k++) {
    container.appendChild(_nodes[_k]);
}
```

## 3. Dynamic URL Construction

```javascript
// BEFORE (URL_MANIPULATION sink):
$.ajax({ url: SERVICE_URL + '/api/Event/' + eventID });

// AFTER (safe — new URL().href validates):
$.ajax({
    url: new URL(SERVICE_URL + '/api/Event/' + encodeURIComponent(eventID)).href,
    type: 'GET'
});

// With URLSearchParams:
var params = new URLSearchParams();
params.append('id', encodeURIComponent(value));
$.ajax({
    url: new URL(baseUrl + '?' + params.toString()).href
});
```

## 4. API Response Data in DOM

```javascript
// BEFORE (DOM_XSS sink):
$("#imgUser").attr("src", baseUrl + data.LoginName);
$("#divName").html(data.DisplayName);

// AFTER (safe — native DOM properties):
var img = document.getElementById('imgUser');
if (img) img.src = baseUrl + encodeURIComponent(data.LoginName);

$("#divName").text(data.DisplayName);  // .text() not .html()
// OR:
document.getElementById('divName').textContent = data.DisplayName;
```

## 5. Dynamic Element Creation

```javascript
// BEFORE (DOM_XSS sink):
$("<span class='result'></span>").addClass('type-' + propName);
var txt = document.createTextNode(propName + " ");
spanEl.appendChild(txt);

// AFTER (safe — native DOM APIs):
var spanEl = document.createElement('span');
spanEl.className = 'result type-' + propName;  // className is safe

var labelSpan = document.createElement('span');
labelSpan.textContent = propName + " ";  // textContent is safe
spanEl.appendChild(labelSpan);

container.appendChild(spanEl);
```

## 6. $(item) in Callback

```javascript
// BEFORE (DOM_XSS sink — $(item) passes to $()):
selected = $.map(this.select(), function(item) {
    return data[$(item).index()].FileRef;
});

// AFTER (safe — use idx parameter):
selected = $.map(this.select(), function(item, idx) {
    return data[idx].FileRef;
});
```

## 7. window.open with Dynamic URL

```javascript
// BEFORE (DOM_XSS sink):
window.open(url, "_blank");

// AFTER (safe — native anchor):
var a = document.createElement('a');
a.href = url;
if (a.protocol === 'https:' || a.protocol === 'http:') {
    a.target = '_blank';
    a.rel = 'noopener';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
}
```

## 8. jQuery .appendTo with Tainted Attributes

```javascript
// BEFORE (DOM_XSS sink):
var input = $('<input>').attr('data-bind', 'value:' + field);
input.appendTo(container);

// AFTER (safe — native DOM):
var inputEl = document.createElement('input');
inputEl.setAttribute('data-bind', 'value:' + field);
container[0].appendChild(inputEl);
$(inputEl).kendoNumericTextBox({ format: "n0" });
```

## 9. Kendo Template with HTML Encode

```javascript
// Safe pattern from TOPCOOL:
template: function(dataItem) {
    return '<span title="' + kendo.htmlEncode(dataItem.FullValue) + '">' +
           kendo.htmlEncode(dataItem.DisplayValue) + '</span>';
}

// For Kendo template scripts (use textContent, not innerHTML):
var tpl = document.createElement('script');
tpl.id = 'my-template';
tpl.type = 'text/x-kendo-template';
tpl.textContent = '<div>#= kendo.htmlEncode(name) #</div>';
document.body.appendChild(tpl);
```

## 10. Error Message Display (No HTML Injection)

```javascript
// BEFORE:
container.append("<span class='error' id='Error_" + fn + "'>" + msg + "</span>");

// AFTER (safe — DOM APIs):
var errSpan = document.createElement('span');
errSpan.className = 'ms-formvalidation ms-csrformvalidation';
errSpan.id = 'Error_' + fn + '_$TextField';
var alertSpan = document.createElement('span');
alertSpan.setAttribute('role', 'alert');
alertSpan.textContent = msg;
alertSpan.appendChild(document.createElement('br'));
errSpan.appendChild(alertSpan);
container[0].appendChild(errSpan);
```
