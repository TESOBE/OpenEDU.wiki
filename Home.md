# Index

* [Introduction](#introduction)
* [Developer Key](#dev-key)
* [How to do queries](#how-to)

<span id="introduction"></span>
# Introduction

OpenEDU allows you to make statistical queries on the National Pupils Database - provided by the British Department of Education - using [statistical facets of elasticsearch](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-facets-statistical-facet.html).  
For data privacy reasons, no row level results will be returned.  
Only statistical queries are allowed.  
Queries must select more than 10 rows. If your queries select less than 10 rows, now results will be returned. This is to preserve privacy.

<span id="dev-key"></span>
# Developer Key

1. **Create an account**:
First go to the [sign up page](https://openedu.tesobe.co.uk/user_mgt/sign_up) to create an account. You will receive an email with a link to confirm
your account.

2. **Get the you key**:
Once your account confirmed you should to the [api key page](https://openedu.tesobe.co.uk/my-api-key) to see your key.  
Note: The key needs to be created manually by the admin, so you may found an error message.

3. **Add the key in the header**:
For the following HTTP request examples you need to set the Authorization header with the value "Developer-key KEY".  
Example: **Authorization: Developer-key 1af538baa9045a84c0e889f672baf83ff24"**

<span id="how-to"></span>
# How to do queries:
_For nicer viewing of the JSON markup in a browser, you may like to use a JSON viewer such as JSONView for [Firefox](https://addons.mozilla.org/en-US/firefox/addon/jsonview/)._

_Terms:_
* An elastic search type (ES_TYPE) is a bit like a table. It contains fields that may be searched. 

#### Example-query in elasticsearch notation:


    {
        "query": {
            "match_all": {}
        },
        "facets": {
            "stats": {
                "statistical": {
                  "field": "KS4_ENGLISHBONUS"
                }
          }
        }
    }


This query is getting the statistical results (count, minimum, maximum, mean, sum of squares, variance and standard deviation) over the KS4 English bonuses of all pupils in the database.

The equivalent for this on OpenEDU is:  

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/stats?query=**{"match_all":{}}**&stats=**{"field":"KS4_ENGLISHBONUS"}](https://openedu.tesobe.co.uk/v0.1/stats?query=**{"match_all":{}}&stats={"field":"KS4_ENGLISHBONUS"})

These parameters can be changed according to the grammatical rules of Elastic Search.

#### Query examples:

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/stats?query={"match":{"KS4_PASS2SCIAAG":1}}&stats={"field":"KS4_B8VAPRED"}](https://openedu.tesobe.co.uk/v0.1/stats?query={"match":{"KS4_PASS2SCIAAG":1}}&stats={"field":"KS4_B8VAPRED"})

Searching for the denormalized fields, added for better readability, gives back the same results:

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/stats?query={"match":{"**KS4_PASS2SCIAAG_$\_DENORM**":"Yes"}}&stats={"field":"KS4_B8VAPRED"}](https://openedu.tesobe.co.uk/v0.1/stats?query={"match":{"KS4_PASS2SCIAAG_$_DENORM":"Yes"}}&stats={"field":"KS4_B8VAPRED"})

That is, for a field X that is populated with a coded value e.g. "E" we have added a field X_$\_DENORM which contains the denormalised value "Excellent".

The denormalized values can be found in the CodeTable of the structure query.

#### Helpful queries:
On our index we have different ES types. When you do queries, you can either query over the entire index, or just over all the data in one elasticsearch type.

Here are the elastic search types (ES_TYPE_NAME) currently available:

* KS1_2013_Census
* KS2CandInd_2013_KS1_Census
* KS3TA_2013_KS2_KS1_Census
* KS4CandInd_2013_KS3_KS2_KS1_Census
* KS5CandInd_2013_KS4_KS3_KS2_KS1_Census

For an up to date list, you can do the following API call:

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/esTypes](https://openedu.tesobe.co.uk/v0.1/esTypes)

#### Fields of the entire index

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/**mappings**](https://openedu.tesobe.co.uk/v0.1/mappings)

#### Fields for the entire index in a specific ES TYPE

For the fields of a specific dataset/elasticsearch type, specify the name of the elasticsearch type you want to query.

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/**mappings/ES_TYPE_NAME**](https://openedu.tesobe.co.uk/v0.1/mappings/ES_TYPE_NAME)

#### Numeric Fields

Statistical facets can only be made upon numeric fields.
This API call will give you an overview over the numeric fields (i.e. integers and doubles), with the name of the elasticsearch type for which you want to get the mapping.

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/mappings/ES_TYPE/**numeric**](https://openedu.tesobe.co.uk/v0.1/mappings/ES_TYPE/numeric)


#### Statistical Queries
The statistical queries can be done only on certain elasticsearch types. Example:  
Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/stats?**esType=KS4CandInd_2013_KS3_KS2_KS1_Census**&query={"match_all":{}}&stats={"field":"KS4_ENGLISHBONUS"}](https://openedu.tesobe.co.uk/v0.1/stats?esType=KS4CandInd_2013_KS3_KS2_KS1_Census&query={"match_all":{}}&stats={"field":"KS4_ENGLISHBONUS"})

Note that both, fields used in the query parameter and fields used in the stats parameter, have to be in this elasticsearch type.  
If the field used in the stats parameter is not part of the searched type, this will lead to a "No mapping found for field [...]" error.  
If the field used in the query parameter is not part of the searched type, the query will give back 0 results.

#### Fields details:
To give detail information of the fields in this database.  

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/structure](https://openedu.tesobe.co.uk/v0.1/structure)

will give back the structure of all the fields.  
The NPDAlias references the field name for the queries.


    [
        {
            "Values":"As for GA_BIOLOGY",
            "NPDAlias":"KS5_GA_LATIN",
            "Description":"Grade achieved at GCE A Level Latin.",
            "CodeTable":{
            
            },
            "FormerName":"",
            "UUID":"6e1ba285-0fbf-463d-b7a6-8b30b6fb28b9",
            "Tier4":"Y",
            "Tier3":"n/a",
            "OldAlias":"ga_lat",
            "Tier2":"Y",
            "Tier1":"Y",
            "YearsPopulated":"2001/02 -",
            "FieldReference":"GA_LATIN"
        },
        {
        ...
    ]
