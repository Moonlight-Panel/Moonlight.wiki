Is moonlight a fork of pterodactyl?
> No. Moonlight is a complete own panel even written in a different programming language

Can i migrate from pterodactyl?
> Yes. We have a migration tool to seamlessly migrate from pterodactyl 

Do i need to install a webserver in order to use moonlight?
> No. Moonlight comes with Kestrel, the asp.net web server, integrated in its binary. A webserver should not even run on the server when you want to use moonlight default ports

Does moonlight support WHMCS?
> No. WHMCS is a old and unperformant software we do not want to support. Moonlight has a integeated subscription system in v1b and a complete store system in v2 so there is no need for whmcs

How do i create an admin account?
> You need to register within 15 minutes on a fresh instance to get an admin account

Where is the config file and resources located?
> On a standard instance of moonlight all data is in the docker volume called "moonlight". The volume is in `/var/lib/docker/volumes/moonlight/_data`. So the config file is located at `/var/lib/docker/volumes/moonlight/_data/configs/config.json`

How to restart moonlight?
> If you change a config option or change something simular thing you need to restart the moonlight container. You can do that by executing following command: `docker restart moonlight`

