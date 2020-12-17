On 12/16/2020, the 100-node perf-test on branch https://github.com/CentaurusInfra/arktos/tree/scale-out-poc, became unbearly slow. Usually it costs 10-20 minutes, yet it did not finish after 90 minutes. Tests were run on differet commits to identify the breaking commit. 

Test Machine: Sonyadev4

Environment Setting:
export MASTER_DISK_SIZE=200GB MASTER_ROOT_DISK_SIZE=200GB KUBE_GCE_ZONE=us-central1-b MASTER_SIZE=n1-highmem-32 NODE_SIZE=n1-highmem-16 NUM_NODES=2 NODE_DISK_SIZE=200GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX} ENABLE_KCM_LEADER_ELECT=false SHARE_PARTITIONSERVER=false LOGROTATE_FILES_MAX_COUNT=10 LOGROTATE_MAX_SIZE=200M TEST_CLUSTER_LOG_LEVEL=--v=2 APISERVERS_EXTRA_NUM=0 WORKLOADCONTROLLER_EXTRA_NUM=0 ETCD_EXTRA_NUM=0 KUBEMARK_NUM_NODES=100 SCALEOUT_CLUSTER=true SCALEOUT_CLUSTER_TWO_TPS=true 

### Test based on commit 24dc19c5fb8d9bc776e970f7891f6fb3ce0a4747 (fix haproxy.cfg to handle 32 cpus (#868))
Test Result: Success
Total Time Cost:

The c

