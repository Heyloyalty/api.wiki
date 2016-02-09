<b>Warning!</b> requires reseller account. <a href="http://heyloyalty.com/partner" target="_blank">How to become a reseller</a><br/>


When issuing calls to the Heyloyalty Partner API you will be able to manage your partner accounts, by creating, editing, deleting and viewing usage. You will also be able to manage user accessibility for your accounts, by creating, editing or deleting partner account users.  

<b> Partner API URL: https://api.heyloyalty.com/reseller</b>
<div class="alert alert-info">All examples assumes that you are already authenticated. <a href="/docs/introduction">see how to authenticate</a></div>

* [Get an account plan](#plan)
* [Create an account  plan](#create)
* [Update an account  plan](#edit)

<a name="plan"></a>
## Get account plan
Gets account plan by account id

<pre><code>GET /accounts/:id/plan</code></pre>

### Parameters
This method takes no parameters

### Example
Get plan with with account id 1

<pre><code>http://api.heyloyalty.com/reseller/accounts/1/plan</code></pre>

### Response
Status 200 ok

<pre><code>
[
    {
        "planName": "freemium",
        "accountId": "1",
        "emailHardValue": "300",
        "emailSoftValue": "100",
        "smsHardValue": "300",
        "smsSoftValue": "100"
    }
]
</code></pre>
### Error response
<b>Account don't excist</b><br/>
Status 404 account not found

<b>Plan don't excist</b><br/>
Status 404 plan not found

<a name="create"></a>
## Create an account plan
Creates a new plan on an account

<pre><code>POST /accounts/plan/create</code></pre>

### Parameters
Name         | Description                                      | Type      | Required                                        
------------ | -------------------------------------------------|-----------|----------
plan_name         | name on the plan                                 | string    | x
account_id        | id for the account                                | string    | x
email_hard_value     | email hard value       | string    | x
email_soft_value     | email soft value       | string    | x
sms_hard_value     | sms hard value       | string    | x
sms_soft_value     | sms soft value       | string    | x

### Example
Creates a user on account with id 1

<pre><code> http://api.heyloyalty.com/reseller/account/1/users/?plan_name=freemium &account_id=1&email_hard_value=300&email_soft_value=100&sms_hard_value=300&sms_soft_value=100</code></pre>

### Response
On success returns the new plan id

Status 200 ok

<pre><code>{ "id": 2 }</code></pre>

### Error response
<b>Account don't excist</b><br/>
Status 404 account not found<br/>

<a name="edit"></a>
## Update an account plan
Update a plan on an account

<pre><code>PUT /accounts/:id/plan/update</code></pre>

### Parameters
See create a plan for [parameters](#create)

### Example
Updates a plan with account id 1 

<pre><code>http://api.heyloyalty.com/reseller/accounts/1/plan/update/?plan_name=freemium &account_id=1&email_hard_value=300&email_soft_value=100&sms_hard_value=300&sms_soft_value=100</code></pre>

### Response
Status 204 on content

### Error response
<b>Plan don't excist</b><br/>
Status 404 plan not found<br/>