# FAQ

Q1: Unable to connect http://localhost:8888

A1: The web server is provided by dreamview, so first check:

* After execute `bash scripts/bootstrap.sh` wait for one minutes, then check if dreamview process still running with ps/pgrep. 
* If it's not running, manually start dreamview with
`
gdb --args /apollo/bazel-bin/modules/dreamview/dreamview --flagfile=/apollo/modules/dreamview/conf/dreamview.conf 
`
and find the backtrace.
* If it's running, then check the logs under data/log/dreamview.[INFO, WARNING,ERROR], and make you are not access that address behind a firewall/proxy.


## [Other issues](https://github.com/ApolloAuto/apollo/issues)


