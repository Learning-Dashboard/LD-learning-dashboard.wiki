The dashboard is configuring using an `application.properties` file. If you are using Tomcat as a Web Server, this file is located at: `<Tomcat folder>\webapps\qrapids-dasbhoard-X.Y.Z\ WEB-INF\classes`.

### #Local database connection
**spring.datasource.url=** `jdbc:postgresql://<postgresql IP>:<postgresql PORT>/<DATABASE NAME>`

**spring.datasource.username=**`<postgresql user>`

**spring.datasource.password=**`<postgresql password>`


### #QMA (Quality Model Assessment), connection to the elasticsearch
**qma.ip=**`AAA.BB.CC.CC`

**qma.port=**`XXX`

**qma.path=**`YYY`

**qma.prefix**=prefix used in the indexes name(if necessary)

**qma.username=**(if necessary)

**qma.password=**(if necessary)

### #URL where the raw data dashboards are accessible
**rawdata.dashboard=**`<KIBANA IP>:<KIBANA PORT>/app/kibana#/dashboards?_g=()`

### #Forecast connection – prediction RESTful services
**forecast.url=**`<FORECAST SERVICES URL>`

**forecast.technique=** default technique to be applied for forecasting. The possible values are: ARIMA, ARIMA_FORCE_SEASONALITY, THETA, ETS, ETSDAMPED, BAGGEDETS, STL, NN, HYBRID, PROPHET)

### #SI Assessment connection - si_asssessment RESTful services
**assessSI.url=**`<SI_ASSESSMENT SERVICES URL>`

### #PABRE connection
**pabre.url=**`<PABRE SERVICES URL>`

### #Backlog connection – Backlog RESTful services
**backlog.url=**`<NEW ISSUE END POINT>`

### Web Server
**server.url=**`<DASHBOARD SERVICE URL>`

**server.port=**`<WEBSERVER PORT>`