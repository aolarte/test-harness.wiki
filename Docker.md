## Bash into container

    docker exec -i -t container-name /bin/bash

## Run full Ubuntu

    docker run --name bash ubuntu-upstart:14.04 /sbin/init
    docker exec -i -t bash /bin/bash
    
