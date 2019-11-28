# Connection to the Backlog Tool
qrapids-backlog RESTful services are used to connect the dashboard with a concrete Backlog Tool. The dashoard uses this connection to:
* export the generated QRs.
* know the list of milestones for a project: Milestone is referring to important dates for the project (internal releases, releases, quality check points,...).
* Know the list of phases for a project (**under development**): A phase is any kind of period of time (project phases, sprints, ...).

In order to configure the connection to these services, you need to configure the `backlog.url` in the `application.properties` file (detailed information in [[Configuration File]])

## Export QR service
Example of the REST API endpoint
### REQUEST
`curl -XPOST <qr-issuetracker URL>/createIssue -H 'Content-Type: application/json' -d '`<br>
`{`<br>
&nbsp; &nbsp; &nbsp;`"issue_summary": "QRAPIDS: This is a test issue",`<br>
&nbsp; &nbsp; &nbsp;`"issue_description": "Lorem ipsum",`<br>
&nbsp; &nbsp; &nbsp;`"issue_type": "Story",`<br>
&nbsp; &nbsp; &nbsp;`"project_id": "testproject",`<br>
&nbsp; &nbsp; &nbsp;`"decision_rationale": "Lorem ipsum"`<br>
`}'`<br>

### RESPONSE
`{`<br>
&nbsp; &nbsp; &nbsp;`"issue_url": "https://<your jira url>/rest/api/latest/issue/201860",`<br>
&nbsp; &nbsp; &nbsp;`"issue_id": "RPA-425"`<br>
`}`<br>

The `project_id` paremeter is comming from the `Backlog Id` attribute from the project, it can be customised in the Products configuration form. If the project does not have a backlog id, the product_id will be filled with the project id used by Q-Rapids Tool for identifying the assessed projects (the text used for the indexes suffix in the Elastic).


## Import Milestones
Example of the REST API endpoint

### REQUEST
`curl -X GET ‘<qr-issuetracker-url>/milestones?project_id=PR_X12&date_from=2019-08-01’`<br>

date_from is optional:
* filled: the result is the list of milestones from this day
* not filled: the result is the list of all milestones associated to the project

### RESPONSE

`[{`<br>
&nbsp; &nbsp; &nbsp;`"date":"2019-08-04",`<br>
&nbsp; &nbsp; &nbsp;`"name": "Version 1.3",`<br>
&nbsp; &nbsp; &nbsp;`"description": "Version 1.3 adding new features",`<br>
&nbsp; &nbsp; &nbsp;`"type":"Release"`<br>
`},{`<br>
&nbsp; &nbsp; &nbsp;`"date": "2019-08-21",`<br>
&nbsp; &nbsp; &nbsp;`"name": "Version 1.4",`<br>
&nbsp; &nbsp; &nbsp;`"description":"Version 1.4 adding new features",`<br>
&nbsp; &nbsp; &nbsp;`"type": "Release"`<br>
`},{`<br>
&nbsp; &nbsp; &nbsp;`"date":"2019-09-10",`<br>
&nbsp; &nbsp; &nbsp;`"name":"Version 1.5",`<br>
&nbsp; &nbsp; &nbsp;`"description": "Version 1.5 adding new features",`<br>
&nbsp; &nbsp; &nbsp;`"type": "Release"`<br>
`}]`<br>

## Import Phases
Example of the REST API endpoint

### REQUEST
`curl -X GET ‘<qr-issuetracker-url>/phases?project_id=PR_X12&date_from=2019-09-01’`<br>

date_from is optional:
* filled: the result is the list of phases which start from this day (excluded)
* not filled: the result is the list of all phases associated to the project

### RESPONSE
`[{`<br>
&nbsp; &nbsp; &nbsp;`"date_from": "01/04/2019",`<br>
&nbsp; &nbsp; &nbsp;`"date_to": "30/04/2019"`<br>
&nbsp; &nbsp; &nbsp;`"phase_name": "Project set-up",`<br>
&nbsp; &nbsp; &nbsp;`"phase_description": "Eliciting project goals & setting-up the infrastruture and teams",`<br>
`},{`<br>
&nbsp; &nbsp; &nbsp;`"date_from": "01/05/2019",`<br>
&nbsp; &nbsp; &nbsp;`"date_to": "15/05/2019"`<br>
&nbsp; &nbsp; &nbsp;`"phase_name": "Design",`<br>
&nbsp; &nbsp; &nbsp;`"phase_description": "Defining project requirements and initial design",`<br>
`},{`<br>
&nbsp; &nbsp; &nbsp;`"date_from": "16/05/2019",`<br>
&nbsp; &nbsp; &nbsp;`"date_to": "30/09/2019"`<br>
&nbsp; &nbsp; &nbsp;`"phase_name": "Development",`<br>
&nbsp; &nbsp; &nbsp;`"phase_description": "Development, Testing, and Releasing",`<br>
`}]`<br>
