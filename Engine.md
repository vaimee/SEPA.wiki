The SEPA Engine is the core component (server side) of the architecture. It implements the publish-subscribe mechanism and the [SPARQL 1.1 SE Protocol](https://wot.arces.unibo.it/TR/sparql11-se-protocol.html). The SEPA engine is designed to run on top of a generic [SPARQL 1.1 Processing Service](https://www.w3.org/TR/sparql11-protocol/).

![](https://github.com/arces-wot/W3C-Recommendation-Drafts/blob/master/images/engine.png)

There are several SPARQL endpoint implementations and the number of online SPARQL endopoints is increasing. The SEPA can be evaluated using one of them, like [Virtuoso](https://virtuoso.openlinksw.com/dataspace/doc/dav/wiki/Main/VOSSparqlProtocol), [Fuseki](https://jena.apache.org/documentation/serving_data/) or [Blazegraph](https://wiki.blazegraph.com/wiki/index.php/Main_Page) just to name a few. The current implementation has been tested on Blazegraph.



APIs implementing the client side of the SPARQL 1.1 SE Protocol are available for several programming languages. Developers can also adopt the proposed application design pattern, based on the Producer-Aggregator-Consumer pattern. An application is specified by a JSON file (JSAP, JSON SPARQL Application Profile) including the SPARQL updates and SPARQL subscribes used by the application. JSAP specification can be found [here](https://github.com/arces-wot/SEPA/wiki/JSON-SPARQL-Application-Profile).
The SEPA, as an interoperability platform, aims supporting the development of [Web of Things applications](https://www.w3.org/WoT/).

## Engine


## API - SPARQL 1.1 SE Protocol client side
TODO

## API - Application Design Pattern Library
TODO