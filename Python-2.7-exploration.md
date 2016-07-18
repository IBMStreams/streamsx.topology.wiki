# Exploration of using Python 2.7 instead of Python 3.5 
This wiki contains the notes from my exploration of using Python 2.7 instead of the dependency on Python 3.5

## Discovery/Changes so far
### Python differences
* encoding parameter on tempfile.NamedTemporaryFile() is not valid
    com.ibm.streamsx.topology/opt/python/packages/streamsx/topology/context.py
    tf = tempfile.NamedTemporaryFile(mode="w+t", suffix=".json", prefix="splpytmp", delete=False)

* print with flush parameter not supported
    com.ibm.streamsx.topology/opt/python/packages/streamsx/topology/functions.py
    -    print(v, flush=True)
    +    #2.7 print(v, flush=True)
    +    print(v)
    +    sys.stdout.flush()

* enum not supported 
    com.ibm.streamsx.topology/opt/python/packages/streamsx/topology/schema.py
    @@ -1,4 +1,6 @@
    -import enum
    +#2.7 import enum
    +def enum(**enums):
    +  return type('Enum', (), enums)
 
     class StreamSchema(object) :
         """SPL stream schema."""
    @@ -26,8 +28,8 @@ class StreamSchema(object) :
 
     # XML = StreamSchema("tuple<xml document>")
 
    -@enum.unique
    -class CommonSchema(enum.Enum):
    +#2.7 @enum.unique
    +class CommonSchema(enum()):


* Note: Python 3.4 enums in 2.7: https://pypi.python.org/pypi/enum34  and  http://stackoverflow.com/questions/36932/how-can-i-represent-an-enum-in-python

* queue package is Queue
    com.ibm.streamsx.topology/opt/python/packages/streamsx/topology/topology.py
    @@ -7,9 +7,9 @@ from streamsx.topology import schema
     import streamsx.topology.functions
     import json
     import threading
    -import queue
    +import Queue
     import time
    -from enum import Enum
    +#2.7 from enum import Enum
 
      class Topology(object):
    @@ -370,12 +370,6 @@ class Stream(object):
             oport = op.addOutputPort()
             return Stream(self.topology, oport)

    -    def print(self):
    -        """
    -        Prints each tuple to stdout flushing after each tuple.
    -        :returns: None
    -        """
    -        self.sink(streamsx.topology.functions.print_flush)

         def publish(self, topic, schema=schema.CommonSchema.Python):
             """
    @@ -412,7 +406,8 @@ class Stream(object):
             op = self.topology.graph.addOperator("com.ibm.streamsx.topology.topic::Publish", params=publishParams)
             op.addInputPort(outputPort=self.oport)

    -class Routing(Enum):
    +  #2.7
    +class Routing(schema.enum()):
         ROUND_ROBIN=1
         KEY_PARTITIONED=2
         HASH_PARTITIONED=3
    @@ -425,7 +420,7 @@ class View(threading.Thread):
         def __init__(self, name, port, buffer_time, sample_size):
             super(View, self).__init__()
             self._stop = threading.Event()
    -        self.items = queue.Queue()
    +        self.items = Queue.Queue()

