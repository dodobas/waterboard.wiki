# TODO

* create Feature update process simulation script to generate data
  * most reports on the dashboard will show evolution of attributes and Features over time
* clean abstract user model
  * remove attributes that we do not need at the moment
* deploy current service to Healthsites servers using a *wathab-rural-infra.healthsites.io* domain
  * add getsentry.io support when running in 'production' to understand what kind of errors occur (since there are no tests)
  * setup let's encrypt for that domain
* ask what to do with `Alert` and `Movement` functionalities, we might completely remove `event_mapper` app
  * seems like there are few models which were used in initial project (kartoza-watchkeeper)
  * move User management to a new app
  * move Country model to a new app/service
* use/deploy Redis
  * session storage for Django
  * cache storage
  * storage for Celery (replace rabbitmq)

# 2017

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