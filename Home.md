# OpenEDU

The OpenEDU project allows you to do statistical queries on the National Pupils Database - provided by the British Department of Education - using [statistical facets of elasticsearch](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-facets-statistical-facet.html).<br>
For data privacy reasons, no row level results will be returned. <br>
Only statistical queries are allowed.<br>
Queries must select more than 10 rows else you there will be no output displayed. This is to preserve privacy.<br>

Example-query:<br>
```
{
  "query": 
    {"match_all": {}},

  "facets": {
    "stats": {
      "statistical": 
        {"field": "KS4_PASS_AC_AAT"}
    }
  }
}
```

The equivalent for this on openedu is:<br>
[https://openedu.tesobe.co.uk/v0.1/stats?query=**{"match_all":{}}**&stats=**{"field":"KS4_PASS_AC_AAT"}**](https://openedu.tesobe.co.uk/v0.1/stats?query={"match_all":{}}&stats={"field":"KS4_PASS_AC_AAT"})<br>
These parameters can be changed accordingly to the grammatical rules of elasticsearch.

To give an overview of the fields in this database <br>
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
Examples:<br>
To take all the students, that have achieved level 2 at the a national curriculum for life and living processes in key stage 1, and then do a statistical query over the math point score in keystage 2, the query would look like this:<br>
[https://openedu.tesobe.co.uk/v0.1/stats?query={"match":{"KS1_SCILIFPROT":2}}&stats={"field":"KS2_MATPOINTS"}]
(https://openedu.tesobe.co.uk/v0.1/stats?query={"match":{"KS1_SCILIFPROT":2}}&stats={"field":"KS2_MATPOINTS"})
<br><br>
Searching for the denormalized fields, added for better readability, gives back the same results:<br>
[https://openedu.tesobe.co.uk/v0.1/stats?query={"match":{"**KS1_SCILIFPROT_$\_DENORM**":"Achieved Level 2"}}&stats={"field":"KS2_MATPOINTS"}]
(https://openedu.tesobe.co.uk/v0.1/stats?query={"match":{"KS1_SCILIFPROT_$_DENORM":"Achieved Level 2"}}&stats={"field":"KS2\_MATPOINTS"})
<br>
That is, for a field X that is populated with a coded value e.g. "E" we have added a field X_$_DENORM which contains the denormalised value "Excellent".
<br>
The denormalized values can be found in the CodeTable of the structure query.<br>
<br>
Note:<br>
You can not use the denormalized fields in the stats-parameter, as those will always contain strings, and statistical facets can only be done for number fields.<br>
Using a non-existing field in the query-parameter will lead to 0 results.<br>
Using a non-existing field in the stats-parameter will lead to a "No mapping found" error message by elasticsearch.<br>