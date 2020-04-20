## How to start with ion?

### Local Deployment
#### 1. clone
```
git clone https://github.com/pion/ion
```

#### 2. run
Firstly pull images. Skip this command if you want build images locally
```
docker-compose pull
```

```
docker-compose up
```

#### 3. chat
Open this url with chrome

```
http://localhost:8080
```

### Online Deployment

#### 1. clone

```
git clone https://github.com/pion/ion
```

#### 2. set env

```
export WWW_URL=yourdomain
export ADMIN_EMAIL=yourname@yourdomain
```

#### 3. run

```
docker-compose up
```

#### 3. chat

Open this url with chrome

```
https://yourdomain:8080
```

### Docker Tips

The provided docker-compose works for deploying to open usage, and can also be used for local development. It also supports auto-generate of certificates via LetsEncrypt.

It accepts the following enviroment variables.

* `WWW_URL` -- Public URL if auto-generating certificates
* `ADMIN_EMAIL`  -- Email if auto-generating certificates

To run on `conference.pion.ly` you would run `WWW_URL=conference.pion.ly ADMIN_EMAIL=admin@pion.ly docker-compose up`

If `WWW_URL` is set you will access via `https://yourip:8080` OR `http://yourip:8080` if not running with TLS enabled.


