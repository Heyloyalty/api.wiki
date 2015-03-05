# Members

* [List members](#list)
* [Get a single member](#show)
* [Create a member](#create)
* [Edit a member](#edit)
* [Delete a member](#delete)

<a name="list"></a>
## List members

Lists the members of a list.

	GET /lists/:listid/members
	
### Parameters

Name         | Description                   | Default
------------ | ----------------------------- | -------
page         | The page set to recieve       | 1
perpage      | The number of members per page | 50
orderby      | The name of the field to order by | created_at
order        | The order direction. Ascending: 1, Descending: -1. | 1
filter       | See filtering. |
logic        | The filtering logic to apply when using multiple filters. Can be "and" or "or". | and

### Filtering

Members can be filtered using a number of different conditional operators. For example, to get members who's first name is John, the *eq* operator can be used on the *firstname* field.

	filter[firstname][eq][]=john
	
To find members who's first name is either John or Jane:

	logic=or&filter[firstname][eq][]=john&filter[firstname][eq][]=jane

Notice that the *logic* parameter is set to "or". This means that only one of the given filter conditions must be met for at member to be matched.

The following conditional operators are available:

Name  | Description               | Applies to
----- | --------------------------| ------------------------------------------
eq    | Equal to                  | text, number, date, boolean, single choice
neq   | Not equal to              | text, number, date, boolean, single choice
sw    | Starts with               | text
ew    | Ends with                 | text
ct    | Contains                  | text
nct   | Does not contain          | text
gt    | Greater than              | number, date
gte   | Greater than or equal to  | number, date
lt    | Less than                 | number, date
lte   | Less than or equal to     | number, date
in    | In                        | single choice, multiple choice
nin   | Not in                    | single choice, multiple choice
ina   | In all                    | multiple choice

When filtering a choice field, the id of the targetet options(s) should be used.

Filters are case insensitive.

### Response

Status: 200 OK

	"page": 1,
    "per_page": 50,
    "total": 276,
    "members": [
        {
            "id": "51a4b7f4edf288f9140000ab",
            "status": "active",
            "sent_mail": 0,
            "sent_sms": 0,
            "open_rate": 0,
            "created_at": "2012-04-22 02:17:06",
            "updated_at": "2012-04-22 02:17:06",
            "firstname": "John",
            "lastname": "Doe",
            "email": "john@doe.com",
            "country": {
                "id": 165,
                "value": "Norway"
            },
            "age_group": {
                "id": 5,
                "value": "51 - 60"
            },
            "interests": [
                {
                    "id": 13,
                    "value": "Music"
                },
                {
                    "id": 15,
                    "value": "Sports"
                }
            ]
        }, ...
<br/><b>No members</b><br/>
Status 200 ok <br/>
<pre><code>{"page": 1,"per_page": 50,"total": 0,"members": [] }</code></pre>
### Error response

<b>List not found</b><br/>
Status 404 list not found

<a name="show"></a>
## Get a single member

Gets member details by a given id.

	GET /lists/:listid/members/:id

### Parameters

The method takes no parameters.

### Response

Status: 200 OK

	{
    "id": "51a4b7f4edf288f9140000ab",
    "status": "active",
    "fields": {
        "firstname": {
            "type": "fixed",
            "format": "text",
            "name": "firstname",
            "label": "First Name",
            "value": "Jane"
        },
        "lastname": {
            "type": "fixed",
            "format": "text",
            "name": "lastname",
            "label": "Last Name",
            "value": "Doe"
        },
        "email": {
            "type": "fixed",
            "format": "text",
            "name": "email",
            "label": "E-mail",
            "value": "jane@doe.com"
        },
        "interests": {
            "type": "custom",
            "format": "multi",
            "name": "interests",
            "label": "Interests",
            "options": {
                "7": "Music",
                "8": "Books",
                "9": "Movies",
                "10": "Travel",
                "11": "Sports",
                "12": "Cooking",
                "13": "Shopping"
            },
            "value": [
                7,
                8,
                13
            ]
        }
    },
    "created_at": "2012-04-22 02:17:06",
    "updated_at": "2012-04-22 02:17:06"
	}
### Error response

<b>List not found</b><br/>
Status 404 list not found<br/>

<b>Member not found</b><br/>
Status 404 member not found

<a name="create"></a>
## Create a member

Adds a new member to the list specified by an id.

	POST /lists/:listid/members
	
### Parameters
<div class="alert alert-info">You can get the members parameters by calling the list first GET /lists/:id</div>

Each field value for the member is passed as postfields. For example, if the list has a firstname, lastname and email field, the postfields should be:

	firstname=John&lastname=Doe&email=john@doe.com
	
A value for every field is not required, however, a value for either the *email* or *mobile* field must be provided.

For fields of type *Single choice* or *Multiple choice*, the value must be an id of the field option. Multiple options must be passed as an array.

	email=john@doe.com&interests[]=1&interests[]=2

Values for date fields must be provided in the format yyyy-mm-dd.


### Response

Returns the id of the newly created member.

Status: 201 Created
	
	{"id":"51a70b7cedf2886b17000000"}
	
### Error response

<b>List not found</b><br/>
Status 404 list not found

<b>Missing field</b><br/>
Status 400 bad request

<pre><code>{"error":  "Either email or mobile field must be filled"}}</code></pre>

<a name="edit"></a>
## Edit a member

Updates an existing member

	PUT /lists/:listid/members/:id
	
### Parameters

The same parameters as Create member applies.

Note that this method overrides all field values for the given member. This means you can't update a sigle fields value, and leave the rest of the values as is.

### Response

Status: 204 No Content

The method does not return anything on success.

### Error response
<b>List not found</b><br/>
Status 404 list not found<br/>

<b>Member not found</b><br/>
Status 404 not found

<b>Missing field</b><br/>
Status 400 bad request

<pre><code>{"error":  "Either email or mobile field must be filled"}}</code></pre>
<a name="delete"></a>
## Delete a member

Deletes a member.

	DELETE /lists/:listid/members/:id
	
### Parameters

The method takes no parameters.

### Response

Status: 204 No Content

The method does not return anything on success.

### Error response
<b>List not found not found</b><br/>
Status 404 list not found

<b>Member not found</b><br/>
Status 404 not found