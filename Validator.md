# Validator

### Available rules

* boolean
* date
* email
* length
* match
* number
* range
* required


## How to use 

Need to create form class and extend from base form:

```
var BaseForm = require('./classes/KNBaseForm');
var Q = require('q');

Form.prototype = new BaseForm();

// Constructor
function Form(params, scenerio) {
    // Call super constructor.
    BaseForm.apply(this, [params, scenerio]);
}

Form.prototype.rules = function () {
    return {
        default: [
            {
                rule: 'required',
                fields: ['a', 'b']
            }
        ],
        test: [
            {
                rule: 'number',
                fields: ['a', 'b']
            }
        ]
    };
};

module.exports = Form;
```

There are two scenarios, `default and test`. The default scenario always calls, by default scenario is **insert**.   