## index.html

```html
<!--
* ROOT Admin - UI Admin Kit Powered by Bootstrap 4.0.0 & AngularJS 1.4.8
* Version 1.0.0
* Copyright 2015 https://bootstrapmaster.com
-->

<!DOCTYPE html>
<html lang="en" ng-app="app">
	<head>

		<meta charset="utf-8">
		<meta name="viewport" content="width=device-width, initial-scale=1">
		<meta name="description" content="ROOT Admin - UI Admin Kit Powered by Bootstrap 4.0.0 &amp; AngularJS 1.4.8">
		<meta name="author" content="Łukasz Holeczek">
		<meta name="keyword" content="ROOT Admin - UI Admin Kit Powered by Bootstrap 4.0.0 &amp; AngularJS 1.4.8">
		<!-- <link rel="shortcut icon" href="assets/ico/favicon.png"> -->

		<title>ROOT Admin - UI Admin Kit</title>

		<!-- Main styles for this application -->
		<link href="css/style.css" rel="stylesheet">

	</head>

	<body>

		<!-- User Interface -->
		<ui-view></ui-view>

		<!-- Bootstrap and necessary plugins -->
		<script src="js/libs/jquery.min.js"></script>
		<script src="js/libs/tether.min.js"></script>
		<script src="js/libs/bootstrap.min.js"></script>

		<!-- AngularJS -->
		<script src="js/libs/angular.min.js"></script>

		<!-- AngularJS plugins -->
		<script src="js/libs/angular-sanitize.min.js"></script>
		<script src="js/libs/angular-ui-router.min.js"></script>
		<script src="js/libs/ocLazyLoad.min.js"></script>
		<script src="js/libs/angular-translate.min.js"></script>
		<script src="js/libs/angular-breadcrumb.min.js"></script>
		<script src="js/libs/loading-bar.min.js"></script>

		<!-- AngularJS GENESIS App scripts -->
		<script src="js/app.js"></script>
		<script src="js/routes.js"></script>
		<script src="js/controllers.js"></script>
		<script src="js/directives.js"></script>
		<script src="js/translations.js"></script>

	</body>
</html>
```