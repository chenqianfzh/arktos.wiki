Use your knowledge to set the confgiuration about the node size, machine time, etc. This is just what I did, FYI.


1.
```
 export MASTER_ROOT_DISK_SIZE=100GB MASTER_DISK_SIZE=200GB KUBE_GCE_ZONE=us-west1-b MASTER_SIZE=n1-highmem-32 NODE_SIZE=n1-highmem-8 NUM_NODES=2 NODE_DISK_SIZE=200GB KUBE_GCE_NETWORK=qianc-arktos GOPATH=$HOME/go KUBE_GCE_ENABLE_IP_ALIASES=true KUBE_GCE_PRIVATE_CLUSTER=true CREATE_CUSTOM_NETWORK=true KUBE_GCE_INSTANCE_PREFIX=qianc-arktos APISERVERS_EXTRA_NUM=0 SCALEOUT_CLUSTER=true SCALEOUT_CLUSTER_TWO_TPS=true SCALEOUT_TEST_TENANT=[TestTenantName]
```

2. start admin cluster
```
./cluster/kube-up.sh
```

3. start kubemark cluster
```
./test/kubemark/start-kubemark.sh
```

4. scale out the hollow nodes

[desired_num] should be a multiple of 100.
```
./_output/dockerized/bin/linux/amd64/kubectl scale replicationcontroller hollow-node -n kubemark --replicas=[desired_num]
```

5. Manually create a kubeconfig to talk to TP1 directly
```
cp ./test/kubemark/resources/kubeconfig.kubemark-tp-1 ./test/kubemark/resources/kubeconfig.kubemark-tp-1-direct
```

then update the 'Server' section in ./test/kubemark/resources/kubeconfig.kubemark-tp-1-direct to talk to http://[tp1_IP]:8080

6.  Manually create a kubeconfig to talk to TP2 directly
```
cp ./test/kubemark/resources/kubeconfig.kubemark-tp-2 ./test/kubemark/resources/kubeconfig.kubemark-tp-2-direct
```

then update the 'Server' section in ./test/kubemark/resources/kubeconfig.kubemark-tp-2-direct to talk to http://[tp2_IP]:8080

7. Manually create the test tenant in TP1/TP2 directly

if the first letter of [TestTenantName] is a-m:
```
./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-tp-1-direct create tenant [TestTenantName]
```

if the first letter of [TestTenantName] is n-z:
```
./_output/dockerized/bin/linux/amd64/kubectl --kubeconfig=./test/kubemark/resources/kubeconfig.kubemark-tp-2-direct create tenant [TestTenantName]
```
Num
8.Run desnity Perf tests
```
SCALEOUT_TEST_TENANT=[TestTenantName] perf-tests/clusterloader2/run-e2e.sh --nodes=[Node_Num] --provider=kubemark --kubeconfig=~/go/src/k8s.io/arktos/test/kubemark/resources/kubeconfig.kubemark-tp-1 --report-dir=~/perf-logs --testconfig=testing/density/config.yaml --testoverrides=./testing/experiments/use_simple_latency_query.yaml 2>&1 | tee ~/perf-logs/perf-run-$(date +"%m-%d-%T").log
```