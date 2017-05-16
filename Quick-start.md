## Rationale

**RAW DHT** comes as a working, secure DHT network software. You can either use the software as a library for your projects or use it on its own. This section provides a quick guide on **RAW DHT** standalone usage.

### RAW jar

Each node participating to the network should be obviously equipped with **RAW** software. The convenient choice is to deploy a jar on each of them. You can either compile the jar using the Ant script ([rawAnt.xml](https://github.com/vic-ita/RAW/blob/master/RAW/ant/rawAnt.xml)) or directly using the repository stored version ([RAW.jar](https://github.com/vic-ita/RAW/blob/master/RAW/jars/RAW.jar)).

### Basic usage

Calling `java -jar RAW.jar -h` will prompt the help message describing all command line options available. The message shown will be the following:

```
usage: java -jar RAW.jar [options]
 -a,--databaseInternalPort <portNumber>   Sets the internal port for the
                                          database (HSQLDB) running on
                                          this node.
 -b,--blockChainPort <portNumber>         Sets the listening port for this
                                          BlockChain node.
 -D,--dir <baseDirectory>                 Sets the base directory for RAW
 -d,--dhtPort <portNumber>                Sets (both UDP and TCP)
                                          listening ports for this DHT
                                          node.
 -h,--help                                Print this help message
 -l,--log <verbosity-level>               Sets logging verbosity level
                                          (acceptable values: OFF;
                                          EXCEPTION; WARNING; INFO; DEBUG;
                                          DEBUG-VERBOSE; ALL)
 -M,--miner <true/false>                  Turn on/off the miner on this
                                          BlockChain node.
 -m,--minerPort <portNumber>              Sets the listening port for this
                                          BlockChain miner node.
 -N,--defThickNodes <jsonFilePath>        Sets a list of default
                                          BlockChain ThickNodes. The
                                          passed file MUST be a valid JSON
                                          file.
 -o,--output <verbosity-level>            Sets standard output verbosity
                                          level (acceptable values: OFF;
                                          EXCEPTION; WARNING; INFO; DEBUG;
                                          DEBUG-VERBOSE; ALL)
 -S,--nodesInfoServer <true/false>        Turn on/off the nodes info
                                          server.
 -s,--nodesInfoServerPort <portNumber>    Sets the listening port for the
                                          nodes info server.
 -T,--thickNode                           Sets this node as a BlockChain
                                          thick one.
 -t,--thinNode                            Sets this node as a BlockChain
                                          thin one.
 -W,--webGui <true/false>                 Turn on/off the dht web GUI
                                          (WARNING: possible security
                                          breach).
 -w,--webGuiPort <portNumber>             Sets the listening port for the
                                          web GUI.
 -z,--setup <baseDirectory>               Set up RAW's home directory, the
                                          configuration files and then
                                          exits. Through baseDirectory a
                                          home may be specified, otherwise
                                          a default one will be used.
```
### Software setup and execution

Although the software parameters may be tuned using the CLI flags, an easier way to setup **RAW DHT** system can be attained editing its setting files. Such configuration files can be deployed on the system by means of

`java -jar -setup <desired main directory name>`

or

`java -jar -z <desired main directory name>`

thus either creating the directory specified by parameter `<desired main directory name>` and/or creating into it all necessary sub-directories and configuration files.
Files will be organised as follows:

```
<base_directory_name>
|-- blockChain
|   |-- defaultNodesList.json
|   |-- minerNodesAddresses.json
|   `-- thickNodesAddresses.json
|-- blockChainSettings.json
|-- dbSettings.json
|-- dht
|   `-- nodesInfoServer.json
|-- dhtSettings.json
|-- generalSettings.json
|-- HSQLDB
|-- log
`-- logSettings.json
```

The json files' fields are in general self-explanatory via their names. A little bit of more explanation will be provided for some of them:

* In `generalSettings.json` setting true or false in the `"DHT is OFF"` field turn on or off the DHT on the node. This means that the node will only provide a back-end block chain functionalities for the whole network.
* In `blockChainSettings.json` the field `"Block Chain Name"` sets, clearly, a name for the block chain. It is strongly recommended that you change this name: thus your system will run its own "private" block chain.
* In `blockChainSettings.json` via `"Mininer is ON"` you can turn on/off the block chain miner node. If the machine running **RAW** has low computational power available you might consider turning off the miner, nonetheless having a miner running on the local machine can help the resident DHT node retain its "active" status.
* In `blockChainSettings.json` field `"Thick Client is ON"` turns on the thick client on the node or set it into a thin node configuration. If the machine running **RAW** has _very_ low computational power available a thin node configuration is advisable. On the other hand, a thick node speeds up all DHT operations easing block chain checks during software execution.
* In `dhtSettings.json` using `"Nodes Info Server is running"` you can turn on/off a nodes info server. Such server provides bootstrapping DHT nodes with references to other active DHT nodes, allowing them to join the network.
* In `dhtSettings.json` using `"Web GUI is on (WARNING: possible security breach)"` turns on a web interface available through `localhost:<Web GUI network port>`. Please use this carefully: the web interface has no security at all implemented in it. Use it at your risk or only if the port you are using is not reachable by other nodes over the network.
* Use `Logging Level` in `logSettings.json` to set verbosity either on the console output and in the logging files.

On top of the configuration files you **must** setup the default node lists, otherwise your nodes will obviously never connect to each other.

* `blockChain/defaultNodesList.json` this file specifies a default list of block chain _thick_ nodes. The software will store known nodes in `blockChain/thickNodesAddresses.json` and revert to `defaultNodesList.json` only when needes. So, during the first bootstrap of a newly created node you should provide it with a valid `defaultNodesList.json`.
* References to DHT nodes will be saved in `dht/nodes.json`. Nonetheless, these references are highly dynamic, thus you should setup `dht/nodesInfoServer.json`. In this file references to the "stable" nodes hosting a Nodes Info server. This will allow bootstrapping nodes to get at least one valid DHT node reference.

Also, as a final note, remember to setup all port settings. It is **very important** to use available and bindable port numbers, otherwise **RAW** execution will likely terminate with fatal exceptions.

Once all above parameters have been setup you can run **RAW DHT** software issuing

`java -jar RAW.jar -D <base_directory_name>`

or simply

`java -jar RAW.jar` if your base directory is the default one (created issuing `java -jar RAW.jar -z` with no further parameters).