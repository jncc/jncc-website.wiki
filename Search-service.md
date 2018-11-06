
The JNCC Website search is powered by a hosted ElasticSearch service.

The ES service has a single index, called `main`, which powers the Website search as well as the Datahub search. The index is populated with Datahub content via Topcat, and general website content from Umbraco.

To get all the results:

    GET /main/_search
    {
      "query": { "match_all": {} }
    }

To match on the `title` field:

    GET /main/_search
    {
      "query": { "match": { "title": "monitoring" }
    }

To insert an entry into the index:

    POST /main/_doc/
    {
      "site": "website",  (website|datahub|mhc|...)
      "title": "An example page on the website",
      "content": "This is the main content. As well as the title, this will be the text that is indexed by ElasticSearch....",
      "keywords": [
        {
          "vocab": "http://vocab.jncc.gov.uk/website-tag",
          "value": "some-tag"
        }
      ],
      "published_date": "2004-08-01T00:00:00Z",
    }
