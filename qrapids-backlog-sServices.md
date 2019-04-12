# Connection to the Backlog Tool
qrapids-backlog RESTful services are used to connect the dashboard with a concrete Backlog Tool. The dashoard uses this connection to export the generated QRs.

# Export QR service

Example of the REST API endpoint

#### REQUEST
curl -XPOST <qr-issuetracker server>:8080/issue/create -H 'Content-Type: application/json' -d '
{
    "issue_summary": "QRAPIDS: This is a test issue",
    "issue_description": "Lorem ipsum",
    "issue_type": "Story"
}'

#### RESPONSE
{
    "issue_url": "https://<your jira url>/rest/api/latest/issue/201860",
    "issue_id": "RPA-425"
}