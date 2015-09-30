What is $routeProvider and where does it come from?

The $routeProvider.when() method in the above code actually creates a route with the given configuration. And the three .when()'s are creating three different routes.

But in your $routeProvider.otherwise('/handler'), you are telling angular to go to a route called /handler if the user tries to navigate anywhere outside the configured routes.

The mistake you are doing here is, you did not define a route at /handler. So you need to first define that route and then use it in .otherwise().
This is an example of the angular-route being used....

````javascript
myApp.config(function($routeProvider, $locationProvider) {
    $locationProvider.html5Mode(true);
    $routeProvider.
        when('/handler', { controller: 'handleCtrl', templateUrl: 'handler.html' }).
        when('/chat', { controller: 'MyController', templateUrl: 'chat.html' }).
        when('/login', { controller: 'loginCtrl', templateUrl: 'login.html' }).
        otherwise({ redirectTo: '/handler' });
});

````