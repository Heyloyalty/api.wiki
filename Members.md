* [Request types](#Types)
* [List members](#list)
* [Get a single member](#show)
* [Create a member](#create)
* [Edit a member](#edit)
* [Delete a member](#delete)
* [Delete multiple members on account](#delete_multiple)
* [Import members](#import)

<a name="Types"></a>
## Request types

Member requests takes 5 types: GET, POST, PUT, PATCH and DELETE.

Name         | Description                  
------------ | ----------------------------- 
GET          | will fetch a member
POST         | will create a member
PUT          | will update a member – any existing fields not defined will have its data deleted when using PUT
PATCH        | will update specified fields on a member and leave any unsent fields untouched
DELETE       | will delete a member




<a name="list"></a>
## List members

Lists the members of a list.

	GET /lists/:listid/members
	
### Parameters

Name         | Description                   | Default
------------ | ----------------------------- | -------
page         | The page set to recieve       | 1
perpage      | The number of members per page. Maximum perpage is 5.000 | 50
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
        "sex": {
            "required_in_shop": null,
            "visible_in_shop": 1,
            "order": null,
            "lock": "",
            "fallback": "",
            "type": "fixed",
            "format": "choice",
            "name": "sex",
            "label": "Sex",
            "options": {
                "1": "Male",
                "2": "Female"
            },
            "value": 2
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

Adds a new member to the list specified by an id.<br/>
NB: If you plan on using gender or country, please check out these notes: https://support.heyloyalty.com/hc/en-us/articles/115001593169-3-8-API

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
	
_NB: if your list has mail opt-in active (default setting on any new list), you will recieve the "201 Created" status, even though the member is pending opt-in. The member will not appear normally on the list in Heyloyalty, but you can search for it, using the search function._

### Error response

<b>List not found</b><br/>
Status 404 list not found

<b>Missing field</b><br/>
Status 400 bad request

<pre><code>{"error":  "Either email or mobile field must be filled"}}</code></pre>


_NB: Make sure to allow the API to respond, when creating members, otherwise you may accidentally create the same member, before the API can return on events._

_NB: If you use opt-in on your list and wish to skip the opt-in automation and create the member as an active member instead of a temporary member, you can use the parameter "skipOptIn" with the value "1". Sending a member, with this parameter will set the member as active and skip the temporary status and the automation set in place for opting in._

<a name="edit"></a>
## Edit a member

Updates an existing member. You can use either PUT or PATCH

**PUT**

	PUT /lists/:listid/members/:id
	
### Parameters

The same parameters as Create member applies.

Note that this method overrides all field values for the given member. This means you can't update a sigle fields value, and leave the rest of the values as is.

**PATCH**

	PATCH /lists/:listid/members/:id
	
### Parameters

The same parameters as Create member applies.

Note this method allows you to update one or several fields on a member, without affecting the others. Any fields not sent along in the PATCH CALL will not be updated.
This is useful, if you want to minimize the amount of data sent, when updating a member.

NOTE: If you have been using our smartupdate and it’s set to **ON**, you can continue using PUT as an update on existing lists, that only updates a single field and leaves the rest of them untouched.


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

<a name="delete_multiple"></a>
## Delete multiple instances of a member

Deletes a member on one or more lists.
**Note this function uses the v2 endpoint**

	DELETE loyalty/v2/lists/members/byfield

To delete members using this function, you need to add a raw json body.

**Example**


	{
		"field": "email",
		"value": "cst@heyloyalty.com,
		"lists": [1]
	}




* "field" can be either "email" og "mobile" 
* "value" is what you wish to search for and delete.
* "lists" is an optional array. If defined in the respons, you need to define each lists you wish to delete the member from. If "lists" is not defined (not send in your request) we will look at every list on your account.

### Response

Status: 200 

Responsbody:


	[
		{
			"list_id": 1,
			"member_id": "12345678-1234-1234-1234-123456787654",
		}
	]

### Note
Make sure, not to update unsubscribed members. This will change the information originally given by the subscriber. This is not adviced.
If the subscriber wishes to resubscribe, you should create a new member.

Sending a delete event to an already unsubscribe (deleted) member, will anonymize his data permanently.


<a name="import"></a>
## Import members

Import adds or updates members in bulk

	POST /lists/:listid/import

### Parameters

Name			| Description                   | Default
---------------	| ----------------------------- | -------
fields_selected	| Array of fields that import file contains, should correspond to list fields | Needs at least mobile or email
date_format		| Date format for all dates included in import file	| d-m-Y
skip_header_line | Whether or not the import file has a header line, meaning to skip the first line in import file | 1 or 0
trigger_autoresponder | Should autoresponders be triggered when importing members | 1 or 0
trigger_optin | Should the opt-in automation be triggered when importing members | 1 or 0
handle_existing | How to update imported members, if member already exists in list, update or ignore the specific member | update or ignore
empty_field | Should existing data be deleted if not included in importfile. Default is set to delete data | 1 or 0
duplicate_field | Which list field is recognized as duplicate | Can be any list field, normally email or mobile
sendErrorsTo | Which email to send import errors to | Any valid email
delimiter | Which character is used to separate columns | komma, semicolon, pipe or colon

Import file format is default CSV format, and can contain header or not.

### Example

Here we use standard list fields, and custom list fields, points and date_last_payment, example:

	firstname,lastname,email,mobile,points,date_last_payment
	john,doe,john@doe.com,12345678,227,2015-01-01
	jane,doe,jane@doe.com,87654321,880,2015-01-02

All parameters are sent as POST fields:

Name					| Example
-----------------------	| -------
fields_selected			| [firstname,lastname,mobile,points,date_last_payment]
date_format				| d-m-Y
skip_header_line		| 1
trigger_autoresponder	| 1
trigger_optin		| 1
handle_existing			| update
duplicate_field			| email
sendErrorsTo			| support@heyloyalty.com
delimiter                       | , ; | :

Full POST for fields would look like this:

	fields_selected[]=firstname&fields_selected[]=lastname&fields_selected[]=email&fields_selected[]=mobile&fields_selected[]=points&fields_selected[]=date_last_payment&date_format=Y-m-d&skip_header_line=1&trigger_autoresponder=1&trigger_optin=1&handle_existing=update&duplicate_field=email&sendErrorsTo=support@heyloyalty.com

Now the last thing is to add POST file as text/csv

NOTE: If you want your automations to trigger but skip the opt-in from certain imports, you need to define "trigger_autoresponder" as 1 and "trigger_optin" as 0. This will create the new members without asking them to opt-in.

### Response

	Statuscode 200 OK

### Error response

	Statuscode 500 Internal Server Error

Other import errors will be sent to sendErrorsTo parameter

**Countrycodes using bulk**
**Send    Value**
AF 	Afghanistan
AL 	Albania
DZ 	Algeria
AS 	American Samoa
AD 	Andorra
AO 	Angola
AI 	Anguilla
AQ 	Antarctica
AG 	Antigua and Barbuda
AR 	Argentina
AM 	Armenia
AW 	Aruba
AU 	Australia
AT 	Austria
AZ 	Azerbaijan
BS 	Bahamas
BH 	Bahrain
BD 	Bangladesh
BB 	Barbados
BY 	Belarus
BE 	Belgium
BZ 	Belize
BJ 	Benin
BM 	Bermuda
BT 	Bhutan
BO 	Bolivia
BA 	Bosnia and Herzegovina
BW 	Botswana
BR 	Brazil
IO 	British Indian Ocean Territory
VG 	British Virgin Islands
BN 	Brunei
BG 	Bulgaria
BF 	Burkina Faso
BI 	Burundi
KH 	Cambodia
CM 	Cameroon
CA 	Canada
CV 	Cape Verde
KY 	Cayman Islands
CF 	Central African Republic
TD 	Chad
CL 	Chile
CN 	China
CX 	Christmas Island
CC 	Cocos Islands
CO 	Colombia
KM 	Comoros
CK 	Cook Islands
CR 	Costa Rica
HR 	Croatia
CU 	Cuba
CW 	Curacao
CY 	Cyprus
CZ 	Czech Republic
CD 	Democratic Republic of the Congo
DK 	Denmark
DJ 	Djibouti
DM 	Dominica
DO 	Dominican Republic
TL 	East Timor
EC 	Ecuador
EG 	Egypt
SV 	El Salvador
GQ 	Equatorial Guinea
ER 	Eritrea
EE 	Estonia
ET 	Ethiopia
FK 	Falkland Islands
FO 	Faroe Islands
FJ 	Fiji
FI 	Finland
FR 	France
PF 	French Polynesia
GA 	Gabon
GM 	Gambia
GE 	Georgia
DE 	Germany
GH 	Ghana
GI 	Gibraltar
GR 	Greece
GL 	Greenland
GD 	Grenada
GU 	Guam
GT 	Guatemala
GG 	Guernsey
GN 	Guinea
GW 	Guinea-Bissau
GY 	Guyana
HT 	Haiti
HN 	Honduras
HK 	Hong Kong
HU 	Hungary
IS 	Iceland
IN 	India
ID 	Indonesia
IR 	Iran
IQ 	Iraq
IE 	Ireland
IM 	Isle of Man
IL 	Israel
IT 	Italy
CI 	Ivory Coast
JM 	Jamaica
JP 	Japan
JE 	Jersey
JO 	Jordan
KZ 	Kazakhstan
KE 	Kenya
KI 	Kiribati
XK 	Kosovo
KW 	Kuwait
KG 	Kyrgyzstan
LA 	Laos
LV 	Latvia
LB 	Lebanon
LS 	Lesotho
LR 	Liberia
LY 	Libya
LI 	Liechtenstein
LT 	Lithuania
LU 	Luxembourg
MO 	Macau
MK 	Macedonia
MG 	Madagascar
MW 	Malawi
MY 	Malaysia
MV 	Maldives
ML 	Mali
MT 	Malta
MH 	Marshall Islands
MR 	Mauritania
MU 	Mauritius
YT 	Mayotte
MX 	Mexico
FM 	Micronesia
MD 	Moldova
MC 	Monaco
MN 	Mongolia
ME 	Montenegro
MS 	Montserrat
MA 	Morocco
MZ 	Mozambique
MM 	Myanmar
NA 	Namibia
NR 	Nauru
NP 	Nepal
NL 	Netherlands
AN 	Netherlands Antilles
NC 	New Caledonia
NZ 	New Zealand
NI 	Nicaragua
NE 	Niger
NG 	Nigeria
NU 	Niue
KP 	North Korea
MP 	Northern Mariana Islands
NO 	Norway
OM 	Oman
PK 	Pakistan
PW 	Palau
PS 	Palestine
PA 	Panama
PG 	Papua New Guinea
PY 	Paraguay
PE 	Peru
PH 	Philippines
PN 	Pitcairn
PL 	Poland
PT 	Portugal
PR 	Puerto Rico
QA 	Qatar
CG 	Republic of the Congo
RE 	Reunion
RO 	Romania
RU 	Russia
RW 	Rwanda
BL 	Saint Barthelemy
SH 	Saint Helena
KN 	Saint Kitts and Nevis
LC 	Saint Lucia
MF 	Saint Martin
PM 	Saint Pierre and Miquelon
VC 	Saint Vincent and the Grenadines
WS 	Samoa
SM 	San Marino
ST 	Sao Tome and Principe
SA 	Saudi Arabia
SN 	Senegal
RS 	Serbia
SC 	Seychelles
SL 	Sierra Leone
SG 	Singapore
SX 	Sint Maarten
SK 	Slovakia
SI 	Slovenia
SB 	Solomon Islands
SO 	Somalia
ZA 	South Africa
KR 	South Korea
SS 	South Sudan
ES 	Spain
LK 	Sri Lanka
SD 	Sudan
SR 	Suriname
SJ 	Svalbard and Jan Mayen
SZ 	Swaziland
SE 	Sweden
CH 	Switzerland
SY 	Syria
TW 	Taiwan
TJ 	Tajikistan
TZ 	Tanzania
TH 	Thailand
TG 	Togo
TK 	Tokelau
TO 	Tonga
TT 	Trinidad and Tobago
TN 	Tunisia
TR 	Turkey
TM 	Turkmenistan
TC 	Turks and Caicos Islands
TV 	Tuvalu
VI 	U.S. Virgin Islands
UG 	Uganda
UA 	Ukraine
AE 	United Arab Emirates
GB 	United Kingdom
US 	United States
UY 	Uruguay
UZ 	Uzbekistan
VU 	Vanuatu
VA 	Vatican
VE 	Venezuela
VN 	Vietnam
WF 	Wallis and Futuna
EH 	Western Sahara
YE 	Yemen
ZM 	Zambia
ZW 	Zimbabwe

