## Docker compose

docker-compose -f server-compose.yml up -d

docker-compose -f agent-compose.yml up -d

## Docker

### Run bash in container
docker exec -i -t "unique_part_of_id" /bin/bash