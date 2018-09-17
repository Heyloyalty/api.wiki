<b>Important!</b> requires a reseller account. 

<a href="http://heyloyalty.com/partner" target="_blank">How to become a reseller</a><br/>

When issuing calls to the Heyloyalty Partner API you will be able to manage your partner accounts, by creating, editing, deleting and viewing usage. You will also be able to manage user accessibility for your accounts, by creating, editing or deleting partner account users.  

<b>Endpoint:</b> https://api.heyloyalty.com/reseller

<div class="alert alert-info">
All examples assumes that you are authenticated prior to usage. <br>
Please see how to authenticate in the <a href="/Heyloyalty/api/wiki/Getting-started">Getting started</a> section.
</div>
<br>

<div class="alert alert-info">All examples assumes that you are already authenticated. <a href="/docs/introduction">see how to authenticate</a></div>

* [Get account users](#users)
* [Get a single account user](#show)
* [Create an account  user](#create)
* [Edit an account  user](#edit)
* [Delete an account user](#delete)

<a name="users"></a>
## Get account users
Gets all user by account id

<pre><code>GET /accounts/:id/users</code></pre>

### Parameters
This method takes no parameters

### Example
Get all users with account id 1

<pre><code>http://api.heyloyalty.com/reseller/accounts/1/users</code></pre>

### Response
Status 200 ok

<pre><code>
[
    {
        "id": "1",
        "is_admin": "1",
        "is_shop": null,
        "role_id": "1",
        "name": "John",
        "email": "john@doe.com",
        "system_language_id": "1",
       "reference_id": "1",
        "timezone_id": "326",
        "created_at": "2014-01-01 00:00:00",
        "updated_at": "2014-01-01 00:00:00"
    }
]
</code></pre>
### Error response
<b>Account don't excist</b><br/>
Status 404 account not found

<a name="show"></a>
## Get a single account user
Gets a user by account id and user id

<pre><code>GET /accounts/:id/users/:id</code></pre>

### Parameters
This method takes no parameters

### Example
Get a user with account id 1 and user id 1

<pre><code>http://api.heyloyalty.com/reseller/accounts/1/users/1</code></pre>

### Response
Status 200 ok
<pre><code>
{
    "id": "1",
    "is_admin": "1",
    "is_shop": null,
    "role_id": "1",
    "name": "John",
    "email": "john@doe.com",
    "system_language_id": "1",
   "reference_id": "1",
    "timezone_id": "326",
    "created_at": "2014-01-01 00:00:00",
    "updated_at": "2014-01-01 00:00:00"
}

</code></pre>

### Error response
<b>Account don't excist</b><br/>
Status 404 account not found<br/>

<b>User not found</b><br/>
Status 404 user not found<br/>

<a name="create"></a>
## Create an account user
Creates a new user on an account

<pre><code>POST /accounts/:id/users</code></pre>

### Parameters
Name         | Description                                      | Type      | Required                                        
------------ | -------------------------------------------------|-----------|----------
name         | name on the user                                 | string    | x
email        | email on the user                                | string    | x
password     | password on the user, minimum 8 characters       | string    | x

### Example
Creates a user on account with id 1

<pre><code> http://api.heyloyalty.com/reseller/account/1/users/?name=john doe&email=john@doe.com&password=cHx0f7BB&reference_id=SB-1232</code></pre>

### Response
On success returns the new user id

Status 200 ok

<pre><code>{ "id": 2 }</code></pre>

### Error response
<b>Account don't excist</b><br/>
Status 404 account not found<br/>

<b>Missing fields</b><br/>
<pre><code>
{
    "name": [
        "The name field is required."
    ],
    "email": [
        "The email field is required."
    ],
    "password": [
        "The password field is required."
    ]
}
</code></pre>


<a name="edit"></a>
## Edit an account user
Edits a user on an account

<pre><code>PUT /accounts/:id/users/:id</code></pre>

### Parameters
See create a user for [parameters](#create)

### Example
Updates a user with account id 1 and user id 2

<pre><code>http://api.heyloyalty.com/reseller/accounts/1/users /2/?name=John Doe&email=john@doe.com&password=hgyt9J36Hi&reference_id=SB-2332</code></pre>

### Response
Status 204 on content

### Error response
<b>Account don't excist</b><br/>
Status 404 account not found<br/>

<b>User don't excist</b><br/>
Status 404 user not found<br/>

<b>Missing fields</b><br/>
<pre><code>
{
    "name": [
        "The name field is required."
    ],
    "email": [
        "The email field is required."
    ],
    "password": [
        "The password field is required."
    ]
}
</code></pre>

<a name="delete"></a>
## Delete an account user
Deletes a user on an account

<div class="alert alert-danger">Warning: this action can NOT be undone.</div>

<pre><code>DELETE /accounts/:id/users/:id</code></pre>

### Parameters
This method takes no parameters

### Example
Deletes a user on account with id 1 and user id 2

<pre><code>http://api.heyloyalty.com/reseller/accounts/1/users/1</code></pre>

### Response
Status 204 on content

### Error response
<b>Account don't excist</b><br/>
Status 404 account not found<br/>

<b>User don't excist</b><br/>
Status 404 user not found<br/>