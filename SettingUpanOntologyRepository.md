# Setting Up an Ontology Repository

If you want to run a database server with versioned ontologies so different team members have common place to go to (and you normally should!), there's a main program in the codebase that does it:

`org.hypergraphdb.app.owl.versioning.distributed.VDHGDBOntologyServer`

The server uses the HGDB-P2P package for communication. That is, a server is nothing more than a daemon a peer in a HyperGraphDB P2P network. The default, pre-packaged P2P implementation is based on the XMPP protocol and has been specifically tested with the <a target="_blank" href="https://www.igniterealtime.org/projects/openfire/index.jsp">OpenFire XMPP server</a>. If the above two sentences are new information to you, please read up over at the <a target="_blank" href="http://hypergraphdb.org/?project=hypergraphdb&page=PeerToPeerTutorial">PeerToPeerTutorial</a> page. 

Then you can run this program by providing a JSON configuration file as with any other HGDB peer. Here is an example of such a configuration file:

```
{
"interfaceType"	: "org.hypergraphdb.peer.xmpp.XMPPPeerInterface",
"localDB" : "/var/db/owlrepository",
"bootstrap" : [ {"class" : "org.hypergraphdb.peer.bootstrap.AffirmIdentityBootstrap", "config" : {}},
                {"class" : "org.hypergraphdb.peer.bootstrap.CACTBootstrap", "config" : {}}
              ],
"interfaceConfig" :
{
    "user" : "hgdbowl",
    "password" : "password",
    "serverUrl"	: "http://hgdbowl.mycompany.com",
    "room" : "owlpeers@conference.hgdbowl.mycompany.com"
    "autoRegister" : true,
    "ignoreRoster" : true
}
}
```

Assuming the above JSON is in a file called 'hgdbowlserver.json', you can startup the server with:

```
java -cp <classpath> org.hypergraphdb.app.owl.versioning.distributed.VDHGDBOntologyServer
```

In case you want to specify the database location on the command line you could invoke it with:

```
java -cp <classpath> org.hypergraphdb.app.owl.versioning.distributed.VDHGDBOntologyServer db=/var/db/owllocation
```

The command line db option will overwrite the `localDB` property from the config file, and that property can be omitted if you are using the command line `db` argument. 
