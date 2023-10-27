# Getting Started

## Using Docker
The Project is Setup so that it can easily be started via [Docker-Compose](https://docs.docker.com/get-docker/)
For the Startup simply type 
```
docker compose up
```

To Stop you may use `CTRL & C` or run
```
docker compose down
```

## Manually Testing Localy
It is also Possible to execute parts of it manually, without using Docker.

The Compleate System might not be easily accessible without Docker

### Frontend (nginx)
I Don't reccomend using nginx Localy for Testing.<br>
Instead you may use a Live Serve from your preferd IDE
For example:
- JetBrains Webstorm
- VS Code

### Database (postgres)
Just don't do that Locally without Docker...

### Backend (flask/python)
To Run this Locally you need a few things:
- python3.9 or newer
- flask
- flask-cors
- (at a later stage) psycopg2 (for the Database Connection)

First you need to have [Python](https://www.python.org/downloads/) installed.
To verify this type
```
python3 --version
```
_In case `python3` is not working for you, you can try with `python`_
_if that works on your system, simply replace `python3` with `python` for all following commands_

Now you must verify that you have at leaset version 3.9 Installed.
Example Output:
```
Python 3.10.12
```

Next you can install the requierd Libarys using pip
```
python3 -m pip install Flask
python3 -m pip install flask-cros
```

for the Database Connection you will likely require 
```
python3 -m pip install psycopg2
```

Now that the depedencys are satisfyed we can finnaly run the Backend
For Testing you may type in the `Frontend/scrips` Directory:
```
flask --app main run
```
This will Start Flask, being only accesible localy
