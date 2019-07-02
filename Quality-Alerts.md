:rewind: [[User Guide]] >> 4. [[Quality Requirements Generation]] >> 4.1 Quality Alerts<br>
:arrow_backward: 3.3. [[Simulation from Quality Requirements to Strategic Indicators]]  | 4.2. [[Quality Requirements]]:arrow_forward:

***

This view informs about all the alerts that have been received, highlighting the new ones in red. Complementing the information about the alert (_Alert id_, _Date_, _Type_, _Element Id_, _Name_, _Value_, and _Threshold_), there information about the _Impacted Factors_ (when _Type_=METRIC) and Impacted Strategic Indicators (_Impacted SIs_).

![New alert with quality requirement](https://github.com/q-rapids/qrapids-dashboard/wiki/images/screenshots/alert_qr.png)

* **Search field**: The alerts table is filtered by any column.

![Alerts with filter](https://github.com/q-rapids/qrapids-dashboard/wiki/images/screenshots/alerts_filter.png)

* **Clicking on the Column Name**: The alerts table is sorted by this column. The table is sorted by default per _Date_.
* **Element Historical Assessment**: Clicking on a concrete _Name_ the historical view for the corresponding element raising the alert is open from 7 days before the alert to today. If _Type_=FACTOR, all the metrics impacting the factor will be included in the view.

![Alerts historical](https://github.com/q-rapids/qrapids-dashboard/wiki/images/screenshots/alerts_historic.png)

* **Associated Quality Requirement**: When there is a quality requirement associated the _Quality Requirement_ button appears. This button shows the quality requirement candidates when the alert has not been processed yet.

![QR form](https://github.com/q-rapids/qrapids-dashboard/wiki/images/screenshots/qr_candidate.png)

* **Decision**: When the alert has been processed and decision has been take, the _Decision_ button appears, showing the details of the decision (quality requirement and decision).

![QR decision](https://github.com/q-rapids/qrapids-dashboard/wiki/images/screenshots/qr_decision.png)
