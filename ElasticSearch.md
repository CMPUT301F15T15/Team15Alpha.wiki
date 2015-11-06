###Using Java API

To connect to the locally installed ES server,
* create client
* create index and set settings and mappings for document type
* add documents to the index
* get document

>//Create Client
>Settings settings = ImmutableSettings.settingsBuilder().put("cluster.name", "localtestsearch").build();
>TransportClient transportClient = new TransportClient(settings);
>transportClient = transportClient.addTransportAddress(new InetSocketTransportAddress("localhost", 9300));
>return (Client) transportClient;
>
>//Create Index and set settings and mappings
>
>CreateIndexRequestBuilder createIndexRequestBuilder = client.admin().indices().prepareCreate(indexName);
>createIndexRequestBuilder.execute().actionGet();
>
>//Add documents
>IndexRequestBuilder indexRequestBuilder = client().prepareIndex(indexName, documentType, documentId);
>//build json object
>XContentBuilder contentBuilder = jsonBuilder().startObject().prettyPrint();
>contentBuilder.field("name", "jai");
>contentBuilder.stopObject();
>indexRequestBuilder.setSource(contentBuilder);
>IndexResponse response = indexRequestBuilder .execute().actionGet();
>
>//Get document
>GetRequestBuilder getRequestBuilder = client().prepareGet(indexName, type, id);
>getRequestBuilder.setFields(new String[]{"name"});
>GetResponse response = getRequestBuilder.execute().actionGet();
>String name = response.field("name").getValue().toString();

This is mostly from [this site](http://www.javacodegeeks.com/2013/04/getting-started-with-elasticsearch.html).

And is [Jest](https://github.com/searchbox-io/Jest) the API we should use?
- More on this later.


## Developer of Elastic Search: Shay Banon
https://nl.linkedin.com/in/shaybanon

## License: Apache 2 License
http://www.apache.org/licenses/LICENSE-2.0


