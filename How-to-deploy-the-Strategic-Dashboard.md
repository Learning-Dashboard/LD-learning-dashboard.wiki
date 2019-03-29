Q-Rapids Strategic Dashboard is a web application developed with Java. Some data is stored in a PostgreSQL database and some in an Elasticsearch Cluster. It is composed by 3 components:
* qrapids-dashboard: the dashboard web application
* qrapids-si_assessment-rest: RESTful services that provide the assessment of the strategic indicators using Bayesian Networks instead an average.
* qrapids-forecast-rest: RESTful services that provide the forecasting techniques

The functionality of the dashboard can be complemented with a RESTfull service (qrapids-backlog-XXX) to export the quality requirements to the specific backlog tools. For instance to Jira ([qrapids-backlog-jira](https://github.com/q-rapids/qrapids-backlog-jira)) or open project [qrapids-backlog-openproject](https://github.com/q-rapids/qrapids-backlog-openproject)

In order to deploy the full set of functionalities, you need to deploy the 4 components in a web server.

# Prerequisites
* A web server, e.g. Tomcat (please refer to http://tomcat.apache.org for installation instructions).
* Oracle Java JRE (please refer to https://java.com/en/download/ for installation instructions)
* PostgreSQL, an open source object-relational database system (please refer to https://www.postgresql.org/download/). The development has been tested using version 9.5.9 for Windows. The information that you are going to need to configure the connection to the database is:URL and PORT where PostgreSQL is accessible, username, and password
* Q-Rapids Source Data Connectors ([qrapids-connect](https://github.com/q-rapids/qrapids-connect)) and Raw Data dashboards (Kibana).
* R Server
* Backlog RESTful Services

# Deployement

# Dashboard Configuration
