# Python Support
Mechanisms to support execution of Python code within IBM Streams.
## Python Functions as SPL Operators
Initial experimental version has been released: [v1.2.0_experimental](https://github.com/IBMStreams/streamsx.topology/releases/tag/v1.2.0_experimental)

Documentation is here: http://ibmstreams.github.io/streamsx.topology/experimental/python/doc/spldoc/html/tk$com.ibm.streamsx.topology/ns$com.ibm.streamsx.topology.python.html

Looking for feedback on if it's useful or what could be added, please provide feedback by creating an issue: https://github.com/IBMStreams/streamsx.topology/issues/new

Possible improvements:
* Source operator - repeatably calls the Python function
* Access to operator api features, such as custom metrics
* Parameters for operators
* JSON support to tie in with `streamsx.json` and `streamsx.topology` JSON support (`rstring jsonString`).
* Checkpoint support
* Python 2.6+ support