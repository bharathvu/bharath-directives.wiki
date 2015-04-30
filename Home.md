## How to use the component?

* Install the bower component

        bower install https://github.com/bharathvu/bharath-directives.git

* Refer the directive.js within your index file

        <script src="bower_components/bharath-directives/directive.js"></script>

* Inject the component module into your main module

        angular.module('ekConsumerApp', ['bharath-directives']);

* Use the directive in your input controls

        <country-search></country-search>