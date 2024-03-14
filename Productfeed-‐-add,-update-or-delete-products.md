**Still in development!!**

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




If you need to remove 

	DELETE /loyalty/v1/products/{productFeedId}

The DELETE endpoint will delede