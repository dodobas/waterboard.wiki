# TODO

* start rebranding the service
* create Feature update process simulation script to generate data
    * most reports on the dashboard will show evolution of attributes and Features over time
* clean `event_mapper` app
    * seems like there are few models which were used in initial project (kartoza-hcid)
* clean abstract user model
    * remove attributes that we do not need at the moment
* deploy current service to Healthsites servers using a *waterboard.healthsites.io* domain

# 2017

## Week 50

* forked repository and moved main development branch to master
* removed `sms` and `notification` apps
    * there are no notifications in the current POC
    * implementation was at prototype level