<b>Warning!</b> requires reseller account. <a href="http://heyloyalty.com/partner" target="_blank">How to become a reseller</a><br/>

When issuing calls to the Heyloyalty Partner API you will be able to manage your partner accounts, by creating, editing, deleting and viewing usage. You will also be able to manage user accessibility for your accounts, by creating, editing or deleting partner account users.

<b> Partner API URL: https://api.heyloyalty.com/reseller</b>
<div class="alert alert-info">All examples assumes that you are already authenticated. <a href="/Heyloyalty/api/wiki/Getting-started">see how to authenticate</a></div>

* [Get accounts](#accounts)
* [Get a single account](#show)
* [Get a single account usage](#usage)
* [Create an account](#create)
* [Edit an account](#edit)
* [Delete an account](#delete)
* [Heypush feature on an account](#heypush)

<a name="accounts"></a>
## Get accounts
Show accounts related to reseller id

<pre><code> GET /accounts </code></pre>

### Parameters
Method accepts no parameters

### Example
Gets all accounts related to a reseller id

<pre><code> https://api.heyloyalty.com/reseller/accounts </code></pre>

### Response
Status 200 ok

<pre><code>
[
    {
        "id": "1",
        "type": "active",
        "name": "Loyalitets Bureauet",
        "firstname": "John",
        "lastname": "Doe",
        "mobile": "88888888",
        "phone": "88888888",
        "address": "Jens Baggesensvej 47",
        "address_2": null,
        "zipcode": "8200",
        "city": "Århus N",
        "cvr_no": "1234567890",
        "created_at": "2014-01-01 00:00:00",
    }
]

</code></pre>

### Error response

<b>No account</b><br/>
Status 404 not found

<a name="show"></a>
## Get a single account
Gets information about a single account

<pre><code> GET /accounts/:id </code></pre>

### Parameters
This method takes no parameters.       

### Example
Get account information from account with id of 1.

<pre><code> https://api.heyloyalty.com/reseller/accounts/1 </code></pre>

### Response
Status 200 ok

<pre><code>
{
    "id": "1",
    "type": "active",
    "name": "Loyalitets Bureauet",
    "firstname": "Loyalitets",
    "lastname": "Bureauet",
    "mobile": "88888888",
    "phone": "88888888",
    "address": "Jens Baggesensvej 47",
    "address_2": null,
    "zipcode": "8200",
    "city": "Århus N",
    "cvr_no": "1234567890",
    "api_secret": "e9433d45eead594a721cf30adcf35d70",
    "api_key": "5a0f2d5629afa615",
    "notes": []
}

</code></pre>

### Error response

<b>No account</b><br/>
Status 404 not found

<a name="usage"></a>
## Get a single account usage
Gets the accounts usage

<pre><code> GET /accounts/:id/usage </code></pre>

### Parameters
Name         | Description                                      | Type                                              
------------ | -------------------------------------------------|-----------
from         | YYYY-MM-DD H:I:S                                 | datetime
to           | YYYY-MM-DD H:I:S                                 | datetime

### Examples
Gets an account usage with id 1 and within a time range

<pre><code> https://api.heyloyalty.com/reseller/accounts/1/usage/?from=2014-01-01 00:00:00&to=2014-02-12 00:00:00 </code></pre>

### Response
Status 200 ok

<pre><code>
{
    "campaign": {
        "email": [],
        "sms": []
    },
    "autoresponder": {
        "email": [],
        "sms": []
    },
    "sms_countries": []
}

</code></pre>

### Error response

<b>Account doesn't exist</b><br/>
Status 404 account not found

<a name="create"></a>
## Create an account
Creates a new account

<pre><code> POST /accounts </code></pre>
### Parameters

Name         | Description                                      | Type      | Required                                        
------------ | -------------------------------------------------|-----------|----------
name         | account name                                     | string    | x
firstname    | account firname                                  | string    |
lastname     | account lastname                                 | string    |
mobile       | account mobile                                   | int       |
phone        | account phone                                    | int       | 
address      | account address                                  | string    |
address_2    | account address 2                                | string    |
zipcode      | account zipcode                                  | string    |
city         | account city                                     | string    |
cvr_no       | your company cvr number                          | int       |
type         | active, demo, freemium or suspended              | string    | x

### Examples
Minimum parameters for creating an account.

<pre><code> https://api.heyloyalty/reseller/?name=myaccount </code></pre>

All parameters for creating an account.

<pre><code> https://api.heyloyalty.com/reseller/name=myaccount&firstname=my&lastname=account&mobile=00000000&phone=00000000&address=st sct Andrews 58&address_2=st road 41&zipcode=12000&city=mycity&cvr_no=123456789 </code></pre>

### Response
The id of the new account is returned

Status 201 Created

<pre><code> { id:1 } </code></pre>

### Error response

<b>Missing fields</b><br/>
<pre><code>{ "name": [ "The name field is required."] }</code></pre>

<a name="edit"></a>
## Edit an account
Updates an account with the specified parameters, parameters not specified will not be updated.

<pre><code> PUT /accounts/:id </code></pre>

### Parameters
   
See create an account for other [parameters](#create)

### Examples
Updates an account name

<pre><code> https://api.heyloyalty.com/reseller/accounts/1/?name=MyCompany </code></pre>

Suspend an account

<pre><code> https://api.heyloyalty.com/reseller/accounts/1/?name=MyCompany&type=suspended </code></pre>
### Response
Status 204 no content

### Error response
<b>Account don't excist</b><br/>
Status 404 account not found


<a name="delete"></a>
## Delete an account
Deletes an account

<div class="alert alert-danger">Warning: this action can NOT be undone.</div>

<pre><code> DELETE /accounts/:id </code></pre>

### Parameters
This method takes no parameters

### Example
Deletes an account with 1 as id.

<pre><code>https://api.heyloyalty.com/reseller/accounts/1</code></pre>

### Response
Status 204 no content

The method does not return anything on success

### Error response

<b>Account don't excist</b><br/>
Status 404 account not found

<a name="heypush"></a>
## Heypush feature on an account
Does account have heypush / adds heypush / removes heypush

<pre><code> GET /accounts/:id/heypush </code></pre>

### Parameters
This method takes no parameters

### Example
Checks if an account with 1 as id has heypush.

<pre><code>https://api.heyloyalty.com/reseller/accounts/1/heypush</code></pre>

### Response
Status 200 ok

<pre><code>"Account has webpush"</code></pre>

### Error response

Status 404 not found

<pre><code>"No webpush active on account"</code></pre>


<pre><code> POST /accounts/:id/heypush </code></pre>

### Parameters
This method takes no parameters

### Example
Adds heypush to an account with 1 as id.

<pre><code>https://api.heyloyalty.com/reseller/accounts/1/heypush</code></pre>

### Response
Status 200 ok

The method does not return anything on success


<pre><code> DELETE /accounts/:id/heypush </code></pre>

### Parameters
This method takes no parameters

### Example
Deletes heypush on an account with 1 as id.

<pre><code>https://api.heyloyalty.com/reseller/accounts/1/heypush</code></pre>

### Response
Status 200 ok

The method does not return anything on success