This is the call Stack of a node (the new integration of FedEP:*)

```
node_start.py
  |-- main()
        |-- node.start()
              |-- self.__running = True
              |-- self.__server.add_insecure_port(self.addr)
              |-- self.__server.start()
              |-- self._neighbors.start()
                    |-- self.__start_heartbeater()
                          |-- threading.Thread(target=self.__heartbeater).start()
                    |-- self.__start_gossiper()
                          |-- threading.Thread(target=self.__gossiper).start()
        |-- node.connect()
              |-- self._neighbors.add(addr, handshake_msg=True)
        |-- node.set_start_distribution_sharing()*


        |-- node.set_start_learning()
              |-- self._neighbors.broadcast_msg(self._neighbors.build_msg())
              |-- self.__model_initialized_lock.release()
              |-- self.__start_learning_thread(rounds, epochs)
                    |-- learning_thread = threading.Thread(target=self.__start_learning,)
                          |--  self.__start_learning
                                |--  self.__start_thread_lock.acquire()
                                |--  self.__start_thread_lock.release()
                                |--  self.learner.set_epochs(epochs)
                                |--  self.learner.create_trainer()
                                |--  self.__train_step()
                                      |--  self.__train_set = self.get_neighbors(only_direct=False)
                                      (if is AGGREGATOR:)
                                            |--  self.aggregator.set_nodes_to_aggregate(self.__train_set)
                                            |--  self.__evaluate()
                                            |--  self.__train()
                                            |--  models_added = self.aggregator.add_model(...)
                                                                  |--self.aggregator.get_aggregated_models
                                            |--  self._neighbors.broadcast_msg(
                                                      self._neighbors.build_msg(
                                                               LearningNodeMessages.MODELS_AGGREGATED, models_added
                                                      )
                                                 )
                                            |--  self.__gossip_model_aggregation()
                                      (elif is SERVER:)
                                            |--  self.aggregator.set_nodes_to_aggregate(self.__train_set)
                                            |--  self.__evaluate()
                                            |--  models_added = self.aggregator.add_model(...)
                                                                  |--self.aggregator.get_aggregated_models
                                            |--  self._neighbors.broadcast_msg(
                                                      self._neighbors.build_msg(
                                                               LearningNodeMessages.MODELS_AGGREGATED, models_added
                                                      )
                                                 )
                                            |--  self.__gossip_model_aggregation()
                                      (elif is TRAINER:)
                                            |--  self.aggregator.set_nodes_to_aggregate(self.__train_set)
                                            |--  self.aggregator.set_waiting_aggregated_model(self.__train_set)
                                            |--  self.__evaluate()
                                            |--  self.__train()
                                            |--  models_added = self.aggregator.add_model(...,local=true)
                                                                  |--self.aggregator.get_aggregated_models
                                            |--  self._neighbors.broadcast_msg(
                                                      self._neighbors.build_msg(
                                                               LearningNodeMessages.MODELS_AGGREGATED, models_added
                                                      )
                                                 )
                                            |--  self.__gossip_model_aggregation()
                                      (elif is IDLE:)
                                            |--  self.aggregator.set_nodes_to_aggregate(self.__train_set)
                                            |--  self.aggregator.set_waiting_aggregated_model(self.__train_set)-> self.__waiting_aggregated_model=true
                                      |--  self.__wait_aggregated_model()
                                            |--  params = self.aggregator.wait_and_get_aggregation()
                                      |--  self.__gossip_model_aggregation()
                    |--  learning_thread.start()
        |-- node.grpc_wait()
              |-- self.__server.wait_for_termination()

```