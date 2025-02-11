API test cases.

Preconditions for all API endpoints: 

__> The API is up and running.__
__> The id's for the endpoints are valid.__
__> The API returns a response within a reasonable time frame.__

PUT requests:

* /api/classifiers/productGroups/{id}
* /api/classifiers/priceIntervals/{id}
* /api/classifiers/colors/{id}
* /api/classifiers/brands/{id}

POST requests:
* /api/classifiers/productGroups
* /api/classifiers/priceIntervals
* /api/classifiers/colors
* /api/classifiers/brands

DELETE requests:

* /api/classifiers/productGroups/{id}
* /api/classifiers/priceIntervals/{id}
* /api/classifiers/colors/{id}
* /api/classifiers/brands/{id}

GET requests:

*** /api/classifiers**

Typical error scenarios:

* Unauthorized Request:
Status Code: 401 Unauthorized
Response: {"error": "Authentication required"}
* Service Unavailable:
Status Code: 503 Service Unavailable
Response: {"error": "Service is currently unavailable"}
* Invalid ID:
Status Code: 404 Not Found
Response: {"error": "Classifier not found"}



<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Klaudija/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Klaudija/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:186;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


  | Test case | Endpoint | Expected result | Status code
-- | -- | -- | -- | --
get | Fetch all products | /api/classifiers | {       "productGroups": [         "string"       ],       "brands": [         "string"       ],       "colors": [         "string"       ],       "priceIntervals": [         "string"       ],       "stockOptions": [         "string"       ]     } | 200
get | Fetch a product with   an invalid/non-existent ID | /api/classifiers/{id} | Nothing | 404
post | Create a new   classifier | /api/classifiers/ | {       "productGroups": [         "string"       ],       "brands": [         "string"       ],       "colors": [         "string"       ],       "priceIntervals": [         "string"       ],       "stockOptions": [         "string"       ]     } | 200
post | Create a new   classifier with missing fields | /api/classifiers/ | Nothing | 400
put | Update existing   classifier | /api/classifiers/{id} | {       "productGroups": [         "string"       ],       "brands": [         "string"       ],       "colors": [         "string"       ],       "priceIntervals": [         "string"       ],       "stockOptions": [         "string"       ]     } | 200
  | Update existing   classifier with invalid fields | /api/classifiers/{id} | Nothing | 400
delete | Delete classifier   with invalid id | /api/classifiers/{id} | Nothing | 404

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Klaudija/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Klaudija/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:186;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


get | Fetch all price   intervals | /api/classifiers/priceIntervals/{id} | {       "id": 0,       "name":   "string",       "minPrice": 0,       "maxPrice": 0     } | 200
-- | -- | -- | -- | --
get | Fetch a price   interval with an invalid/non-existent ID | /api/classifiers/priceIntervals/{id} | Nothing | 404
post | Create a new price   interval | /api/classifiers/priceIntervals/{id} | {       "id": 0,       "name":   "string",       "minPrice": 0,       "maxPrice": 0     } | 200
post | Create a new price   interval with missing field | /api/classifiers/priceIntervals/{id} | Nothing | 400
post | Create a new price   interval with invalid prices | /api/classifiers/priceIntervals/{id} | Nothing | 400
put | Update existing price   interval | /api/classifiers/priceIntervals/{id} | {       "id": 0,       "name":   "string",       "minPrice": 0,       "maxPrice": 0     } | 200
  | Update existing price   interval with invalid fields | /api/classifiers/priceIntervals/{id} | Nothing | 400
delete | Delete price interval   with invalid id | /api/classifiers/priceIntervals/{id} | Nothing | 404
  | Delete price interval   with valid id | /api/classifiers/priceIntervals/{id} | Resource should be   deleted | 204
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Klaudija/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Klaudija/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:186;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


get | Fetch all   colors | /api/classifiers/colors/{id} | {       "id": 0,       "name":   "string"     } | 200
-- | -- | -- | -- | --
get | Fetch a color with an   invalid/non-existent ID | /api/classifiers/colors/{id} | Nothing | 404
post | Create a new color | /api/classifiers/colors/{id} | {       "id": 0,       "name":   "string"     } | 200
post | Create a new color   with missing field | /api/classifiers/colors/{id} | Nothing | 400
post | Create a new color   with invalid prices | /api/classifiers/colors/{id} | Nothing | 400
put | Update existing color | /api/classifiers/colors/{id} | {       "id": 0,       "name":   "string"     } | 200
  | Update existing   colorl with invalid fields | /api/classifiers/colors/{id} | Nothing | 400
delete | Delete color with   invalid id | /api/classifiers/colors/{id} | Nothing | 404
  | Delete color with   valid id | /api/classifiers/colors/{id} | Resource should be   deleted | 204



<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Klaudija/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Klaudija/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:186;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


get | Fetch all   brands | /api/classifiers/brands/{id} | {       "id": 0,       "name":   "string"     } | 200
-- | -- | -- | -- | --
  | Fetch a brand with an   invalid/non-existent ID | /api/classifiers/brands/{id} | Nothing | 404
post | Create a new brand | /api/classifiers/brands/{id} | {       "id": 0,       "name":   "string"     } | 200
  | Create a new brand   with missing field | /api/classifiers/brands/{id} | Nothing | 400
  | Create a new brand   with invalid prices | /api/classifiers/brands/{id} | Nothing | 400
put | Update existing brand | /api/classifiers/brands/{id} | {       "id": 0,       "name":   "string"     } | 200
  | Update existing brand   with invalid fields | /api/classifiers/brands/{id} | Nothing | 400
delete | Delete brand with   invalid id | /api/classifiers/brands/{id} | Nothing | 404
  | Delete brand with   valid id | /api/classifiers/brands/{id} | Resource should be   deleted | 204



</body>

</html>



</body>

</html>




[api test cases.xlsx](https://github.com/user-attachments/files/18752466/api.test.cases.xlsx)




