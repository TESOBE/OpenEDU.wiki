# OpenEDU

OpenEDU allows you to make statistical queries on the National Pupils Database - provided by the British Department of Education - using [statistical facets of elasticsearch](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-facets-statistical-facet.html).<br>
For data privacy reasons, no row level results will be returned. <br>
Only statistical queries are allowed.<br>
Queries must select more than 10 rows. If your queries select less than 10 rows, now results will be returned. This is to preserve privacy.<br><br>

# How to use it

_For nicer viewing of the JSON markup in a browser, you may like to use a JSON viewer such as JSONView for Firefox._

_Terms:_
* An elastic search type (ES_TYPE) is a bit like a table. It contains fields that may be searched. 

Example-query in elasticsearch notation:<br>
```
{
  "query": 
    {"match_all": {}},

  "facets": {
    "stats": {
      "statistical": 
        {"field": "KS4_ENGLISHBONUS"}
    }
  }
}
```

This query is getting the statisical results (count, minumum, maximum, mean, sum of squares, variance and standard deviation) over the KS4 english bonuses of all pupils in the database.
The equivalent for this on openedu is:<br>
[https://openedu.tesobe.co.uk/v0.1/stats?query=**{"match_all":{}}**&stats=**{"field":"KS4_ENGLISHBONUS"}**]
(https://openedu.tesobe.co.uk/v0.1/stats?query={"match_all":{}}&stats={"field":"KS4_ENGLISHBONUS"})<br>

These parameters can be changed according to the grammatical rules of elasticsearch.


Examples:<br>
[https://openedu.tesobe.co.uk/v0.1/stats?query={"match":{"KS4_PASS2SCIAAG":1}}&stats={"field":"KS4_B8VAPRED"}]
(https://openedu.tesobe.co.uk/v0.1/stats?query={"match":{"KS4_PASS2SCIAAG":1}}&stats={"field":"KS4_B8VAPRED"})
<br><br>
Searching for the denormalized fields, added for better readability, gives back the same results:<br>
[https://openedu.tesobe.co.uk/v0.1/stats?query={"match":{"**KS4_PASS2SCIAAG_$\_DENORM**":"Yes"}}&stats={"field":"KS4_B8VAPRED"}]
(https://openedu.tesobe.co.uk/v0.1/stats?query={"match":{"KS4_PASS2SCIAAG_$_DENORM":"Yes"}}&stats={"field":"KS4_B8VAPRED"})
<br>
That is, for a field X that is populated with a coded value e.g. "E" we have added a field X_$\_DENORM which contains the denormalised value "Excellent".
<br>
The denormalized values can be found in the CodeTable of the structure query.
<br>
<br>
Helpful queries:<br>
On our index we have different ES types. When you do queries, you can either query over the entire index, or just over all the data in one elasticsearch type.

Here are the elastic search types (ES_TYPE_NAME) currently available:
* KS1_2013_Census
* KS2CandInd_2013_KS1_Census
* KS3TA_2013_KS2_KS1_Census
* KS4CandInd_2013_KS3_KS2_KS1_Census
* KS5CandInd_2013_KS4_KS3_KS2_KS1_Census

For an up to date list, you can use the following API call:<br>
_(**coming soon**)_<br>
https://openedu.tesobe.co.uk/v0.1/esTypes

To get the fields available in each ES_TYPE_NAME you can use the following API call:<br>
[https://openedu.tesobe.co.uk/v0.1/**mappings**]
(https://openedu.tesobe.co.uk/v0.1/mappings)
(for all the fields in the entire index)<br>
[https://openedu.tesobe.co.uk/v0.1/**mappings/ES_TYPE_NAME**]
(https://openedu.tesobe.co.uk/v0.1/mappings/ES_TYPE_NAME)
(for the fields of a specific dataset/elasticsearch type, specify the name of the elasticsearch type you want to query)<br>
<br>
Statistical facets can only be made upon numeric fields. This API call will give you an overview over the numeric fields (i.e. integers and doubles):<br>
_(**coming soon**)_<br>
[https://openedu.tesobe.co.uk/v0.1/mappings/ES_TYPE/**numeric**]
(https://openedu.tesobe.co.uk/v0.1/mappings/ES_TYPE/numeric)
(with the name of the elasticsearch type for which you want to get the mapping)<br>
<br>

Also the statistical queries can be done only on certain elasticsearch types. <br>
[https://openedu.tesobe.co.uk/v0.1/stats?**dataset=KS4CandInd_2013_KS3_KS2_KS1_Census**&query={"match_all":{}}&stats={"field":"KS4_ENGLISHBONUS"}]
(https://openedu.tesobe.co.uk/v0.1/stats?dataset=KS4CandInd_2013_KS3_KS2_KS1_Census&query={"match_all":{}}&stats={"field":"KS4_ENGLISHBONUS"})<br>
<br>
Note that both, fields used in the query parameter and fields used in the stats parameter, have to be in this elasticsearch type.<br>
If the field used in the stats parameter is not part of the searched type, this will lead to a "No mapping found for field [...]" error.<br>
If the field used in the query parameter is not part of the searched type, the query will give back 0 results.<br>
<br>

To give detail information of the fields in this database <br>
[https://openedu.tesobe.co.uk/v0.1/**structure**](https://openedu.tesobe.co.uk/v0.1/structure)<br>
will give back the structure of all the fields.<br>
The NPDAlias references the field name for the queries.

```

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

```
<br>