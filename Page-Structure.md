## Main structure - index.html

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

		<!-- AngularJS App scripts -->
		<script src="js/app.js"></script>
		<script src="js/routes.js"></script>
		<script src="js/controllers.js"></script>
		<script src="js/directives.js"></script>
		<script src="js/translations.js"></script>

	</body>
</html>
```

## Full Layout

```html
<!-- Navbar -->
<div ng-include="'views/coreElements/navbar.html'"></div>

<!-- Navigation -->
<div ng-include="'views/coreElements/navigation.html'"></div>

<!-- Main content -->
<main id="content">

    <!-- Page Header -->
    <div class="page-header">
        <h1 class="h2"><span ncy-breadcrumb-last></span></h1>
        <div class="text-muted"> {{ subtitle }}</div>
    </div>

    <!-- Breadcrumb -->
    <div ncy-breadcrumb></div>

    <!-- Breadcrumb Menu-->
    <div breadcrumbm-menu>
        <div class="btn-group" role="group" aria-label="Button group with nested dropdown">
            <a class="btn btn-secondary" href="#"><i class="icon-speech"></i></a>
            <a class="btn btn-secondary" ui-sref="app.main"><i class="icon-graph"></i> &nbsp;Dashboard</a>

            <div class="btn-group" role="group">
                <button id="btnGroupDrop1" type="button" class="btn btn-secondary dropdown-toggle" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
                    <i class="icon-settings"></i> &nbsp;Settings
                </button>
                <div class="dropdown-menu dropdown-menu-right" aria-labelledby="btnGroupDrop1">
                    <div class="dropdown-header text-center"><strong>{{ 'ACCOUNT' | translate }}</strong></div>

                    <a class="dropdown-item" href="#"><i class="fa fa-tasks"></i> {{ 'TASKS' | translate }}<span class="label label-danger">13</span></a>
                    <a class="dropdown-item" href="#"><i class="fa fa-comments"></i> {{ 'COMMENTS' | translate }}<span class="label label-warning">234</span></a>

                    <div class="dropdown-header text-center"><strong>{{ 'SETTINGS' | translate }}</strong></div>

                    <a class="dropdown-item" href="#"><i class="fa fa-wrench"></i> {{ 'SETTINGS' | translate }}</a>
                    <a class="dropdown-item" href="#"><i class="fa fa-usd"></i> {{ 'PAYMENTS' | translate }}<span class="label label-default">75</span></a>
                    <a class="dropdown-item" href="#"><i class="fa fa-file"></i> {{ 'PROJECTS' | translate }}<span class="label label-primary">2</span></a>

                </div>
            </div>
        </div>
    </div>
    <div class="container-fluid">
        <ui-view></ui-view>
    </div><!-- /.conainer-fluid -->
</main>

<div ng-include="'views/coreElements/footer.html'"></div>
```