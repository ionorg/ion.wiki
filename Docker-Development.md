## How to use

Docker commands require the ionnet docker network

First run:

```
docker network create ionnet
```

### Deployment

#### 1. Clone

```
git clone https://github.com/pion/ion
```

#### 2. Setup

Firstly pull images. Skip this command if you want build images locally

```
docker-compose pull
```

#### 3. Run

```
docker-compose up
```

#### 4. Expose Ports

(Skip if only exposing locally)

Ensure the following ports are exposed or forwarded.

```
5000-5200/udp
```

#### 5. Chat

Head over to [Ion Web App](https://github.com/pion/ion-app-web) to bring up the front end.

The web app repo also contains examples of exposing the ion biz websocket via reverse proxy with automatic SSL.




### Advanced Config
Using the ion-web-app is the best supported method for out of the box ssl.

However if you are using with a custom frontend or need biz to provide ssl 
- enable the cert config in `configs/docker/biz.toml`
- Add your certs in `configs/certs`
 