
The JNCC Website search is powered by a hosted ElasticSearch service. The ES service has a single index, called `main`, that powers the Website search as well as the Datahub search. The index is populated with Datahub content via Topcat, and general website content from Umbraco.

    GET /main/_search
    {
      "query": { "match_all": {} }
    }




