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




Other than `-s` or `--stop` or `--stop nodes` is provided, Controller(args).start() will be executed.

# Controller

