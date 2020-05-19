## First, install depends

```
# this will help you install:golang etcd redis nodejs nats, you can comment some line if you need.
./scripts/installDeps.sh
```
## Make cert.pem and key.pem
```
./scripts/makeKey.sh
```
## Run all modules
```
./scripts/allStart.sh
#you can see three process called biz|sfu|islb by ps:
#ps -ef|grep ion

```
