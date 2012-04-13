###Please feel free to contribute your own Custom Rules!###

####Example Rule####

```javascript
ko.validation.rules['exampleRule'] = {
    validator: function(val, otherVal){
        /* awesome logic */
    },
    message: 'Sorry Chief, {0} this is not Valid'
};
```