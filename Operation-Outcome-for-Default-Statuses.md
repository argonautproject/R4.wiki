Example of possible OperationOutcome Resource if unable to perform a 'get all' search

~~~json
{
  "resourceType": "OperationOutcome",
  "id": "no-status",
  "issue": [
    {
      "severity": "error",
      "code": "business-rule",
      "details": {
        "text": "A \"status\" search parameter is required for this search"
      },
      "diagnostics": "valid statuses include active, inactive, resolved"
    }
  ]
}
~~~