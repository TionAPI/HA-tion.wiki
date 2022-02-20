Если вам не терпится перейти на arm64, то, увы, bluepy у вас работать не будет и его нужно собрать самим.

Предполагается что используется контейнераная (или supervisor) установка Home Assistant:
```bash
docker exec -it homeassistant bash
apk add make gcc musl-dev glib-dev
pip install -I bluepy
```