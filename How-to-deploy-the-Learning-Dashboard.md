The LEarning Dashboard is a web application developed in Java. Some data is stored in a PostgreSQL database and some in a MongoDB Database. It is composed by 4 components:

* **LD-learning-dasboard**: Web application providing all the functionality to the final user.

* **LD-si_assessment-rest**: RESTful service providing strategic indicators assessment using Bayesian Networks instead of an average.

* **LD-forecast-rest**: RESTful service providing prediction and forecasting functionality.

# Requisites
The requisites to deploy Learning Dashboard are:

* A web server, e.g. Tomcat.

* Oracle Java JRE.

* PostgreSQL, an open source object-relational database system.

* MongoDB, a NoSQL database system.

* R Server

    1. [Download](https://cran.r-project.org/bin/) and install R in the machine where the R server will be deployed. For Linux, version 3.4.4 is recommended, and for Windows, version 3.5.3. For Linux, the libraries libssl and libcurl may be needed to install the R packages, install the corresponding ones for your distro. For Windows, Rtools may be needed.

    2. (Optional step) For Linux, the installation of the "prophet" package can be speeded up installing the "rstan" binaries beforehand. [RStan on Linux ( Section "Installing from the repository")](https://github.com/stan-dev/rstan/wiki/Installing-RStan-on-Linux)

* PABRE-WS, deployed externally in the following [endpoint](http://gessi3.cs.upc.edu/pabre-ws). The code is available at https://github.com/OpenReqEU/requirement-patterns

# Other Learning Dashboard components Required
The data is ingested and analysed by the following components

* Source Data Connectors ([LD-connect](https://github.com/learning-dashboard/LD-connect))

* Data Analysis component ([LD-eval](https://github.com/learning-dashboard/LD-eval))

# Deployment Steps
The instructions included in this deployment guidelines explain how to deploy the dashboard using all the needed war files. The needed war files can be found in the installation package included in the [Learning Dashboard releases](https://github.com/learning-dashboard/LD-learning-dashboard/releases) or you can generate them by yourself following the [How to make your own Learning Dashboard deployment](https://github.com/learning-dashboard/LD-learning-dashboard/wiki/How-to-make-your-own-Learning-Dashboard-deployment).

In order to install the dashboard, you need to have the following files:
* **LD-learning-dashboard.war**
* **LD-forescast-rest.war**
* **LD-si_assessment.war**
* **TimeSeriesFunctions.R** 

## Step 1: Deploy Learning Indicators Assessment RESTful services
1. Deploy **LD-si_assessment.war** in your Web Server

## Step 2: Deploy Forecasting RESTful services
1. Deploy **LD-forescast-rest.war** in your Web Server
1. Copy **TimeSeriesFunctions.R** to an accesible folder (RSCRIPTS_FOLDER). You can use the APACHE version of the scripts (included in the installation package), including only one forecasting method, or use the GPL version of the scripts containing the complete set of forecasting methods, available in the [forecast-RScript repository](https://github.com/learning-dashboard/LD-forecast-RScript)
1. Configure forecasting, setting the correponding values in the following application.properties file: <br>
`Rserve.host=<RSERVER IP>`<br>
`Rserve.port=<RSERVER PORT>`<br>
`Rscripts.location=<RSCRIPT_FOLDER>/TimeSeriesFunctions.R`
1. Install the required R packages, from an R console, depending on the .R script file you have deployed:<br>
    1. If you deployed the .R script file (APACHE version) included in the installation package:<br>
`install.packages("devtools")`<br>
`library(devtools)`<br>
`install_version("prophet", version="1.0")`<br>
`install_version("Rserve", version="1.8-11")`<br>
`install_version("mongolite", version="2.7.2")`<br>
    1. If you deployed the .R script file (GPL version) from [LD-forecast-RScript](https://github.com/learning-dashboard/LD-forecast-RScript) repository:<br>
`install.packages("devtools")`<br>
`library(devtools)`<br>
`install_version("forecast", version="8.21")`<br>
`install_version("prophet", version="1-.0")`<br>
`install_version("Rserve", version="1.8-11")`<br>
`install_version("mongolite", version="2.7.2")`<br>
`install_version("forecastHybrid", version="5.0.19")`<br>
1. The Rserve is already prepared to be run:<br>
`library(Rserve)`<br>
`Rserve()`<br>

By default, Rserve will start the server listening on the 6311 port. You can change it if you prefer to use another port with the parameter “port” (and setting the corresponding one in the application property Rserve.port): `Rserve(port=6312)`

## Step 4: Deploy Dashboard web application
1. Create a database in the PostgreSQL database system:<br>
`CREATE DATABASE postgres;`
1. Deploy the **LD-learning-dashboard.war** in your Web Server
1. Configure the dashboard. Details about the dashboard configuration are in [[Configuration file]]

## Step 6: Check MongoDB indexes

Check if you have the indexes for each product you have configured for the **LD-eval**. 

Detailed information about the MongoDB indexes accessed by the dashboard in [[MongoDB Collections]]

