# JSON Format for Graphs
A [Topology](http://ibmstreams.github.io/streamsx.topology/doc/javadoc/com/ibm/streamsx/topology/Topology.html) contains a representation of its graph built using [GraphBuilder](http://ibmstreams.github.io/streamsx.topology/doc/javadoc/com/ibm/streamsx/topology/builder/GraphBuilder.html). A graph is a collection of operators and the connections between them. `GraphBuilder` produces a JSON representation of the graph which is then transformed into SPL (from the JSON) using [SPLGenerator](http://ibmstreams.github.io/streamsx.topology/doc/javadoc/com/ibm/streamsx/topology/generator/spl/SPLGenerator.html).

JSON is used as an intermediary to allow other languages to produce a JSON representation of a graph and then utilise the Java code to generate SPL and submit to an instance, etc.

## Graph (top-level) object
Attribute | Type    |Value
----------|---------|------
name | string | Name of the topology/graph
namespace | string | Namespace of the topology/graph
public | boolean | Is the graph public (true for top-level graphs)
config | object | [Graph configuration object](#graph-configuration-object) (ADD LINK)
operators | array | Array of [Operator objects](#operator-object) (nodes) in the graph

## Graph configuration object
Attribute | Type    |Value
----------|---------|------
topology.vmArgs | array of strings | Additional Java virtual machine arguments for Java operators
## Operator object
Attribute | Type    |Value
----------|---------|------