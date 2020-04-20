## How to develop and debug server module
### Step 1:
Stop the module, like:
```
./scripts/bizStop.sh
```
and check biz is stopped
```
ps -ef|grep biz
```
You can modify the code then
### Step 2:
Rebuild the module, like:
go build ./cmd/biz/main.go -o biz
### Step 3:
Run!
```
./scripts/bizStart.sh
```
## How to develop and debug client app
