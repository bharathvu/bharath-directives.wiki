## How to use the component?

* Install the bower component

        bower install https://github.com/bharathvu/bharath-directives.git

* Refer the dependencies within your index.html file

        <script src="bower_components/angular/angular.min.js"></script>
        
        <script src="bower_components/angular-bootstrap/ui-bootstrap-tpls.min.js"></script>

        <script src="bower_components/bharath-directives/search.js"></script>

        <link href="bower_components/bootstrap/dist/css/bootstrap.min.css" rel="stylesheet">

* Inject the component module into your main module

        angular.module('app_name', ['bharath-directives']);

* Use the directive

        <country-search></country-search>