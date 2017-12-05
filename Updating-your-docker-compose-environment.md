When certain changes occur, you may need to update your local copy of the timings-docker repo and run certain commands:

1. **REBUILD ALL CONTAINERS - requires `git pull` and `docker-compose up --build`**
  - changes to https://github.com/Verkurkie/timings-docker/blob/master/kibana/Dockerfile
    - most likely increase in the version number of Kibana
  - changes to https://github.com/Verkurkie/timings-docker/blob/master/elasticsearch/Dockerfile
    - most likely increase in the version number of Elasticsearch
  - changes to any of the config files:
    - https://github.com/Verkurkie/timings-docker/blob/master/kibana/config/kibana.yml
    - https://github.com/Verkurkie/timings-docker/blob/master/elasticsearch/config/elasticsearch.yml
    - https://github.com/Verkurkie/timings-docker/blob/master/timings/config/.config.js

2. **REBUILD TIMINGS CONTAINER - requires `docker-compose up --build`**
  - Changes to the timings API @ https://github.com/godaddy/timings. When changes take place in that repo, the associated docker image `mverkerk/timings` will also be updated and you need to rebuild your environment.
    - See https://github.com/godaddy/timings and https://hub.docker.com/r/mverkerk/timings/tags/ for status

3. **RESTART CONTAINERS - requires `git pull` and `docker-compose up`**
  - changes to https://github.com/Verkurkie/timings-docker/blob/master/docker-compose.yml
    - not likely to change but if anything: the startup command for the timings service

4. **OTHER - requires `git pull` and additional action(s)**
  - changes to https://github.com/Verkurkie/timings-docker/blob/master/elasticsearch/import/import.py
    - You don't need to re-run the `docker-compose` command
    - Just run the `import.py` script with python (make sure you set all the right arguments for your environment)
    - **NOTE:** running the import script will overwrite your _original_ Kibana dashboards and visualizations but not any of your own.
