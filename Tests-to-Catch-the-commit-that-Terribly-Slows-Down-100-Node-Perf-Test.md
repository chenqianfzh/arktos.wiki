On 12/16/2020, the 100-node perf-test on branch https://github.com/CentaurusInfra/arktos/tree/scale-out-poc, became unbearly slow. Usually it costs 10-20 minutes, yet it did not finish after 90 minutes that day. Tests were run based on different commits to identify the breaking commit. Here I share the summary of the test.

Test Machine: Sonyadev4

Environment Setting:
export MASTER_DISK_SIZE=200GB MASTER_ROOT_DISK_SIZE=200GB KUBE_GCE_ZONE=us-central1-b MASTER_SIZE=n1-highmem-32 NODE_SIZE=n1-highmem-16 NUM_NODES=2 NODE_DISK_SIZE=200GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX} ENABLE_KCM_LEADER_ELECT=false SHARE_PARTITIONSERVER=false LOGROTATE_FILES_MAX_COUNT=10 LOGROTATE_MAX_SIZE=200M TEST_CLUSTER_LOG_LEVEL=--v=2 APISERVERS_EXTRA_NUM=0 WORKLOADCONTROLLER_EXTRA_NUM=0 ETCD_EXTRA_NUM=0 KUBEMARK_NUM_NODES=100 SCALEOUT_CLUSTER=true SCALEOUT_CLUSTER_TWO_TPS=true 

Complete Perf-Test Logs: Sonyadev4: /home/cloudshare/regression-check 

### Test based on commit 24dc19c5fb8d9bc776e970f7891f6fb3ce0a4747 (fix haproxy.cfg to handle 32 cpus (#868))

Test Result: Success

Total Time Cost: 15 mins

The timestamp of each Step:
```
I1216 22:54:51.079465   11501 simple_test_executor.go:135] Step "Starting measurements" started
I1216 22:54:51.094630   11501 simple_test_executor.go:162] Step "Starting measurements" ended
I1216 22:54:51.094641   11501 simple_test_executor.go:135] Step "Starting saturation pod measurements" started
I1216 22:54:51.195026   11501 simple_test_executor.go:162] Step "Starting saturation pod measurements" ended
I1216 22:54:51.195060   11501 simple_test_executor.go:135] Step "Creating saturation pods" started
I1216 22:54:51.400337   11501 simple_test_executor.go:162] Step "Creating saturation pods" ended
I1216 22:54:51.400365   11501 simple_test_executor.go:135] Step "Collecting saturation pod measurements" started
I1216 23:05:30.935966   11501 simple_test_executor.go:162] Step "Collecting saturation pod measurements" ended
I1216 23:05:31.044984   11501 simple_test_executor.go:135] Step "Starting latency pod measurements" started
I1216 23:05:31.145400   11501 simple_test_executor.go:162] Step "Starting latency pod measurements" ended
I1216 23:05:31.145433   11501 simple_test_executor.go:135] Step "Creating latency pods" started
I1216 23:07:11.253269   11501 simple_test_executor.go:162] Step "Creating latency pods" ended
I1216 23:07:11.253302   11501 simple_test_executor.go:135] Step "Waiting for latency pods to be running" started
I1216 23:07:16.389876   11501 simple_test_executor.go:162] Step "Waiting for latency pods to be running" ended
I1216 23:07:16.389884   11501 simple_test_executor.go:135] Step "Deleting latency pods" started
I1216 23:08:56.495138   11501 simple_test_executor.go:162] Step "Deleting latency pods" ended
I1216 23:08:56.495166   11501 simple_test_executor.go:135] Step "Waiting for latency pods to be deleted" started
I1216 23:09:15.993735   11501 simple_test_executor.go:162] Step "Waiting for latency pods to be deleted" ended
I1216 23:09:15.993745   11501 simple_test_executor.go:135] Step "Collecting pod startup latency" started
I1216 23:09:16.099977   11501 simple_test_executor.go:162] Step "Collecting pod startup latency" ended
I1216 23:09:16.099991   11501 simple_test_executor.go:135] Step "Deleting saturation pods" started
I1216 23:09:16.303428   11501 simple_test_executor.go:162] Step "Deleting saturation pods" ended
I1216 23:09:16.303459   11501 simple_test_executor.go:135] Step "Waiting for saturation pods to be deleted" started
I1216 23:09:56.342740   11501 simple_test_executor.go:162] Step "Waiting for saturation pods to be deleted" ended
I1216 23:09:56.342749   11501 simple_test_executor.go:135] Step "Collecting measurements" started
I1216 23:09:57.070311   11501 simple_test_executor.go:162] Step "Collecting measurements" ended

```


### Test based on commit 24dc19c5fb8d9bc776e970f7891f6fb3ce0a4747 (fix haproxy.cfg to handle 32 cpus (#868)) plus PR 865/871/874 ( the commits cherry-picked from master branches)

Test Result: Success

Total Time Cost: 12 mins

The timestamp of each Step:
```
I1217 01:00:08.983660   16280 simple_test_executor.go:135] Step "Starting measurements" started
I1217 01:00:08.998936   16280 simple_test_executor.go:162] Step "Starting measurements" ended
I1217 01:00:08.998948   16280 simple_test_executor.go:135] Step "Starting saturation pod measurements" started
I1217 01:00:09.099331   16280 simple_test_executor.go:162] Step "Starting saturation pod measurements" ended
I1217 01:00:09.099362   16280 simple_test_executor.go:135] Step "Creating saturation pods" started
I1217 01:00:09.305451   16280 simple_test_executor.go:162] Step "Creating saturation pods" ended
I1217 01:00:09.305492   16280 simple_test_executor.go:135] Step "Collecting saturation pod measurements" started
I1217 01:02:45.581458   16280 simple_test_executor.go:162] Step "Collecting saturation pod measurements" ended
I1217 01:02:45.745344   16280 simple_test_executor.go:135] Step "Starting latency pod measurements" started
I1217 01:02:45.845796   16280 simple_test_executor.go:162] Step "Starting latency pod measurements" ended
I1217 01:02:45.845842   16280 simple_test_executor.go:135] Step "Creating latency pods" started
I1217 01:04:25.951012   16280 simple_test_executor.go:162] Step "Creating latency pods" ended
I1217 01:04:25.951043   16280 simple_test_executor.go:135] Step "Waiting for latency pods to be running" started
I1217 01:04:45.850195   16280 simple_test_executor.go:162] Step "Waiting for latency pods to be running" ended
I1217 01:04:45.850203   16280 simple_test_executor.go:135] Step "Deleting latency pods" started
I1217 01:06:25.954397   16280 simple_test_executor.go:162] Step "Deleting latency pods" ended
I1217 01:06:25.954434   16280 simple_test_executor.go:135] Step "Waiting for latency pods to be deleted" started
I1217 01:06:44.853609   16280 simple_test_executor.go:162] Step "Waiting for latency pods to be deleted" ended
I1217 01:06:44.853618   16280 simple_test_executor.go:135] Step "Collecting pod startup latency" started
I1217 01:06:44.978017   16280 simple_test_executor.go:162] Step "Collecting pod startup latency" ended
I1217 01:06:44.978029   16280 simple_test_executor.go:135] Step "Deleting saturation pods" started
I1217 01:06:45.182159   16280 simple_test_executor.go:162] Step "Deleting saturation pods" ended
I1217 01:06:45.182186   16280 simple_test_executor.go:135] Step "Waiting for saturation pods to be deleted" started
I1217 01:12:02.650990   16280 simple_test_executor.go:162] Step "Waiting for saturation pods to be deleted" ended
I1217 01:12:02.650999   16280 simple_test_executor.go:135] Step "Collecting measurements" started
I1217 01:12:03.363041   16280 simple_test_executor.go:162] Step "Collecting measurements" ended

```

### Test based on commit 24dc19c5fb8d9bc776e970f7891f6fb3ce0a4747 (fix haproxy.cfg to handle 32 cpus (#868)) plus PR 865/871/874 ( the commits cherry-picked from master branches) plus PR 869 (Point NPD to Resource master URL instead of proxy)

Test Result: Success

Total Time Cost: 15 mins

The timestamp of each Step:
```
I1217 02:35:17.220301   17226 simple_test_executor.go:135] Step "Starting measurements" started
I1217 02:35:17.236441   17226 simple_test_executor.go:162] Step "Starting measurements" ended
I1217 02:35:17.236451   17226 simple_test_executor.go:135] Step "Starting saturation pod measurements" started
I1217 02:35:17.336743   17226 simple_test_executor.go:162] Step "Starting saturation pod measurements" ended
I1217 02:35:17.336772   17226 simple_test_executor.go:135] Step "Creating saturation pods" started
I1217 02:35:17.543392   17226 simple_test_executor.go:162] Step "Creating saturation pods" ended
I1217 02:35:17.543421   17226 simple_test_executor.go:135] Step "Collecting saturation pod measurements" started
I1217 02:46:01.631420   17226 simple_test_executor.go:162] Step "Collecting saturation pod measurements" ended
I1217 02:46:01.750705   17226 simple_test_executor.go:135] Step "Starting latency pod measurements" started
I1217 02:46:01.851073   17226 simple_test_executor.go:162] Step "Starting latency pod measurements" ended
I1217 02:46:01.851108   17226 simple_test_executor.go:135] Step "Creating latency pods" started
I1217 02:47:41.955993   17226 simple_test_executor.go:162] Step "Creating latency pods" ended
I1217 02:47:41.956040   17226 simple_test_executor.go:135] Step "Waiting for latency pods to be running" started
I1217 02:47:47.101981   17226 simple_test_executor.go:162] Step "Waiting for latency pods to be running" ended
I1217 02:47:47.101988   17226 simple_test_executor.go:135] Step "Deleting latency pods" started
I1217 02:49:27.196605   17226 simple_test_executor.go:162] Step "Deleting latency pods" ended
I1217 02:49:27.196633   17226 simple_test_executor.go:135] Step "Waiting for latency pods to be deleted" started
I1217 02:49:46.097518   17226 simple_test_executor.go:162] Step "Waiting for latency pods to be deleted" ended
I1217 02:49:46.097526   17226 simple_test_executor.go:135] Step "Collecting pod startup latency" started
I1217 02:49:46.215915   17226 simple_test_executor.go:162] Step "Collecting pod startup latency" ended
I1217 02:49:46.215927   17226 simple_test_executor.go:135] Step "Deleting saturation pods" started
I1217 02:49:46.422481   17226 simple_test_executor.go:162] Step "Deleting saturation pods" ended
I1217 02:49:46.422516   17226 simple_test_executor.go:135] Step "Waiting for saturation pods to be deleted" started
I1217 02:50:21.464979   17226 simple_test_executor.go:162] Step "Waiting for saturation pods to be deleted" ended
I1217 02:50:21.464988   17226 simple_test_executor.go:135] Step "Collecting measurements" started
I1217 02:50:22.193617   17226 simple_test_executor.go:162] Step "Collecting measurements" ended
```

### Test based on commit 24dc19c5fb8d9bc776e970f7891f6fb3ce0a4747 (fix haproxy.cfg to handle 32 cpus (#868)) plus PR 865/871/874 ( the commits cherry-picked from master branches) plus PR 869 (Point NPD to Resource master URL instead of proxy), comparing to the last test run.

Test Result: Success

Total Time Cost: 15 mins

The timestamp of each Step:
```
I1217 02:35:17.220301   17226 simple_test_executor.go:135] Step "Starting measurements" started
I1217 02:35:17.236441   17226 simple_test_executor.go:162] Step "Starting measurements" ended
I1217 02:35:17.236451   17226 simple_test_executor.go:135] Step "Starting saturation pod measurements" started
I1217 02:35:17.336743   17226 simple_test_executor.go:162] Step "Starting saturation pod measurements" ended
I1217 02:35:17.336772   17226 simple_test_executor.go:135] Step "Creating saturation pods" started
I1217 02:35:17.543392   17226 simple_test_executor.go:162] Step "Creating saturation pods" ended
I1217 02:35:17.543421   17226 simple_test_executor.go:135] Step "Collecting saturation pod measurements" started
I1217 02:46:01.631420   17226 simple_test_executor.go:162] Step "Collecting saturation pod measurements" ended
I1217 02:46:01.750705   17226 simple_test_executor.go:135] Step "Starting latency pod measurements" started
I1217 02:46:01.851073   17226 simple_test_executor.go:162] Step "Starting latency pod measurements" ended
I1217 02:46:01.851108   17226 simple_test_executor.go:135] Step "Creating latency pods" started
I1217 02:47:41.955993   17226 simple_test_executor.go:162] Step "Creating latency pods" ended
I1217 02:47:41.956040   17226 simple_test_executor.go:135] Step "Waiting for latency pods to be running" started
I1217 02:47:47.101981   17226 simple_test_executor.go:162] Step "Waiting for latency pods to be running" ended
I1217 02:47:47.101988   17226 simple_test_executor.go:135] Step "Deleting latency pods" started
I1217 02:49:27.196605   17226 simple_test_executor.go:162] Step "Deleting latency pods" ended
I1217 02:49:27.196633   17226 simple_test_executor.go:135] Step "Waiting for latency pods to be deleted" started
I1217 02:49:46.097518   17226 simple_test_executor.go:162] Step "Waiting for latency pods to be deleted" ended
I1217 02:49:46.097526   17226 simple_test_executor.go:135] Step "Collecting pod startup latency" started
I1217 02:49:46.215915   17226 simple_test_executor.go:162] Step "Collecting pod startup latency" ended
I1217 02:49:46.215927   17226 simple_test_executor.go:135] Step "Deleting saturation pods" started
I1217 02:49:46.422481   17226 simple_test_executor.go:162] Step "Deleting saturation pods" ended
I1217 02:49:46.422516   17226 simple_test_executor.go:135] Step "Waiting for saturation pods to be deleted" started
I1217 02:50:21.464979   17226 simple_test_executor.go:162] Step "Waiting for saturation pods to be deleted" ended
I1217 02:50:21.464988   17226 simple_test_executor.go:135] Step "Collecting measurements" started
I1217 02:50:22.193617   17226 simple_test_executor.go:162] Step "Collecting measurements" ended
```


### Test based on commit f3f9240867372e67c9430decf167f905123b63cd 

The tests has PR 877/875 (which are identifed as the breaking change) and PR 872 (which automates some config in haproxy, which was verified manually before).

Test Result: Very Very Slow

Total Time Cost: Terminated after the issue was identified

The timestamp of steps finished before being terminated:

```
I1217 04:06:20.576798    1516 simple_test_executor.go:135] Step "Starting measurements" started
I1217 04:06:20.592281    1516 simple_test_executor.go:162] Step "Starting measurements" ended
I1217 04:06:20.592298    1516 simple_test_executor.go:135] Step "Starting saturation pod measurements" started
I1217 04:06:20.692784    1516 simple_test_executor.go:162] Step "Starting saturation pod measurements" ended
I1217 04:06:20.692810    1516 simple_test_executor.go:135] Step "Creating saturation pods" started
I1217 04:06:20.898524    1516 simple_test_executor.go:162] Step "Creating saturation pods" ended
I1217 04:06:20.898554    1516 simple_test_executor.go:135] Step "Collecting saturation pod measurements" started
I1217 04:26:20.761927    1516 simple_test_executor.go:162] Step "Collecting saturation pod measurements" ended
I1217 04:26:20.875961    1516 simple_test_executor.go:135] Step "Starting latency pod measurements" started
I1217 04:26:20.976306    1516 simple_test_executor.go:162] Step "Starting latency pod measurements" ended
I1217 04:26:20.976335    1516 simple_test_executor.go:135] Step "Creating latency pods" started
I1217 04:28:01.073747    1516 simple_test_executor.go:162] Step "Creating latency pods" ended
I1217 04:28:01.073772    1516 simple_test_executor.go:135] Step "Waiting for latency pods to be running" started
```

### Test based on commit d045d9e89439774e7c98e8c879fd6aba74c2b86b ( it reverts the breaking commit)

Test Result: Success.

Total Time Cost: 12 mins

The timestamp of each Step:
```
I1217 05:50:10.587530    1143 simple_test_executor.go:135] Step "Starting measurements" started
I1217 05:50:10.603441    1143 simple_test_executor.go:162] Step "Starting measurements" ended
I1217 05:50:10.603449    1143 simple_test_executor.go:135] Step "Starting saturation pod measurements" started
I1217 05:50:10.703995    1143 simple_test_executor.go:162] Step "Starting saturation pod measurements" ended
I1217 05:50:10.704022    1143 simple_test_executor.go:135] Step "Creating saturation pods" started
I1217 05:50:10.909645    1143 simple_test_executor.go:162] Step "Creating saturation pods" ended
I1217 05:50:10.909687    1143 simple_test_executor.go:135] Step "Collecting saturation pod measurements" started
I1217 05:52:47.535469    1143 simple_test_executor.go:162] Step "Collecting saturation pod measurements" ended
I1217 05:52:47.641346    1143 simple_test_executor.go:135] Step "Starting latency pod measurements" started
I1217 05:52:47.741688    1143 simple_test_executor.go:162] Step "Starting latency pod measurements" ended
I1217 05:52:47.741729    1143 simple_test_executor.go:135] Step "Creating latency pods" started
I1217 05:54:27.833127    1143 simple_test_executor.go:162] Step "Creating latency pods" ended
I1217 05:54:27.833164    1143 simple_test_executor.go:135] Step "Waiting for latency pods to be running" started
I1217 05:54:47.688972    1143 simple_test_executor.go:162] Step "Waiting for latency pods to be running" ended
I1217 05:54:47.688980    1143 simple_test_executor.go:135] Step "Deleting latency pods" started
I1217 05:56:27.780920    1143 simple_test_executor.go:162] Step "Deleting latency pods" ended
I1217 05:56:27.780953    1143 simple_test_executor.go:135] Step "Waiting for latency pods to be deleted" started
I1217 05:56:45.677490    1143 simple_test_executor.go:162] Step "Waiting for latency pods to be deleted" ended
I1217 05:56:45.677498    1143 simple_test_executor.go:135] Step "Collecting pod startup latency" started
I1217 05:56:45.786011    1143 simple_test_executor.go:162] Step "Collecting pod startup latency" ended
I1217 05:56:45.786031    1143 simple_test_executor.go:135] Step "Deleting saturation pods" started
I1217 05:56:45.989967    1143 simple_test_executor.go:162] Step "Deleting saturation pods" ended
I1217 05:56:45.990008    1143 simple_test_executor.go:135] Step "Waiting for saturation pods to be deleted" started
I1217 06:02:04.082696    1143 simple_test_executor.go:162] Step "Waiting for saturation pods to be deleted" ended
I1217 06:02:04.082709    1143 simple_test_executor.go:135] Step "Collecting measurements" started
I1217 06:02:04.901248    1143 simple_test_executor.go:162] Step "Collecting measurements" ended
```

