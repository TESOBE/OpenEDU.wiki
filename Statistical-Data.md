* [Introduction](#introduction)
* [Terms and Conditions](#terms)
* [Developer Key](#dev-key)
* [How to do queries](#how-to)
* [Examples](#examples)

<span id="introduction"></span>
# Introduction

OpenEDU allows you to make statistical queries on the National Pupils Database - provided by the British Department of Education - using [statistical facets of elasticsearch](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-facets-statistical-facet.html).  
For data privacy reasons, no row level results will be returned.  
Only statistical queries are allowed.  
Queries must select more than 10 rows. If your queries select less than 10 rows, now results will be returned. This is to preserve privacy.


<span id="terms"></span>
# Terms and Conditions of using this API

1) You may *only* use the API to make statistical queries of the data. That is, no record level data about any one student should be returned by the API to your http client. If this does happen, you MUST *delete the data* and inform us (contact AT tesobe DOT com) immediately and privately as this would constitute a bug and a breach of privacy. 

2) You must not share API keys.

Any usage of the API will be taken as acceptance of these clauses.

Thanks! 

<span id="dev-key"></span>
# Developer Key

1. **Create an account**:
First go to the [sign up page](https://openedu.tesobe.co.uk/user_mgt/sign_up) to create an account. You will receive an email with a link to confirm your account.

2. **Get your key**:
Once your account is confirmed you should go to the [api key page](https://openedu.tesobe.co.uk/my-api-key) to view your key.
  
Note: The key needs to be created manually by us, so contact us if it is not available for you.

3. **Add the key in the header**:
For the following HTTP request examples you need to set the Authorization header with the value "Developer-key KEY".  
Example: **Authorization: Developer-key 1af538baa2345a84c0e123f672baf83ff24**

<span id="how-to"></span>
# How to make queries:
_For nicer viewing of the JSON markup in a browser, you may like to use a JSON viewer such as [JSONView for Firefox](https://addons.mozilla.org/en-US/firefox/addon/jsonview/)._
_Or, use a REST client such as Postman for chrome or RESTClient for Firefox_

_Terms:_
* An elastic search type (ES_TYPE) is a bit like a table. It contains fields that may be searched.  
In order to make a query, the ES_TYPE has to be specified, and all field used in the query must be part of this type.

# Searchable Types

The types (aka datasets) that contain the data you can query are

* ks1 - Key stage 1 and census data
* ks2 - Key stage 2 and some previous data from key stage 1 and census data   
* ks3 - Key stage 3 and some previous data from key stage 1,2 and census data  
* ks4_cand_ind_2013_ks3_ks2_ks1_census- Key stage 4 and some previous data from key stage 1,2,3 and census data  
* ks5_cand_ind_2013_ks4_ks3_ks2_ks1_census- Key stage 5 and some previous data from key stage 1,2,3,4 and census data  

Apologies for the inconsistency. We had some issues loading the data and that is the current state.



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
URL: [https://openedu.tesobe.co.uk/v0.1/ks4_cand_ind_2013_ks3_ks2_ks1_census/search?query=**{"match_all":{}}**&stats=**{"field":"KS4_ENGLISHBONUS"}**](https://openedu.tesobe.co.uk/v0.1/ks4_cand_ind_2013_ks3_ks2_ks1_census/search?query={"match_all":{}}&stats={"field":"KS4_ENGLISHBONUS"})

These parameters can be changed according to the grammatical rules of Elastic Search.  
Note that all the fields are analyzed, therefore it is not possible to use the term filters or term queries.  


#### Query examples:

#### 1

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/ks4_cand_ind_2013_ks3_ks2_ks1_census/search?query={"match":{"KS4_PASS2SCIAAG":1}}&stats={"field":"KS4_B8VAPRED"}](https://openedu.tesobe.co.uk/v0.1/ks4_cand_ind_2013_ks3_ks2_ks1_census/search?query={"match":{"KS4_PASS2SCIAAG":1}}&stats={"field":"KS4_B8VAPRED"})


#### 2

Searching for the denormalized fields, added for better readability, gives back the same results:

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/ks4_cand_ind_2013_ks3_ks2_ks1_census/search?query={"match":{"**KS4_PASS2SCIAAG_$\_DENORM**":"Yes"}}&stats={"field":"KS4_B8VAPRED"}](https://openedu.tesobe.co.uk/v0.1/ks4_cand_ind_2013_ks3_ks2_ks1_census/search?query={"match":{"KS4_PASS2SCIAAG_$_DENORM":"Yes"}}&stats={"field":"KS4_B8VAPRED"})

That is, for a field X that is populated with a coded value e.g. "E" we have added a field X_$\_DENORM which contains the denormalised value "Excellent".

The denormalized values can be found in the CodeTable of the structure query.

#### 3

To find the count of all those who got grade 1 in key stage 1 maths use this:

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY
 
URL: https://openedu.tesobe.co.uk/v0.1/ks1/search?query={"match":{"KS1_MATHS":"1"}}&stats={"field":"KS1_LEVLMAT"}

Note that KS1_MATHS contains a grade e.g. 1 but also "A" for Absent therefore we have to use any numeric field (KS1_LEVLMAT in this case) for the stats part.

Returns:

{
_type: "statistical"
count: 41276
total: 41276
min: 1
max: 1
mean: 1
sum_of_squares: 41276
variance: 0
std_deviation: 0
} 


#### 4

To find the count of all those who got grade 1 in key stage 1 maths of the School Year 2012/2013, you can use a [bool query](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/query-dsl-bool-query.html):

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY
 
URL: https://openedu.tesobe.co.uk/v0.1/ks1/search?query={"bool":{"must":[{"match":{"KS1_ACADYR":"2012/2013"}},{"match":{"KS1_MATHS":"1"}}]}}&stats={"field":"KS1_LEVLMAT"}



Returns:

{
_type: "statistical"
count: 41276
total: 41276
min: 1
max: 1
mean: 1
sum_of_squares: 41276
variance: 0
std_deviation: 0
}  


#### 5

The same query as Example 4, using an [and filter](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/query-dsl-and-filter.html):

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY
 
URL: https://openedu.tesobe.co.uk/v0.1/ks1/search?query={"filtered":{"query":{"match_all":{}},"filter":{"and":[{"query":{"match":{"KS1_ACADYR":"2012/2013"}}},{"query":{"match":{"KS1_MATHS":"1"}}}]}}}&stats={"field":"KS1_LEVLMAT"}



Returns:

{
_type: "statistical"
count: 41276
total: 41276
min: 1
max: 1
mean: 1
sum_of_squares: 41276
variance: 0
std_deviation: 0
}


#### Helpful queries:

For an up to date list of the elastic search types (ES_TYPE) available, you can do the following API call:

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/esTypes](https://openedu.tesobe.co.uk/v0.1/esTypes)


#### Fields in a specific ES TYPE

For getting the mapping - i.e. the data types (string, integer, double) - of the fields of a specific dataset/elasticsearch type, specify the name of the elasticsearch type in the mapping query.

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/ES_TYPE/**mapping**](https://openedu.tesobe.co.uk/v0.1/ES_TYPE/mappings)

#### Numeric Fields

Statistical facets can only be made upon numeric fields.
This API call will give you an overview over the numeric fields (i.e. integers and doubles), with the name of the elasticsearch type for which you want to get the mapping.

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/ES_TYPE/mapping/**numeric**](https://openedu.tesobe.co.uk/v0.1/ES_TYPE/mapping/numeric)


Note that both, fields used in the query parameter and fields used in the stats parameter, have to be in this elasticsearch type.  
If the field used in the stats parameter is not part of the searched type, this will lead to a "No mapping found for field [...]" error.  
If the field used in the query parameter is not part of the searched type, the query will give back 0 results.

#### Fields details:
Want to know what all the field names mean?

To get a list of fields in the database, field descriptions and types use the following "meta" API call:  

Verb: GET  
Header:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Content-Type: application/json  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Authorization: Developer-key YOUR-API-KEY  
URL: [https://openedu.tesobe.co.uk/v0.1/structure](https://openedu.tesobe.co.uk/v0.1/structure)

will give back the structure of all the fields. 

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

The NPDAlias is the field name used for the queries.

Where possible, the CodeTable gives a mapping of codes and human meanings e.g. "A" : "Absent"

On a related note, where possible, denomalised fields have been added to the indexes so you can make more human readable queries e.g. if KS5_GA_LATIN = "A" then you could also search for KS5_GA_LATIN_$_DENORM = "Absent" (see above for a denorm example)


# Examples

## Python with the requests library

```
import requests

url = 'https://openedu.tesobe.co.uk/v0.1/esTypes'
api_key = "<API_KEY>"

r = requests.get(url, headers={"Authorization": "Developer-key {}".format(api_key)})

print r.status_code
print r.content
```

