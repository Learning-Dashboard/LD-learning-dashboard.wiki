Q-Rapids Dashboard is a web application developed in Java. Some data is stored in a PostgreSQL database and some in an Elasticsearch Cluster. It is composed by 4 components:
* **qrapids-dasboard**: web application providing all the functionality to the final user
* **qrapids-si_assessment-rest**: RESTful service providing strategic indicators assessment using Bayesian Networks instead of an average
* **qrapids-forecast-rest**: RESTful service prodiding prediction functionality
* **qrapids-backlog-XXX**: RESTful services to export the quality requirements to the specific tools that manage the backlog. For instance [qrapids-backlog-openproject](https://github.com/q-rapids/qrapids-backlog-openproject) is used if the backlog is managed in _OpenProject _or [qrapids-backlog-jira](https://github.com/q-rapids/qrapids-backlog-jira) if the backlog is managed in _Jira_.

# Requisites
The requisites to deploy Q-Rapids Dashboard are:
* A web server, e.g. Tomcat
* Oracle Java JRE
* PostgreSQL, an open source object-relational database system. The information that you are going to need to configure the connection to the database is: URL and PORT where PostgreSQL is accessible, username, and password
* Elastic Search
* R Server
* PABRE RESTful service (available at https://github.com/OpenReqEU/requirement-patterns). Please, follow the instructions shown at section "Running the project with pabre-ws.war" in the README.md to correctly deploy PABRE.

# Other Q-Rapids components needed
The data is ingested and analysed by the following components
* Q-Rapids Source Data Connectors ([qrapids-connect](https://github.com/q-rapids/qrapids-connect))
* Q-Rapids Data Analysis component ([qrapids-eval](https://github.com/q-rapids/qrapids-eval))
* Q-Rapids quality alerts component ([qrapids-alert](https://github.com/q-rapids/qrapids-alert))

# Deployment Steps
The installation package should contain 4 war files  and one text file containing some R scripts:
* **qrapids-dashboard-X.Y.X.war**
* **qrapids-forescast-rest-X.Y.X.war**
* **qrapids-si_assessment-X.Y.X.war**
* **qrapids-backlog-XXX.war**
* **TimeSeriesFunctions-X.Y.X.R**


## Step 1: Deploy Strategic Indicators Assessment RESTful services
1. Deploy **qrapids-si_assessment-X.Y.X.war** in your Web Server

## Step 2: Deploy Forecasting RESTful services
1. Deploy **qrapids-forescast-rest-X.Y.X.war** in your Web Server
1. Copy **TimeSeriesFunctions-X.Y.X.R** to a accesible folder (RSCRIP_FOLDER)
1. Configure forecasting 
`Rserve.host=<RSERVER IP>`<br>
`Rserve.port=<RSERVER PORT>`<br>
`Rscripts.location=<RSCRIP_FOLDER>/TimeSeriesFunctions-X.Y.X.R`
1. Installing some R packages, from an R console<br>
`>install.packages("Rserve")`<br>
`>install.packages("forecast")`<br>
`>install.packages("elastic")`<br>
`>install.packages("prophet")`<br>
`>install.packages("forecastHybrid")`<br>

The Rserve is already prepared to be run:<br>
`> library(Rserve)`<br>
`> Rserve()`<br>

By default, Rserve will start the server listening on the 6311 port. You can change it if you prefer to use another port with the parameter “port”:<br>
`>Rserve(port=6312)`

## Step 3: Deploy Backlog RESTful services
1. Deploy the corresponding **qrapids-backlog-XXX.war** in your Web Server

## Step 4: Deploy Dashboard web application
1. Create a database in the PostgreSQL database system:<br>
`CREATE DATABASE qrdashboard;`
1. Deploy the **qrapids-dashboard-X.Y.X.war** in your Web Server
1. Configure the dashboard. Details about the dashboard configuration are in [[Dashboard Configuration file]]

## Step 5: Check ElasticSerach indexes

Check if you have the indexes for each product you have configured for the **qrapids-eval**. If the strategic_indicators indexes are missing, you must create them manually with the following statement:

`PUT strategic_indicators.default`<br>
`{`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`"aliases": {},`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`"mappings": {`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"strategic_indicators": {`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"properties": {`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"datasource": {`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"type": "keyword"`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`},`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"description": {`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"type": "text"`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`},`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"evaluationDate": {`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"type": "date"`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`},`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"strategic_indicator":{`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"type": "keyword"`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`},`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"name": {`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"type": "keyword"`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`},`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"project": {`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"type": "keyword"`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`},`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"value": {`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"type": "double"`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`}`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`}`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`}`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`}`<br>
`}`<br>

Detailed information aobut the Elasticsearch indexes accessed by the dashboard in [[Elasticsearch Indexes]]

