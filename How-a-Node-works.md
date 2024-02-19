In the Node Class, there are these following functions. 

         
 # Node Init   


 # Msg Handlers 



 # GRPC - Remote Services 
 ## def add_model(self, request, _):
        """
        GRPC service. It is called when a node wants to add a model to the network.
        """

## def handshake(self, request, _):
        """
        GRPC service. It is called when a node connects to another.
        """

#   Node Management
## def connect(self, addr):
        """
        Connects a node to another. If learning is running, connections are not allowed.

        Args:
            addr (str): Address of the node to connect to.

        Returns:
            bool: True if the connection was successful, False otherwise.
        """

## def stop(self):
        """
        Stops the node. If learning is running, the local learning process is interrupted.
        """

#         Report



# Mobility Functionality

#    Learning Setters


## def set_data(self, data):
        """
        Set the data to be used in the learning process (by the learner).

        Args:
            data: Dataset to be used in the learning process.
        """
        self.learner.set_data(data)


## def set_model(self, model):
        """
        Set the model to be used in the learning process (by the learner).

        Args:
            model: Model to be used in the learning process.
        """
        self.learner.set_model(model)


#  Network Learning Management
## def set_start_learning(self, rounds=1, epochs=1):
        """
        Start the learning process in the entire network.

        Args:
            rounds: Number of rounds of the learning process.
            epochs: Number of epochs of the learning process.
        """
##   def set_stop_learning(self):
        """
        Stop the learning process in the entire network.
        """



  #         Local Learning 


 #    Training Steps


 #    Voting


#    Train and Evaluate 

 #    Round finish 

#    Model Gossiping
## def reputation_calculation(self, aggregated_models_weights):
        '''
        Compare the model parameters to identify malicious nodes, and then broadcast to the rest of the topology
        Functionality not implemented yet (ROADMAP 1.0)
        '''
## def send_reputation(self, malicious_nodes):
## def get_aggregated_models(self, node):




