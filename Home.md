# OpenEDU

The OpenEDU project allows you to do statistical queries on the National Pupils Database provided by the British Department of Education by using [statistical facets of elasticsearch](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-facets-statistical-facet.html)
For data security reasons no specific results but only statistical data will be returned.

Example-query:
The elastisearch-equivalent herefore is:
`{`
  `"query": `
    `**{"match_all": {}}**,`

  `"facets": {`
    `"stats": {`
      `"statistical": `
      `** {"field": "KS4_PASS_AC_AAT"}**`
     
    `}`
  `}`
`}`

The equivalent for this on openedu is:
[https://openedu.tesobe.co.uk/stats?query=**{"match_all":{}}**&stats=**{"field":"KS4_PASS_AC_AAT"}**](https://openedu.tesobe.co.uk/stats?query={"match_all":{}}&stats={"field":"KS4_PASS_AC_AAT"})
The parameters can be changed accordingly to the grammatical rules of elasticsearch.

[https://openedu.tesobe.co.uk/structure](https://openedu.tesobe.co.uk/structure)
will give back the structure of all the fields in the database upon which you can do queries.# OpenEDU

The OpenEDU project allows you to do statistical queries on the National Pupils Database provided by the DFE by using [statistical facets of elasticsearch](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-facets-statistical-facet.html)
For data security reasons no specific results but only statistical data will be returned.

Example-query:
The elastisearch-equivalent herefore is:
{
  "query": 
    **{"match_all": {}}**,

  "facets": {
    "stats": {
      "statistical": 
      ** {"field": "KS4_PASS_AC_AAT"}**
     
    }
  }
}

The equivalent for this on openedu is:
[https://openedu.tesobe.co.uk/stats?query=**{"match_all":{}}**&stats=**{"field":"KS4_PASS_AC_AAT"}**](https://openedu.tesobe.co.uk/stats?query={"match_all":{}}&stats={"field":"KS4_PASS_AC_AAT"})
The parameters can due to the grammatical rules of elasticsearch

[https://openedu.tesobe.co.uk/structure](https://openedu.tesobe.co.uk/structure)
will give back the structure of all the fields in the database upon which you can do queries.