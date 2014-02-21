# OpenEDU

The OpenEDU project allows you to do statistical queries on the National Pupils Database - provided by the British Department of Education - using [statistical facets of elasticsearch](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-facets-statistical-facet.html).<br>
For data privacy reasons, no row level results will be returned. <br>
Only statistical queries are allowed.<br>
Queries must select more than 10 rows else you will receive 204 No content found. This is to preserve privacy.<br>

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
v0.1/stats?query={"match_all":{}}&stats={"field":"KS4_PASS_AC_AAT"}
The equivalent for this on openedu is:<br>
[https://openedu.tesobe.co.uk/v0.1/stats?query=**{"match_all":{}}**&stats=**{"field":"KS4_PASS_AC_AAT"}**](https://openedu.tesobe.co.uk/v0.1/stats?query={"match_all":{}}&stats={"field":"KS4_PASS_AC_AAT"})<br>
These parameters can be changed accordingly to the grammatical rules of elasticsearch.

To give an overview of the fields in this database <br>
[https://openedu.tesobe.co.uk/v0.1/**structure**](https://openedu.tesobe.co.uk/v0.1/structure)<br>
will give back the structure of all the fields.<br>
The NPDAlias references the field name for the queries.

```

["_source":{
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
},"_source":{
...

```