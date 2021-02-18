:rewind: [[User Guide]] >> 4. [[Quality Requirements Generation]] >> 4.1 Quality Alerts<br>
:arrow_backward: 3.3. [[Simulation from Quality Requirements to Strategic Indicators]]  | 4.2. [[Quality Requirements]]:arrow_forward:

***

This view informs about all the alerts that have been received, highlighting the new ones in red. Complementing the information about the alert (_Date_, _Type_, _Name_, _Value_, and _Threshold_), there information about the _Impacted Factors_ (when _Type_=METRIC) and Impacted Strategic Indicators (_Impacted SIs_).

![New alert with quality requirement](https://user-images.githubusercontent.com/48628943/108362999-b9e9d380-71f4-11eb-8b61-316a0381e7cf.png)

* **Search field**: The alerts table is filtered by any column.

![Alerts with filter](https://user-images.githubusercontent.com/48628943/108363378-25cc3c00-71f5-11eb-90ba-5c4699ae4ef0.png)

* **Clicking on the Column Name**: The alerts table is sorted by this column. The table is sorted by default per _Date_.
* **Element Historical Assessment**: Clicking on a concrete _Name_ the historical view for the corresponding element raising the alert is open from 7 days before the alert to today. If _Type_=FACTOR, all the metrics impacting the factor or if _Type_=STRATEGIC_INDICATOR, all the factors impacting the strategic indicator will be included in the view.

![Alerts historical](https://github.com/q-rapids/qrapids-dashboard/wiki/images/screenshots/alerts_historic.png)

* **Associated Quality Requirement**: When there is a quality requirement associated the _Quality Requirement_ button appears. This button shows the quality requirement candidates when the alert has not been processed yet.

![QR form](https://github.com/q-rapids/qrapids-dashboard/wiki/images/screenshots/qr_candidate.png)

* **Decision**: When the alert has been processed and decision has been take, the _Decision_ button appears, showing the details of the decision (quality requirement and decision).

![QR decision](https://github.com/q-rapids/qrapids-dashboard/wiki/images/screenshots/qr_decision.png)
