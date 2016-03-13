# Setting Up an Ontology Repository

## The Basics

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

## Setting Up a Linux Daemon

Servers are supposed to run as OS services. There are various ways to turn a Java program into a service for your specific OS, and you can Google and easily find about them. For Linux, there is a startup script provided in the `hgdbowl` module. To run that script, first you need an uber jar for the OWL module. To create such a jar yourself, run the following maven command on the HGDBOWL project:

```
mvn assembly:assembly -DdescriptorId=jar-with-dependencies
```

and you will get an uber jar `target/hgdbowl-${version}-jar-with-dependencies.jar`.

Starting from 1.4-SNAPSHOT, you can also find pre-build uber jars under <a target="_blank" href="http://hypergraphdb.org/files/">http://hypergraphdb.org/files/</a>.

So get yourself an uber jar with HGDBOWL and all its dependencies. Then under the `src/scripts` folder, you will find:

* hgdbowld - a Linux service script that you should copy to /etc/init.d                    
* hgdbowlserver.p2p.template -  a template for your configuration file that you should put in a place access to the script (e.g. directly under /etc)

You should edit the `hgdbowld` script to set a few paths. At the top of the file they are a few self-explanatory shell variables to set values to, like for the uber jar location, config file location etc. Go over them and then start the daemon with:

```
sudo service hgdbowld start
```

Check the log at /var/log/hgdbowl.log (or whatever you changed it to in the service script) if all is all right.