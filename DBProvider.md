```javascript
'use strict';

var Q = require('q');
var mongoose = require('mongoose');
var Handlebars = require('handlebars');
var BaseMailProvider = require('dolphin-lib').KNMailer.KNBaseMailProvider;

var DBProvider = module.exports = function (options) {
    BaseMailProvider.apply(this, arguments);
};

DBProvider.prototype = Object.create(BaseMailProvider.prototype);
DBProvider.prototype.constructor = DBProvider;

DBProvider.prototype.getContent = function (templateName, params) {
    var deferred = Q.defer();
    var query = {
        key: templateName,
        'auditing.deleted': false
    };
    var KNEmailTemplate = mongoose.model('KNEmailTemplate');
    KNEmailTemplate.findOne(query).exec(function (err, template) {
        if (!template) {
            return deferred.reject(new Error('Email template not found'));
        }

        var template = Handlebars.compile(template.content);
        return deferred.resolve(template(params));

    });
    return deferred.promise;
};
```
