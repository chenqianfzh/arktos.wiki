Use your knowledge to set the confgiuration about the node size, machine type, NUM_NODES, KUBEAMRK_NUM_NODES etc. This is just for your reference.

### 0. Build
```
make quick-release
```

### 1. Env var setup

For 100-node, I use
```
export RUN_PREFIX=[some-prefix-you-prefer]

export MASTER_SIZE=n1-highmem-32  NUM_NODES=2 KUBEMARK_NUM_NODES=100 

export MASTER_DISK_SIZE=200GB MASTER_ROOT_DISK_SIZE=200GB KUBE_GCE_ZONE=us-central1-b NODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=200GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX} ENABLE_KCM_LEADER_ELECT=false SHARE_PARTITIONSERVER=false LOGROTATE_FILES_MAX_COUNT=10 LOGROTATE_MAX_SIZE=200M TEST_CLUSTER_LOG_LEVEL=--v=2 APISERVERS_EXTRA_NUM=0 WORKLOADCONTROLLER_EXTRA_NUM=0 ETCD_EXTRA_NUM=0 CREATE_TEST_TENANTS=true SCALEOUT_CLUSTER=true SCALEOUT_CLUSTER_TWO_TPS=true 
```


For 1k node run, this is the setting I used
```
export RUN_PREFIX=[some-prefix-you-prefer]

export MASTER_SIZE=n1-highmem-32 NUM_NODES=12 KUBEMARK_NUM_NODES=1000 

export MASTER_ROOT_DISK_SIZE=500GB MASTER_DISK_SIZE=500GB KUBE_GCE_ZONE=us-west1-b NODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=300GB KUBE_GCE_NETWORK=${RUN_PREFIX} GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} APISERVERS_EXTRA_NUM=0  CREATE_TEST_TENANTS=true SCALEOUT_CLUSTER=true SCALEOUT_CLUSTER_TWO_TPS=true 

```

For 5k-node test, I use 
```
export RUN_PREFIX=[some-prefix-you-prefer]

export MASTER_SIZE=n1-highmem-96 NUM_NODES=55 KUBEMARK_NUM_NODES=5000 

export MASTER_DISK_SIZE=500GB MASTER_ROOT_DISK_SIZE=500GB KUBE_GCE_ZONE=us-central1-b MNODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=500GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true ETCD_QUOTA_BACKEND_BYTES=8589934592 TEST_CLUSTER_LOG_LEVEL=--v=2 ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false SHARE_PARTITIONSERVER=false APISERVERS_EXTRA_NUM=0 WORKLOADCONTROLLER_EXTRA_NUM=0 ETCD_EXTRA_NUM=0 LOGROTATE_FILES_MAX_COUNT=50 LOGROTATE_MAX_SIZE=200M KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX}  CREATE_TEST_TENANTS=true SCALEOUT_CLUSTER=true SCALEOUT_CLUSTER_TWO_TPS=true 

```

For 10k or 2 * 5k-node test, I use 
```
export RUN_PREFIX=[some-prefix-you-prefer]

export MASTER_SIZE=n1-highmem-96 NUM_NODES=100 KUBEMARK_NUM_NODES=10000 

export MASTER_DISK_SIZE=1000GB MASTER_ROOT_DISK_SIZE=1000GB KUBE_GCE_ZONE=us-central1-a MNODE_SIZE=n1-highmem-16 NODE_DISK_SIZE=1000GB GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true ETCD_QUOTA_BACKEND_BYTES=8589934592 TEST_CLUSTER_LOG_LEVEL=--v=2 ENABLE_KCM_LEADER_ELECT=false ENABLE_SCHEDULER_LEADER_ELECT=false SHARE_PARTITIONSERVER=false APISERVERS_EXTRA_NUM=0 WORKLOADCONTROLLER_EXTRA_NUM=0 ETCD_EXTRA_NUM=0 LOGROTATE_FILES_MAX_COUNT=50 LOGROTATE_MAX_SIZE=200M KUBE_GCE_INSTANCE_PREFIX=${RUN_PREFIX} KUBE_GCE_NETWORK=${RUN_PREFIX}  CREATE_TEST_TENANTS=true SCALEOUT_CLUSTER=true SCALEOUT_CLUSTER_TWO_TPS=true 

```

### 2. start admin cluster
```
./cluster/kube-up.sh
```

### 3. start kubemark cluster
```
./test/kubemark/start-kubemark.sh
```

### 4. Check the kubemark cluster is up

Check the number of hollow-nodes. The output of the following command should be Expected_node_num+2
```
./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-tp-1 get nodes | wc -l 
```

In case the number of the hollow nodes is different from desired, run the following command and wait the hollow nodes to be ready:
```
./_output/dockerized/bin/linux/amd64/kubectl scale replicationcontroller hollow-node -n kubemark --replicas=[desired_hollow_node_num]
```

Then verify the default test tenants are already created. 

```
./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark.tp-1.direct get tenant arktos
./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark.tp-2.direct get tenant zeta
```

### 5.Run some sanity tests

Here is what I usually run:
```
./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-tp-1 run sanitytest --image=nginx --tenant zeta

./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-tp-1 get namespaces --tenant zeta

./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-tp-1 get deployments --all-namespaces  --tenant zeta

./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-tp-1 scale  deployment sanitytest --replicas=3 --tenant zeta

./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-tp-1 get pods --all-namespaces  --tenant zeta

./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-tp-1 delete deployment sanitytest  --tenant zeta

./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-tp-1 get pods --all-namespaces  --tenant zeta
```

### 6. Run Perf-test
```
SCALEOUT_TEST_TENANT=[zeta or arktos] perf-tests/clusterloader2/run-e2e.sh --nodes=[Kubemark_Node_Num] --provider=kubemark --kubeconfig=~/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark-tp-1 --report-dir=~/perf-logs --testconfig=testing/density/config.yaml --testoverrides=./testing/experiments/use_simple_latency_query.yaml 2>&1 | tee ~/perf-logs/perf-run-$(date +"%m-%d-%T").log
```

To run two tenants in parallel:
```
SCALEOUT_TEST_TENANT=arktos ./perf-tests/clusterloader2/run-e2e.sh --nodes=100 --provider=kubemark --kubeconfig=/home/cloudshare/go/src/k8s.io/kubernetes/test/kubemark/resources/kubeconfig.kubemark.proxy.saved --report-dir=/home/cloudshare/logs/testarktos-run40  --testconfig=testing/density/config.yaml  > testArktos-run40.log  2>&1 &

SCALEOUT_TEST_TENANT=zeta ./perf-tests/clusterloader2/run-e2e.sh --nodes=100 --provider=kubemark --kubeconfig=/home/cloudshare/go/src/k8s.io/kubernetes/test/kubemark/resources/kubeconfig.kubemark.proxy2.saved --report-dir=/home/cloudshare/logs/testzeta-run20 --testconfig=testing/density/config.yaml  > testZeta-run20.log  2>&1 &
```