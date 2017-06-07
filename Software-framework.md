## Software framework
The SEPA software framework is shown in the following figure.  

![](https://github.com/arces-wot/W3C-Recommendation-Drafts/blob/master/images/framework.png)

The SEPA software framework includes the following elements: engine, APIs, Application Design Pattern Library, and tools. The engine is the core component (server side) of the architecture. It implements the publish-subscribe mechanism and the [SPARQL 1.1 SE Protocol](https://github.com/arces-wot/SEPA/wiki/SPARQL-11-SE-Protocol). APIs implementing the client side of the SPARQL 1.1 SE Protocol are available for several programming languages. Developers can also adopt the proposed application design pattern, based on the Producer-Aggregator-Consumer pattern. An application is specified by a JSON file (JSAP, JSON SPARQL Application Profile) including the SPARQL updates and SPARQL subscribes used by the application. JSAP specification can be found [here](https://github.com/arces-wot/SEPA/wiki/JSON-SPARQL-Application-Profile).
The SEPA, as an interoperability platform, aims supporting the development of [Web of Things applications](https://www.w3.org/WoT/).

## Engine
The SEPA engine is designed to run on top of a [SPARQL 1.1 Processing Service](https://www.w3.org/TR/sparql11-protocol/).

![](https://github.com/arces-wot/sepa/blob/master/images/engine.png)

There are several SPARQL endpoint implementations and the number of online SPARQL endopoints is increasing. The SEPA can be locally evaluated using one of them, like [Virtuoso](https://virtuoso.openlinksw.com/dataspace/doc/dav/wiki/Main/VOSSparqlProtocol), [Fuseki](https://jena.apache.org/documentation/serving_data/) or [Blazegraph](https://wiki.blazegraph.com/wiki/index.php/Main_Page) just to name a few. The current implementation has been tested on Blazegraph.

## API - SPARQL 1.1 SE Protocol client side
TODO

## API - Application Design Pattern Library
TODO