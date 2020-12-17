On 12/16/2020, the 100-node perf-test on branch https://github.com/CentaurusInfra/arktos/tree/scale-out-poc, became unbearly slow. Usually it costs 10-20 minutes, yet it did not finish after 90 minutes. Tests were run on differet commits to identify the breaking commit. 

Test Machine: Sonyadev4

Environment Setting:
export MASTER_DISK_SIZE=200GB MASTER_ROOT_DISK_SIZE=200GB KUBE_GCE_ZONE=us-central1-b MASTER_SIZE=n1-highmem-32 NODE_SIZE=n1-highmem-16 NUM_NODES=2 NODE_DISK_SIZE=200GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX} ENABLE_KCM_LEADER_ELECT=false SHARE_PARTITIONSERVER=false LOGROTATE_FILES_MAX_COUNT=10 LOGROTATE_MAX_SIZE=200M TEST_CLUSTER_LOG_LEVEL=--v=2 APISERVERS_EXTRA_NUM=0 WORKLOADCONTROLLER_EXTRA_NUM=0 ETCD_EXTRA_NUM=0 KUBEMARK_NUM_NODES=100 SCALEOUT_CLUSTER=true SCALEOUT_CLUSTER_TWO_TPS=true 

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

