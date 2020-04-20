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
Rebuild the module and run:
```
./scripts/bizStart.sh
```

## How to develop and debug the js demo
### Step 1:
Stop the module, like:
```
./scripts/webStop.sh
```
and check this node process is stopped
```
ps -ef|grep node
```
You can modify the js code then
```
sdk/js/src
sdk/js/demo
```
### Step 2:
Rebuild the web demo and run:
```
./scripts/webStart.sh
```
