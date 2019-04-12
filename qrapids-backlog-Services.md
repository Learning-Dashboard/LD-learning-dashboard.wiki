# Connection to the Backlog Tool
qrapids-backlog RESTful services are used to connect the dashboard with a concrete Backlog Tool. The dashoard uses this connection to export the generated QRs.

In order to configure the connection to these services, you need to configure the `backlog.url` in the `application.properties` file (detailed information in [[Dashboard Configuration File]])

## Export QR service

Example of the REST API endpoint

### REQUEST
`curl -XPOST <qr-issuetracker URL>/createIssue -H 'Content-Type: application/json' -d '`<br>
`{`<br>
    `"issue_summary": "QRAPIDS: This is a test issue",`<br>
    `"issue_description": "Lorem ipsum",`<br>
    `"issue_type": "Story"`<br>
`}'`<br>

### RESPONSE
`{`<br>
    `"issue_url": "https://<your jira url>/rest/api/latest/issue/201860",`<br>
    `"issue_id": "RPA-425"`<br>
`}`<br>
