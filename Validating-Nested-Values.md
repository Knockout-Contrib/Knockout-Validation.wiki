Sometimes you will need to validate an object that contains a collection of other objects that must also be validated.  In this case you will need to configure Knockout-Validation to use deep grouping to recursively walk the view model.

```javascript
ko.validation.init({
    grouping: {
        deep: true,
        live: true,
        observable: true
    }
});
```

You can then reference observable arrays from within your validation groups and the nested objects will be validated.

```javascript
User = function () {

    var self = this;

    // observables
    self.firstName = ko.observable();

    // validation
    self.validationObject = ko.validatedObservable({
        firstName: self.firstName.extend({
            required: true
        })
    });
};

IndexViewModel = function () {

    var self = this;
    // observables
    self.users = ko.observableArray();
    self.name = ko.observable();

    // functions
    self.addUser = function () {
        self.users.push(new User());
    };

    // validation
    self.validationObject = ko.validatedObservable({
        users: self.users,
        name: self.name.extend({required: true})
    });
};
```

 A complete example can be found [here](http://jsfiddle.net/3txv0p60/12/).