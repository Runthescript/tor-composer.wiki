# Tor-Composer Roadmap

I built this project to help showcase my skills with development. Best way I know is to find a problem and tackle it. I wanted to find an easy way for people to get their art/voice/project etc. out into the world. I looked for a way to easily deploy a static onion site. But nothing beginner friendly appeared. So I built this little repository to do just that. With it working just fine for the moment, there are improvements I would like to make in the future. 

## Lighten Project to a Single Image

This project currently utilizes two service containers. The goal is to reduce this to a single alpine image. This would remove the use of docker compose and allow users to docker run/stop/restart the container. 

Ultimately I would like this to be available to docker pull, add some environment variables and run from docker hub. I believe this would make access to this configuration even easier for many.

## Include Vanguards Package

Title says it all. Want to include vanguards to protect hosts further. This will require python's pip to be added to the alpine image along with its dependencies.

## Unix Sockets

Configuring the Nginx server to handle requests from tor over a Unix socket. This will eliminate network traffic over the host.

## Easy Connection of a Database

I would like to configure Nginx to have the ability to accept environment variables to connect a database with the project.

