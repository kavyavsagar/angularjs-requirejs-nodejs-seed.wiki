# Implementation of `ngRoute` in LoopBack AngularJS

http://docs.strongloop.com/display/public/LB/AngularJS+JavaScript+SDK

Here angularjs are using ui-router for routing services to the client side. We can replaced it with basic routing 'ngRoute' of angularjs. There are some customisation needed for lbServices module of angularjs.

What is lbServices?
Auto-generated AngularJS services, compatible with ngResource.$resource, that provide client-side representation of the models and remote methods in the LoopBack server application.

Everytime we regenerate the lbServices, we should customize it as mentioned below.

Step 1:  /lbServices.js
var module = angular.module("lbServices", ['ngResource']);

Create lbServices module with ngResource as dependency. We are splitting the dependency and including it with a module that is created with our application (todoapp) and we use it for factory services.  Replace the above line with:

var module = angular.module('todoapp');

Step 2: /app.js
angular.module('app', [ 'lbServices', 'ui.router' ]) ;

The ui-router and lb-services have included here for routing while creating module app. Remove the below line of code.

var app = angular.module('todoapp', ['ngRoute', 'ngResource']);
