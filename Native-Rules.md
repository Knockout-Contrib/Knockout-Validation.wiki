**Required**:

```javascript
var myObj = ko.observable().extend({ required: true });
var myObj = ko.observable().extend({ required: { onlyIf: function() { return true; } } });
var myObj = ko.observable().extend({ required: { params: true, message: 'This field is required.' } });
```
**Min**:

```javascript
var myObj = ko.observable().extend({ min: 2 });
```
**Max**:

```javascript
var myObj = ko.observable().extend({ max: 99 });
```
**MinLength**:

```javascript
var myObj = ko.observable().extend({ minLength: 3 });
```
**MaxLength**:

```javascript
var myObj = ko.observable().extend({ maxLength: 12 });
```
**Pattern**:

```javascript
var myObj = ko.observable().extend({ pattern: '^[a-z0-9].$' });
```
**Step**: Works really well with `min` and `max`

```javascript
var myObj = ko.observable().extend({ step: 3 });
```
**Email**:

```javascript
var myObj = ko.observable().extend({ email: true });
```
**Equal**:

```javascript
var otherObj = ko.observable();
var myObj = ko.observable().extend({ equal: otherObj });
//or
var myObj = ko.observable().extend({ equal: 2 }); // in case you just want it to equal something
```
**Not Equal**:

```javascript
var otherObj = ko.observable();
var myObj = ko.observable().extend({ notEqual: otherObj });
//or
var myObj = ko.observable().extend({ notEqual: 2 }); // in case you just want it to NOT equal something else
```
**Date**:

```javascript
var myObj = ko.observable().extend({ date: true });
```
**DateISO**:

```javascript
var myObj = ko.observable().extend({ dateISO: true });
```
**Number**:

```javascript
var myObj = ko.observable().extend({ number: true });
```
**Digit**:

```javascript
var myObj = ko.observable().extend({ digit: true });
```