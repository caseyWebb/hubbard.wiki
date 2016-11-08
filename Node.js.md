__start__
```bash
export NODE_ENV = 'production'

npm install

forever --pidFile app.pid index.js >> $LOG 2>&1
```

__stop__
```bash
# "|| true" prevents non-zero exit code
#
# e.g. if forever fails to stop the process
# b/c it's not running

forever stop index.js || true
```