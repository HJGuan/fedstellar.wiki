# the starting point of Fedstellar
To run Fedstellar, you can use the following command line:
```bash
python app/main.py
```
in `main.py` , the Controller class is imported.
```python
from fedstellar.controller import Controller
```
`argparse` is used to parse any command-line args passed to the Controller.
```python
import argparse
args = argparser.parse_args()
Controller(args).start()
```
`arfparser` are added multiple arguments like:
```python
argparser.add_argument(
    "-h", "--help", action="help", default=argparse.SUPPRESS, help="Show help")
```
These argus are listed as follows:
| Argument       | Destination | Default Value            | Action      | Help                                                                                              |
|----------------|-------------|--------------------------|-------------|---------------------------------------------------------------------------------------------------|
| --grafanaport  | grafanaport | 6040                     | -           | Grafana port (default: 6040)                                                                      |
| --lokiport     | lokiport    | 6010                     | -           | Loki port (default: 6010)                                                                         |
| --waf          | waf         | False                    | store_true  | Run WAF                                                                                           |
| --wafport      | wafport     | 6050                     | -           | WAF port (default: 6050)                                                                          |
| -wp, --webport | webport     | 6060                     | -           | Frontend port (default: 6060)                                                                     |
| -st, --stop    | stop        | None (all if no argument is given) | - | Stop Fedstellar platform or nodes only (use '--stop nodes' to stop only the nodes) |
| -sp, --statsport | statsport | 6065                     | -           | Statistics port (default: 6065)                                                                   |
| -s, --simulation | simulation | -                      | store_false | Run simulation                                                                                     |
| -c, --config   | config      | [Config directory path]  | -           | Config directory path                                                                             |
| -l, --logs     | logs        | [Logs directory path]    | -           | Logs directory path                                                                               |
| -m, --models   | models      | [Models directory path]  | -           | Models directory path                                                                             |
| -e, --env      | env         | [.env file path]         | -           | .env file path                                                                                    |
| -d, --debug    | debug       | False                    | store_true  | Debug mode                                                                                        |
| -v, --version  | -           | -                        | version     | Show version (replaced with actual version at runtime)                                             |
| -a, --about    | -           | -                        | version     | Show author (Created by Enrique Tomás Martínez Beltrán)                                            |
| -h, --help     | -           | -                        | help        | Show help                                                                                         |
Besides `-h, --help`, there are in total 15 props can be passed by command line.


Other than `-s` or `--stop` or `--stop nodes` is provided, `Controller(args).start()` will be executed.

# Controller(args).start()
`Controller` accepts multiples `props`

`Controller` sets a batch of environment variable by 
```Python
        os.environ["FEDSTELLAR_ROOT"] = self.root_path
        os.environ["FEDSTELLAR_LOGS_DIR"] = self.log_dir
        os.environ["FEDSTELLAR_CONFIG_DIR"] = self.config_dir
        os.environ["FEDSTELLAR_MODELS_DIR"] = self.model_dir
        os.environ["FEDSTELLAR_STATISTICS_PORT"] = str(self.statistics_port)
```
and then run
```Python
self.run_frontend()
```
# self.run_frontend()
In this function, the Controller dynamically generates docker_compose_file, the content of the docker-compose.yml. Then, it writes docker_compose_file into the docker-compose.yml in frontend folder by:
```python
        # Write the Docker Compose file in config directory
        with open(
            f"{os.path.join(os.environ['FEDSTELLAR_ROOT'], 'fedstellar', 'frontend', 'docker-compose.yml')}",
            "w",
        ) as f:
            f.write(docker_compose_file)
```
The `build: .` in the yml file will build everything in the frontend folder into the frontend container.
The docker-compose network will be up running by:
``` 
        try:
            subprocess.check_call(
                [
                    "docker",
                    "compose",
                    "-f",
                    f"{os.path.join(os.environ['FEDSTELLAR_ROOT'], 'fedstellar', 'frontend', 'docker-compose.yml')}",
                    "up",
                    "--build",
                    "-d",
                ]
            )
        except subprocess.CalledProcessError as e:
            logging.error(
                "Docker Compose failed to start, please check if Docker Compose is installed (https://docs.docker.com/compose/install/) and Docker Engine is running."
            )
            raise e
```
The frontend is now up. By logging in and finished the configurations of scenarios (with some visualisation).
By clicking the `Run Fedstellar` button, the request to `@app.route("/scenario/deployment/run", methods=["POST"])` is made
and the function `fedstellar_scenario_deployment_run` is run.

# fedstellar_scenario_deployment_run
1. On receiving the JSON data of scenario configuration, create a `scenario_path` folder under `config_dir`
```python
        # Receive a JSON data with the scenario configuration
        if request.is_json:
            # Stop the running scenario
            stop_all_scenarios()
            data = request.get_json()
            nodes = data["nodes"]
            scenario_name = f'fedstellar_{data["federation"]}_{datetime.datetime.now().strftime("%d_%m_%Y_%H_%M_%S")}'
            
            scenario_path = os.path.join(app.config["config_dir"], scenario_name)
            os.makedirs(scenario_path, exist_ok=True)
```
2. Create a `scenario.json` in `scenario_path` folder
```python
            scenario_file = os.path.join(scenario_path, "scenario.json")
            with open(scenario_file, "w") as f:
                json.dump(data, f, sort_keys=False, indent=2)
```
3. Create a `controller.json` in `scenario_path` folder
```python
            args_controller = {
                "scenario_name": scenario_name,
                "config": app.config["config_dir"],
                "logs": app.config["log_dir"],
                "models": app.config["model_dir"],
                "n_nodes": data["n_nodes"],
                "matrix": data["matrix"],
                "federation": data["federation"],
                "topology": data["topology"],
                "simulation": data["simulation"],
                "env": None,
                "root_path": app.config["root_host_path"],
                "webport": request.host.split(":")[1]
                if ":" in request.host
                else 80,  # Get the port of the frontend, if not specified, use 80
                "network_subnet": data["network_subnet"],
                "network_gateway": data["network_gateway"],
            }
            # Save args in a file
            controller_file = os.path.join(
                app.config["config_dir"], scenario_name, "controller.json"
            )
            with open(controller_file, "w") as f:
                json.dump(args_controller, f, sort_keys=False, indent=2)
```
4. Get attack and mobility info for later use
```python        
            # Get attack info
            attack = data["attacks"]
            poisoned_node_percent = int(data["poisoned_node_percent"])
            poisoned_sample_percent = int(data["poisoned_sample_percent"])
            poisoned_noise_percent = int(data["poisoned_noise_percent"])
            federation = data["federation"]
            # Get attack matrix
            nodes, attack_matrix = attack_node_assign(
                nodes,
                federation,
                attack,
                poisoned_node_percent,
                poisoned_sample_percent,
                poisoned_noise_percent,
            )
            
            mobility_status = data["mobility"]
            if mobility_status:
                # Mobility parameters (selecting mobile nodes)
                mobile_participants_percent = int(data["mobile_participants_percent"])
                # Assign mobility to nodes depending on the percentage
                nodes = mobility_assign(nodes, mobile_participants_percent)
            else:
                # Assign mobility to nodes depending on the percentage
                nodes = mobility_assign(nodes, 0)
```
5. For each node `i` in `n`, create a participant_`i`.json in `scenario_path` folder 
```python    
            # For each node, create a new file in config directory
            import shutil
            # Loop dictionary of nodes
            for node in nodes:
                node_config = nodes[node]
                # Create a copy of participant.json.example and update the file with the update values
                participant_file = os.path.join(
                    app.config["config_dir"],
                    scenario_name,
                    f'participant_{node_config["id"]}.json',
                )
                os.makedirs(os.path.dirname(participant_file), exist_ok=True)
                # Create a copy of participant.json.example
                shutil.copy(
                    os.path.join(
                        app.config["CONFIG_FOLDER_FRONTEND"],
                        f"participant.json.example",
                    ),
                    participant_file,
                )
                # Update IP, port, and role
                with open(participant_file) as f:
                    participant_config = json.load(f)
                participant_config["network_args"]["ip"] = node_config["ip"]
                participant_config["network_args"]["port"] = int(node_config["port"])
                participant_config["device_args"]["idx"] = node_config["id"]
                participant_config["device_args"]["start"] = node_config["start"]
                participant_config["device_args"]["role"] = node_config["role"]
                participant_config["device_args"]["malicious"] = node_config[
                    "malicious"
                ]
                participant_config["scenario_args"]["rounds"] = int(data["rounds"])
                participant_config["data_args"]["dataset"] = data["dataset"]
                participant_config["data_args"]["iid"] = data["iid"]
                participant_config["model_args"]["model"] = data["model"]
                participant_config["training_args"]["epochs"] = int(data["epochs"])
                participant_config["device_args"]["accelerator"] = data[
                    "accelerator"
                ]
                participant_config["device_args"]["logging"] = data[
                    "logginglevel"
                ]
                participant_config["aggregator_args"]["algorithm"] = data["agg_algorithm"]
                
                participant_config["adversarial_args"]["attacks"] = node_config[
                    "attacks"
                ]
                participant_config["adversarial_args"][
                    "poisoned_sample_percent"
                ] = node_config["poisoned_sample_percent"]
                participant_config["adversarial_args"]["poisoned_ratio"] = node_config[
                    "poisoned_ratio"
                ]
                participant_config["defense_args"]["with_reputation"] = data[
                    "with_reputation"
                ]
                participant_config["defense_args"]["is_dynamic_topology"] = data[
                    "is_dynamic_topology"
                ]
                participant_config["defense_args"]["is_dynamic_aggregation"] = data[
                    "is_dynamic_aggregation"
                ]
                participant_config["defense_args"]["target_aggregation"] = data[
                    "target_aggregation"
                ]

                participant_config["mobility_args"]["random_geo"] = data["random_geo"]
                participant_config["mobility_args"]["latitude"] = data["latitude"]
                participant_config["mobility_args"]["longitude"] = data["longitude"]
                # Get mobility config for each node (after applying the percentage from the frontend)
                participant_config["mobility_args"]["mobility"] = node_config["mobility"]
                participant_config["mobility_args"]["mobility_type"] = data["mobility_type"]
                participant_config["mobility_args"]["radius_federation"] = data[
                    "radius_federation"
                ]
                participant_config["mobility_args"]["scheme_mobility"] = data[
                    "scheme_mobility"
                ]
                participant_config["mobility_args"]["round_frequency"] = data["round_frequency"]
                

                with open(participant_file, "w") as f:
                    json.dump(participant_config, f, sort_keys=False, indent=2)
```
6. Creating a new instance of Controller to start a scenario.
After adding participant_`i`.json to the `scenario_path` folder, a new instance of Controller, controller, is created and `controller.load_configurations_and_start_nodes()` is called
```python
            # Create a argparse object
            import argparse
            import subprocess

            args_controller = argparse.Namespace(**args_controller)
            controller = Controller(
                args_controller
            )  # Generate an instance of controller in this new process
            try:
                if mobility_status:
                    additional_participants = data["additional_participants"]  # List of additional participants with dict("round": int). Example: [{"round": 1}, {"round": 2}]
                    schema_additional_participants = data["schema_additional_participants"]
                    print("additional_participants", additional_participants)
                    print("schema_additional_participants", schema_additional_participants)
                    controller.load_configurations_and_start_nodes(additional_participants, schema_additional_participants)
                else:
                    controller.load_configurations_and_start_nodes()
            except subprocess.CalledProcessError as e:
                print("Error docker-compose up:", e)
                return redirect(url_for("fedstellar_scenario_deployment"))
            # Generate/Update the scenario in the database
            scenario_update_record(
                scenario_name=controller.scenario_name,
                start_time=controller.start_date_scenario,
                end_time="",
                status="running",
                title=data["scenario_title"],
                description=data["scenario_description"],
                network_subnet=data["network_subnet"],
                model=data["model"],
                dataset=data["dataset"],
                rounds=data["rounds"],
                role=session["role"],
            )
            return redirect(url_for("fedstellar_scenario"))
        else:
            return abort(401)
    else:
        return abort(401)

```
# controller.load_configurations_and_start_nodes()
1. Config self.scenario_name and config_dir
```python
def load_configurations_and_start_nodes(self, additional_participants = None, schema_additional_participants=None):
        if not self.scenario_name:
            self.scenario_name = f'fedstellar_{self.federation}_{datetime.now().strftime("%d_%m_%Y_%H_%M_%S")}'
        # Once the scenario_name is defined, we can update the config_dir
        self.config_dir = os.path.join(self.config_dir, self.scenario_name)
        os.makedirs(self.config_dir, exist_ok=True)

        os.makedirs(os.path.join(self.log_dir, self.scenario_name), exist_ok=True)
        self.model_dir = os.path.join(self.model_dir, self.scenario_name)
        os.makedirs(self.model_dir, exist_ok=True)
        self.start_date_scenario = datetime.now().strftime("%d/%m/%Y %H:%M:%S")
        logging.info(
            "Generating the scenario {} at {}".format(
                self.scenario_name, self.start_date_scenario
            )
        )
```
2.Get and update participants configurations from participant_`i`.json
```python
        # Get participants configurations
        print("Loading participants configurations...")
        print(self.config_dir)
        participant_files = glob.glob("{}/participant_*.json".format(self.config_dir))
        participant_files.sort()
        if len(participant_files) == 0:
            raise ValueError("No participant files found in config folder")
        
        self.config.set_participants_config(participant_files)
        self.n_nodes = len(participant_files)
        logging.info("Number of nodes: {}".format(self.n_nodes))

        self.topologymanager = (
            self.create_topology(matrix=self.matrix)
            if self.matrix
            else self.create_topology()
        )

        # Update participants configuration
        is_start_node = False
        config_participants = []
        for i in range(self.n_nodes):
            with open(f"{self.config_dir}/participant_" + str(i) + ".json") as f:
                participant_config = json.load(f)
            participant_config["scenario_args"]["federation"] = self.federation
            participant_config["scenario_args"]["n_nodes"] = self.n_nodes
            participant_config["network_args"][
                "neighbors"
            ] = self.topologymanager.get_neighbors_string(i)
            participant_config["scenario_args"]["name"] = self.scenario_name
            participant_config["scenario_args"]["start_time"] = self.start_date_scenario
            participant_config["device_args"]["idx"] = i
            participant_config["device_args"]["uid"] = hashlib.sha1(
                (
                    str(participant_config["network_args"]["ip"])
                    + str(participant_config["network_args"]["port"])
                    + str(self.scenario_name)
                ).encode()
            ).hexdigest()
            if participant_config["mobility_args"]["random_geo"]:
                (
                    participant_config["mobility_args"]["latitude"],
                    participant_config["mobility_args"]["longitude"],
                ) = TopologyManager.get_coordinates(random_geo=True)
            # If not, use the given coordinates in the frontend
            
            participant_config["tracking_args"]["log_dir"] = self.log_dir
            participant_config["tracking_args"]["config_dir"] = self.config_dir
            participant_config["tracking_args"]["model_dir"] = self.model_dir
            if participant_config["device_args"]["start"]:
                if not is_start_node:
                    is_start_node = True
                else:
                    raise ValueError("Only one node can be start node")
            with open(f"{self.config_dir}/participant_" + str(i) + ".json", "w") as f:
                json.dump(participant_config, f, sort_keys=False, indent=2)
            
            config_participants.append((participant_config["network_args"]["ip"], participant_config["network_args"]["port"], participant_config["device_args"]["role"]))
        if not is_start_node:
            raise ValueError("No start node found")
        self.config.set_participants_config(participant_files)

```
3. An additional step of Visualization
```python
        # Add role to the topology (visualization purposes)
        self.topologymanager.update_nodes(config_participants)
        self.topologymanager.draw_graph(
            path=f"{self.log_dir}/{self.scenario_name}/topology.png", plot=False
        )
        
```
4. Include additional participants (if any)
```python
        # Include additional participants (if any) as copies of the last participant
        additional_participants_files = []
        if additional_participants:
            import random
            last_participant_file = participant_files[-1]
            last_participant_index = len(participant_files)
            
            for i, additional_participant in enumerate(additional_participants):
                print("Adding additional participant {}...".format(i))
                additional_participant_file = f"{self.config_dir}/participant_{last_participant_index + i}.json"
                shutil.copy(last_participant_file, additional_participant_file)
                
                with open(additional_participant_file) as f:
                    participant_config = json.load(f)
                
                participant_config["scenario_args"]["n_nodes"] = self.n_nodes + i + 1
                participant_config["device_args"]["idx"] = last_participant_index + i
                participant_config["network_args"]["neighbors"] = ""
                participant_config["network_args"]["ip"] = participant_config["network_args"]["ip"].rsplit('.', 1)[0] + '.' + str(int(participant_config["network_args"]["ip"].rsplit('.', 1)[1]) + 1)
                participant_config["device_args"]["uid"] = hashlib.sha1(
                    (
                        str(participant_config["network_args"]["ip"])
                        + str(participant_config["network_args"]["port"])
                        + str(self.scenario_name)
                    ).encode()
                ).hexdigest()
                participant_config["mobility_args"]["additional_node"]["status"] = True
                participant_config["mobility_args"]["additional_node"]["round_start"] = additional_participant["round"]
                
                with open(additional_participant_file, "w") as f:
                    json.dump(participant_config, f, sort_keys=False, indent=2)
                
                additional_participants_files.append(additional_participant_file)
        
        if additional_participants_files:
            self.config.add_participants_config(additional_participants_files)
```
5.Finally, controller.start_nodes_docker is called to start a docker-compose network with all the participants.
```python
        if self.simulation:
            self.start_nodes_docker()
        else:
            logging.info("Simulation mode is disabled, waiting for nodes to start...")
```
# controller.start_nodes_docker
1.Setup `docker_compose_template`
```python
def start_nodes_docker(self):
        logging.info("Starting nodes using Docker Compose...")
        logging.info("env path: {}".format(self.env_path))

        docker_compose_template = textwrap.dedent(
            """
            services:
            {}
        """
        )

        participant_template = textwrap.dedent(
            """
            participant{}:
                image: fedstellar
                restart: no
                volumes:
                    - {}:/fedstellar
                extra_hosts:
                    - "host.docker.internal:host-gateway"
                ipc: host
                privileged: true
                command:
                    - /bin/bash
                    - -c
                    - |
                        ifconfig && echo '{} host.docker.internal' >> /etc/hosts && python3.11 /fedstellar/fedstellar/node_start.py {}
                networks:
                    fedstellar-net-scenario:
                        ipv4_address: {}
                    fedstellar-net-base:
        """
        )
        participant_template = textwrap.indent(participant_template, " " * 4)

        participant_gpu_template = textwrap.dedent(
            """
            participant{}:
                image: fedstellar-gpu
                environment:
                    - NVIDIA_DISABLE_REQUIRE=true
                restart: no
                volumes:
                    - {}:/fedstellar
                extra_hosts:
                    - "host.docker.internal:host-gateway"
                ipc: host
                privileged: true
                command:
                    - /bin/bash
                    - -c
                    - |
                        ifconfig && echo '{} host.docker.internal' >> /etc/hosts && python3.11 /fedstellar/fedstellar/node_start.py {}
                deploy:
                    resources:
                        reservations:
                            devices:
                                - driver: nvidia
                                  count: all
                                  capabilities: [gpu]
                networks:
                    fedstellar-net-scenario:
                        ipv4_address: {}
                    fedstellar-net-base:
        """
        )
        participant_gpu_template = textwrap.indent(participant_gpu_template, " " * 4)

        network_template = textwrap.dedent(
            """
            networks:
                fedstellar-net-scenario:
                    name: fedstellar-net-scenario
                    driver: bridge
                    ipam:
                        config:
                            - subnet: {}
                              gateway: {}     
                fedstellar-net-base:
                    name: fedstellar-net-base
                    external: true
        """
        )
```
2. Generate the Docker Compose file dynamically
```python
        # Generate the Docker Compose file dynamically
        services = ""
        self.config.participants.sort(key=lambda x: x["device_args"]["idx"])
        for node in self.config.participants:
            idx = node["device_args"]["idx"]
            path = f"/fedstellar/app/config/{self.scenario_name}/participant_{idx}.json"
            logging.info("Starting node {} with configuration {}".format(idx, path))
            logging.info(
                "Node {} is listening on ip {}".format(idx, node["network_args"]["ip"])
            )
            # Add one service for each participant
            if node["device_args"]["accelerator"] == "gpu":
                logging.info("Node {} is using GPU".format(idx))
                services += participant_gpu_template.format(
                    idx,
                    self.root_path,
                    self.network_gateway,
                    path,
                    node["network_args"]["ip"],
                )
            else:
                logging.info("Node {} is using CPU".format(idx))
                services += participant_template.format(
                    idx,
                    self.root_path,
                    self.network_gateway,
                    path,
                    node["network_args"]["ip"],
                )
        docker_compose_file = docker_compose_template.format(services)
        docker_compose_file += network_template.format(
            self.network_subnet, self.network_gateway
        )
        # Write the Docker Compose file in config directory
        with open(f"{self.config_dir}/docker-compose.yml", "w") as f:
            f.write(docker_compose_file)
```
3. docker compose up here
```python
        # Change log and config directory in dockers to /fedstellar/app, and change controller endpoint
        for node in self.config.participants:
            # Print the configuration of the node
            node["tracking_args"]["log_dir"] = "/fedstellar/app/logs"
            node["tracking_args"][
                "config_dir"
            ] = f"/fedstellar/app/config/{self.scenario_name}"
            node["tracking_args"][
                "model_dir"
            ] = f"/fedstellar/app/models/{self.scenario_name}"
            node["scenario_args"]["controller"] = "fedstellar-frontend"

            # Write the config file in config directory
            with open(
                f"{self.config_dir}/participant_{node['device_args']['idx']}.json", "w"
            ) as f:
                json.dump(node, f, indent=4)
        # Start the Docker Compose file, catch error if any
        try:
            subprocess.check_call(
                [
                    "docker",
                    "compose",
                    "-f",
                    f"{self.config_dir}/docker-compose.yml",
                    "up",
                    "--build",
                    "-d",
                ]
            )
        except subprocess.CalledProcessError as e:
            logging.error(
                "Docker Compose failed to start, please check if Docker Compose is installed (https://docs.docker.com/compose/install/) and Docker Engine is running."
            )
            raise e
```
When the docker compose network is up, each participants service starts running `/fedstellar/fedstellar/node_start.py`

# node_start
`main` in node_start.py will be executed. `main` will setup configuration of a paricular participant and `node.run()`.




