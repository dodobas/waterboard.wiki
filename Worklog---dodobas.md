# TODO

* create Feature update process simulation script to generate data
  * most reports on the dashboard will show evolution of attributes and Features over time
* deploy current service to Healthsites servers using a *wathab-rural-infra.healthsites.io* domain
  * add getsentry.io support when running in 'production' to understand what kind of errors occur (since there are no tests)
  * setup let's encrypt for that domain
* import sample data - available on Google Docs
  * generate history data
* refactor healthsites templates
  * move attribute related templates to the attributes app
* replace data.id with data.uuid
  * start with get_events pg function
* fetch new Feature form on every map click
  * currently we use data which is fetched for the current map view and it can be stale
* refactor backend API calls:
  * `get_map_features` - data that will be shown on the map
  * `get_feature_form` - feature form which is rendered and validated on the backend 
  * `get_data_for_dashboard_widget_1` - data prepared for the visualization on the dashboard

# 2017

## Week 52

* refactor SQL, create `data` schema and move data tables to that schema
  * the idea is that normal users won't bre able to access data directly
* removed GZipMiddleware and gzip to the production deployment (uWSGI)
  * add uwsgi.ini configuration file
* removed RabbitMQ and use/deploy Redis
  * Redis is used for: session storage for Django, cache storage, storage for Celery
* moved Attribute handling to the `attributes` app
* added pg_add_feature function
  * initial version of the Feature update function

## Week 51

* cleaned abstract user model
  * removed attributes that we do not need at the moment
  * moved templates and partial templates to webusers app
* removed event_mapper app
* removed watchkeeper_settings app
* upgraded 3rd party Python modules to latest versions
  * Celery was not updated (we need to clean/refactor celery)
* work on `get_events` pg function
  * this function has the same behavior as the Python method, returns JSON text
  * for the same sample dataset it is 15 times faster
* fixed collectstatic errors
  * several images were not accesible in the path specified in the css app
* add LoginRequired to the table report page

## Week 50

* forked repository and moved main development branch to master
* removed `sms` and `notification` apps
  * there are no notifications in the current POC
  * implementation was at prototype level

* moved view code from `event_mapper` to `healthsites`
* slightly rebrand app:
  * Watchkeeper -> Waterboard, Healthsite -> Water Feature
* we should start building new backend to handle `Feature` data (geometry and attributes)
  * we need add support for changeset management - evolution of Feature updates
  * eventually we will be able to completely remove `healthsites` app

* add and apply isort and flake8 modules
  * eventually we should be able to setup TravisCI to build Docker images and execute basic code quality checks

* updated deployment setup
* fixed issues caused by JS files which define functions in the global namespace
  * quick-fix https://django-pipeline.readthedocs.io/en/1.5.4/configuration.html#wrapped-javascript-output
  * but it might cause more problems

* started removing `event_mapper` app, ended up creating `country` and `webusers` apps
  * general idea is that we start moving modified functionalities to new apps, that should eventually enable us to remove `healthsites` app