[Hypercat](http://www.hypercat.io/standard.html) is an open, lightweight JSON-based hypermedia catalogue format for exposing collections of uniform resource identifiers (URLs) for exposing information about IoT assets over the web. 

PIOTRe systems can serve as hubs for sensor, device and thing data and hence enjoy great synergy with Hypercat as a means for web interoperability and metadata sharing.

To setup a Hypercat server to publish metadata from your PIOTRe system. Retrieve the reference server from github. You need git installed and a bash terminal.

    git clone https://github.com/HyperCatIoT/hc2-server.git

To install required dependencies, [npm](https://www.npmjs.com/) required:

    cd hc2-server/server
    npm install

To start the server (port 8040), [grunt](http://gruntjs.com/) required:

    grunt start

Now test if you can access the root Hypercat document:

    curl http://127.0.0.1:8080/cat

You can customise this catalogue by editing `./server/lib/examples/data.json`.

S2SML Mappings used in PIOTRe can also be automatically converted to catalogue JSON files through the use of SPARQL query templates which match the ontology the mapping uses. You can also write your own SPARQL query to convert a mapping to a catalogue.
