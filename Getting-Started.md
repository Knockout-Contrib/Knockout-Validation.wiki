To get started with Knockout Validation, simply include the JavaScript file on your page and extend some of your observables:

```javascript
var viewModel = {
    firstName: ko.observable().extend({ required: true }),
    lastName: ko.observable().extend({ required: true })
};

ko.applyBindings(viewModel);
```