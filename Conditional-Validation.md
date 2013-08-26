```javascript
ko.validation.init();

function Address() {
  var self = this;
  self.availableCountries= ['AU', 'NZ', 'US'];
  self.availableStates =  ['Alabama', 'Alaska', 'Arizona', 'Arkansas'];
  self.country = ko.observable().extend({required: true});
  //State is only required if 'US' is selected as country
  self.state = ko.observable().extend({required: {onlyIf:
    function() {return self.country() === 'US';}}});
};

var address = ko.validatedObservable(new Address())();
ko.applyBindings(address);
```

See the example [here](http://jsfiddle.net/mehdi_mollaverdi/LYP5u/3/) on jsFiddle.