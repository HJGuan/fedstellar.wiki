# Call-stack of a SCAFFOLD node on Fedstellar

node_start.py
    node = NodeSCAFFOLD(...args)
         self.learner = LightningLearnerSCAFFOLD(...args)
         
    node.start()
     



# proto definition
Nodes in Fedstellar use gRPC (gRPC Remote Procedure Call)  to communicate. gRPC is a high-performance remote procedure call framework utilizing Protocol Buffers (Protocol Buffer) technology and communicates over the HTTP/2 protocol. Protocol Buffers is a lightweight, efficient method for serialising structured data, commonly used for defining data structures and service interfaces. 

The Protocol Buffer definition file node.proto is an integral part of gRPC, used for defining the message format and service interfaces of gRPC services. This file contains definitions for message types (e.g., Message, Weights, Distributions) and service interfaces (e.g., NodeServices). These definitions describe the structure and format of the data transmitted in gRPC services, as well as the methods and procedures for communication between clients and servers.
 
The Protocol Buffer file node.proto has defined message format for FedAvg and some other basic its derivatives in version 1. To implement FedEP and SCAFFOLD, new message format (including the "distribution" and the weights with the control variates, c_i (a variable implemented in SCAFFOLD)) has been added. After, the python lib `grpcio-tools` is used to generate the python class file that represent the message types, `node_pb2.py` and the python classes file that represent the gRPC service interfaces, `node_pb2_grpc.py`.

'''
pip install grpcio-tools

cd proto

# generate the two file at place
python -m grpc_tools.protoc --proto_path=. --python_out=. --grpc_python_out=. node.proto
'''

