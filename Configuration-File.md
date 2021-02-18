The dashboard is configuring using an `application.properties` file. If you are using Tomcat as a Web Server, this file is located at: `<Tomcat folder>\webapps\qrapids-dasbhoard-X.Y.Z\ WEB-INF\classes`.

### #Local database connection
**spring.datasource.url=** `jdbc:postgresql://<postgresql IP>:<postgresql PORT>/<DATABASE NAME>`<br>
**spring.datasource.username=**`<postgresql user>`<br>
**spring.datasource.password=**`<postgresql password>`<br>


### #QMA (Quality Model Assessment), connection to the elasticsearch
**qma.ip=**`AAA.BB.CC.CC`<br>
**qma.port=**`XXX`<br>
**qma.path=**`YYY`<br>
**qma.prefix**=prefix used in the indexes name(if necessary)<br>
**qma.username=**(if necessary)<br>
**qma.password=**(if necessary)<br>

### #URL where the raw data dashboards are accessible
**rawdata.dashboard=**`<KIBANA IP>:<KIBANA PORT>/app/kibana#/dashboards?_g=()`<br>

### #Forecast connection – prediction RESTful services
**forecast.url=**`<FORECAST SERVICES URL>`<br>

**forecast.technique=** default technique to be applied for forecasting. The possible values are: ARIMA, ARIMA_FORCE_SEASONALITY, THETA, ETS, ETSDAMPED, BAGGEDETS, STL, NN, HYBRID, PROPHET)<br>

### #SI Assessment connection - si_asssessment RESTful services
**assessSI.url=**`<SI_ASSESSMENT SERVICES URL>`

### #PABRE connection
**pabre.url=**`<PABRE SERVICES URL>`

### #Backlog connection – Backlog RESTful services (see [[qrapids backlog Services]])
**backlog.newIssue.url=**`<BACKLOG SERVICE - NEW QR>` (the dashboard provides the test service `<DASHBOARD URL>/api/createIssueTest`)<br>
**backlog.milestones.url=**`<BACKLOG SERVICES - MILESTONES LIST>` (the dashboard provides the test service `<DASHBOARD URL>/api/milestonesTest`)<br>
**backlog.phases.url=**`<BACKLOG SERVICES - PHASES LIST>` (the dashboard provides the test service `<DASHBOARD URL>/api/phasesTest`)<br>

### #Help menu links
**help.process=**`<Q-Rapids Process webpage>`<br>
**help.userguide=**`<User Guide page in the dashboard wiki>`<br>
**help.support=**`<Issues section of the dashboard repository>`

### #About custom information
**about.custom.text=**`<Custom text, that will be shown in About section>`

### #JasperServer connection - Reporting feature (see [configuring reports](https://github.com/q-rapids/qrapids-dashboard_reports))
**jasperServer.url=**`<JASPER SERVICE URL>`<br>
**jasperserver.user=**`<JASPER SERVER USERNAME>`<br>
**jasperserver.password=**`<JASPER SERVER PASSWORD>`

### #Schedule and config of qr-eval execution

**cron.expression=**`<CRON EXPRESSION>` specifying when quality model evaluation must be done, e.g.  0 0 2 * * ? (every day at 2am) <br>
**projects.dir=**`<PROJECTS FOLDER PATH>`

### #Web Server
**server.url=**`<DASHBOARD SERVICE URL>`<br>
**server.port=**`<WEBSERVER PORT>`