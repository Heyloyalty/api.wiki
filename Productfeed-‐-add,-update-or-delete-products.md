**Still in development!!**
Since this is still in development, functions and options, might update

If prefered, you can add, delete or update products directly via our API. 
After setting up a productfeed, you can use a GET request to get the fields for your specific productfeed. 

	GET /integrations/productfeed-mapping/{id}

The productfeed has the following endpoints:

	POST /loyalty/v1/products/{productFeedId}

The POST function will create (or update) a product. if one already exists, the productId will be used as a unique identifier.

It takes a json-object:

Post: 
	[
	    {
	        "productId": "Traebriketter",
	        "salePrice": "1500.00 DKK"
	    },
	    {
	        "productId": "8 mm Samba",
	        "salePrice": "1800.00 DKK"
	    }
	]

Add any field, already created on the productfeed mapping, relevant for the product. 

**Example**

[{
"productId": "17714",
"Productname": "Ophold p\u00e5 Hotel Norden",
"Productpageurl": "https:\/\/dealhunter.dk\/deals\/ophold-pa-hotel-norden-17714",
"Productpictureurl": "https:\/\/dealhunter-productiondk.s3.amazonaws.com\/uploads\/Zc4p0A1iGueNYQRa_293x196.jpg",
"Pictureheight": 293,
"Picturewidth": 196,
"Categoryid": "1",
"Categoryname": "Ophold & Rejser",
"Brand": "Hotel Norden",
"Description": "<p>Inviter \u00e9n du holder af med p\u00e5 en 3-dages miniferie p\u00e5 Hotel Norden. I f\u00e5r et&nbsp;flot dobbeltv\u00e6relse, 2-retters menu\/buffet hver aften, morgenbuffet hver morgen samt adgang til indend\u00f8rs pool.<\/p>",
"Price": "1198",
"Retailprice": "2800",
"Discount": "57",
"PlusPrice": "1098",
"Instock": true
}]


If you need to remove a product, you can do so, by utilizing DELETE

	DELETE /loyalty/v1/products/{productFeedId}

DELETE takes a json-object, containing a single productId. In the below example, two products will be deleted from the productfeed:

[
   "Traebriketters",
   "8 mm Sambas"
]
