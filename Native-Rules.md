**required**:

```javascript
var myObj = ko.observable().extend({ required: true });
var myObj = ko.observable().extend({ required: { onlyIf: function() { return true; } } });
var myObj = ko.observable().extend({ required: { params: true, message: 'This field is required.' } });
```
**min**:

```javascript
var myObj = ko.observable().extend({ min: 2 });
```
**max**:

```javascript
var myObj = ko.observable().extend({ max: 99 });
```
**minLength**:

```javascript
var myObj = ko.observable().extend({ minLength: 3 });
```
**maxLength**:

```javascript
var myObj = ko.observable().extend({ maxLength: 12 });
```
**pattern**:

```javascript
var myObj = ko.observable().extend({ pattern: '^[a-z0-9].$' });
```
**step**: Works really well with `min` and `max`

```javascript
var myObj = ko.observable().extend({ step: 3 });
```
**email**:

```javascript
var myObj = ko.observable().extend({ email: true });
```

**phoneUS**:

```javascript
var myObj = ko.observable().extend({ phoneUS: true });
```
**equal**:

```javascript
var otherObj = ko.observable();
var myObj = ko.observable().extend({ equal: otherObj });
//or
var myObj = ko.observable().extend({ equal: 2 }); // in case you just want it to equal something
```
**notEqual**:

```javascript
var otherObj = ko.observable();
var myObj = ko.observable().extend({ notEqual: otherObj });
//or
var myObj = ko.observable().extend({ notEqual: 2 }); // in case you just want it to NOT equal something else
```
**date**:

```javascript
var myObj = ko.observable().extend({ date: true });
```
**dateISO**:

```javascript
var myObj = ko.observable().extend({ dateISO: true });
```
**number**:

```javascript
var myObj = ko.observable().extend({ number: true });
```
**digit**:

```javascript
var myObj = ko.observable().extend({ digit: true });
```

**unique**:
```javascript
var myObj = ko.observable().extend({
    unique: {
        collection: myArray,
        externalValue: false,
        valueAccessor: function(item) { return item.property; }
    }
});
```
Options are:
* collection: array or function returning (observable) array in which the value has to be unique
* valueAccessor: function that returns value from an object stored in collection. If it is null the value is compared directly
* external: set to true when object you are validating is automatically updating collection