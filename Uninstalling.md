In order to uninstall moonlight, you need to run following commands. P
lease keep in mind that all your moonlight data will be deleted.

```bash
# Moonlight (beta/canary)
docker kill moonlight
docker rm moonlight
docker volume rm moonlight
docker image rm moonlightpanel/moonlight:beta
docker image rm moonlightpanel/moonlight:canary
rm -r /var/lib/docker/volumes/moonlight

# Moonlight internal db (if enabled in installer)
docker kill mlmysql
docker rm mlmysql
docker volume rm mlmysql
docker image prune
rm -r /var/lib/docker/volumes/mlmysql
```