# Setting Up an Ontology Repository

If you want to run a database server with versioned ontologies so different team members have common place to go to (and you normally should!), there's a main program in the codebase that does it:

`org.hypergraphdb.app.owl.versioning.distributed.VDHGDBOntologyServer`

The program needs a configuration file. 
The server uses the HGDB-P2P package for communication. That is, it is a server configured as a peer in an XMPP network. You read up on that at the PeerToPeerTutorial page. Then you can run this program by providing a JSON configuration file as with any other HGDB peer. Here is an example of such a configuration file:

```
{
"interfaceType"	: "org.hypergraphdb.peer.xmpp.XMPPPeerInterface",
"peerName"	: "HGDBPeer",
"bootstrap" : [ {"class" : "org.hypergraphdb.peer.bootstrap.AffirmIdentityBootstrap", "config" : {}},
                {"class" : "org.hypergraphdb.peer.bootstrap.CACTBootstrap", "config" : {}}
              ],
"interfaceConfig" :
{
    "user" : "hgdbowl",
    "password" : "password",
    "serverUrl"	: "http://hgdbowl.mycompany.com",
    "autoRegister" : true,
    "ignoreRoster" : false
},
"OntologyServer" : "true"
}
```