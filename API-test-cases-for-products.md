API test cases.

Preconditions for all API endpoints: 

> The API is up and running.
> The id's for the endpoints are valid.
> The API returns a response within a reasonable time frame.

PUT requests:

* /api/classifiers/productGroups/{id}
* /api/classifiers/priceIntervals/{id}
* /api/classifiers/colors/{id}
* /api/classifiers/brands/{id}

DELETE requests:

* /api/classifiers/productGroups/{id}
* /api/classifiers/priceIntervals/{id}
* /api/classifiers/colors/{id}
* /api/classifiers/brands/{id}

GET requests:

* /api/classifiers
* /api/shop/products

* Unauthorized Request:
* Status Code: 401 Unauthorized
* Response: {"error": "Authentication required"}
* Service Unavailable:
* Status Code: 503 Service Unavailable
* Response: {"error": "Service is currently unavailable"}

* /api/shop/products/{id}

Error scenarios:

* Invalid ID:
* Status Code: 404 Not Found
* Response: {"error": "Classifier not found"}
* Unauthorized Request:
* Status Code: 401 Unauthorized
* Response: {"error": "Authentication required"}






POST requests:
* /api/classifiers/productGroups
* /api/classifiers/priceIntervals
* /api/classifiers/colors
* /api/classifiers/brands