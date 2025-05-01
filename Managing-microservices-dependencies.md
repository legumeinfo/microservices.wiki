All of the microservices are implemented in Python. As such, there isn't "standard" tooling to manage dependencies. For reasons discussed in [this issue](https://github.com/legumeinfo/microservices/issues/53#issuecomment-1185980213), we generally use the `pip-compile` command from the [pip-tools package](https://github.com/jazzband/pip-tools/). This allows us to use the standard `requirements.txt` file as the lock file for each microservice's dependencies.

## Creating a `requirements.txt`

Although pip-tools supports the various config files you may use to specify the dependencies of a Python package, in the microservices we use the `setup.cfg` file. For example, when creating a new microservice, the dependencies may be listed in `setup.cfg` as follows:
```cfg
[options]
packages = find:
python_requires = >=3.7,<4
install_requires =
    aiohttp
    aiohttp-cors
    grpcio
    grpcio-tools
    redis
    uvloop
```
You can then generate the `requirements.txt` file by simply running:
```bash
$ pip-compile
```

## Updating a `requirements.txt`

When you want to update a microservice's dependencies, simply run:
```bash
$ pip-compile --upgrade
```
This will update all of the dependencies to the latest versions that satisfy the `setup.cfg` file.

See the [pip-tools documentation](https://pypi.org/project/pip-tools/) for more details, e.g. if you want to update one dependency at a time.