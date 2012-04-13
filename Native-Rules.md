**Required**:

```javascript
var myObj = ko.observable('').extend({ required: true });
```
**Min**:

```javascript
var myObj = ko.observable('').extend({ min: 2 });
```
**Max**:

```javascript
var myObj = ko.observable('').extend({ max: 99 });
```
**MinLength**:

```javascript
var myObj = ko.observable('').extend({ minLength: 3 });
```
**MaxLength**:

```javascript
var myObj = ko.observable('').extend({ maxLength: 12 });
```
**Pattern**:

```javascript
var myObj = ko.observable('').extend({ pattern: '^[a-z0-9].$' });
```
**Step**:

```javascript
var myObj = ko.observable('').extend({ step: 3 });
```
**Email**:

```javascript
var myObj = ko.observable('').extend({ email: true });
```
**Date**:

```javascript
var myObj = ko.observable('').extend({ date: true });
```
**DateISO**:

```javascript
var myObj = ko.observable('').extend({ dateISO: true });
```
**Number**:

```javascript
var myObj = ko.observable('').extend({ number: true });
```
**Digit**:

```javascript
var myObj = ko.observable('').extend({ digit: true });
```