The dasboard is divided by different components that provides the different features. You need to clone and build the components from the corresponding repositories according to the functionality you want to deploy
*  [**qrapids-dasboard.war**](https://github.com/q-rapids/qrapids-dashboard) file.
*  [**qrapids-si_assessment-rest.war**](https://github.com/q-rapids/qrapids-si_assessment-rest) file. This component provides the qualitative assessment for the strategic indicators using Bayesian networks. The quantitative approach is already included in the **qrapids-dasboard** component
* [**qrapids-forecast-rest.war**](https://github.com/q-rapids/qrapids-forecast-rest) file. This component provides the prediction features.
* **qrapids-backlog-XXX.war** file. This component provides the export capability to your backlog when Quality Requirements are generated inside the Strategic Dashboard.

Once you have the war files you need, you need to follow the instructions described at [How to deploy the Strategic Dashboard](https://github.com/q-rapids/qrapids-dashboard/wiki/How-to-deploy-the-Strategic-Dashboard).

You can find the instructions of how to build the component in the **README.md** file of the corresponding repositories.


