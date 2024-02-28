This is the call Stack of a node (**_with new integration of FedEP as bold_**)

```
node_start.py
  |-- main()
        |-- node.start()
              |-- self.__running = True
              |-- self.__server.add_insecure_port(self.addr)
              |-- self.__server.start()
              |-- self._neighbors.start()
        |-- node.connect()
        |-- **_node.set_start_distribution_sharing()_**
        |-- node.set_start_learning()
        |-- node.grpc_wait()
              |-- self.__server.wait_for_termination()

```