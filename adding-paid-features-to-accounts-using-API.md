You need a reseller account and access, to use this feature.
It's meant to let you add "paid features" to an existing account, which you're the active reseller for, from your backend.

Example for Endpoints can be found below.



##List paid features currently available

GET /reseller/paidfeatures

Response: 200 OK JSON:

<pre><code>
[
{
"name": "ThisIsAFeature",
"id": 1
},
{
"name": "ThisIsAnotherFeature",
"id": 8
}
]
</code></pre>


##List paid features on account

GET /reseller/paidfeatures/account/{accountId}

Response: 200 OK JSON:

<pre><code>
[
{
"id": 1,
"name": "AwesomeFeature1"
},
{
"id": 2,
"name": "AwesomeFeature2"
}
]
</code></pre>

If given wrong featureId:

Errors: 

`400 Bad Request: "Invalid id specified"`


##Assign paid feature to account

POST /reseller/paidfeatures/assign
JSON Body:
<pre><code>
{
"accountId": 1,
"featureId": 2
}
</code></pre>
`Response: 204 OK empty response`

Errors:

`400 Bad Request: "Invalid id specified"`

`400 Bad Request: "Invalid feature specified"`

`400 Bad Request: "Paid feature already connected to this account"`



##Get accounts with a specific feature

GET reseller/paidfeatures/listAccounts/{featureId}
<pre><code>
[
{
"name": "Heyloyalty account",
"id": 1
}
]
</code></pre>

Errors:

`400 Bad Request: "Invalid feature specified"`


##Delete a feature from an account:

DELETE reseller/paidfeatures/{featureId}/{accountId}

Response 204 OK empty response

Errors:

`400 Bad Request: "Invalid id specified"`

`400 Bad Request: "Invalid feature specified"`