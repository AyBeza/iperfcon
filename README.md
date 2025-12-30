<img alt="Rook" src="media/iperf-logo.png" width="20%" height="20%">

# iperfcon
iperfcon is made for a testing process of SDN network done by Openshift/Kubernetes bandwidth (*I need a clarification to verify that this is the intent of the app)
iperf-client is working with the iperf-server container and outputs 
after running a GET command in the ipref-client, iperf3 outputs a summery 
it creates a route using the right values

we can use it for several use cases:

- network bandwidth within the worker
- network bandwidth between 2 workers
- network bandwidth between a Worker and and external Server

## Deploying iperfcon
there are 3 ways in which we can deploy the iperfcon containers 

- Manually
- Using Ansible
- Using an operator

### Manually 
The usage of the containers is very simple.

First we need to build a namespace for the containers:

    # oc new-project iperf

Clone the github to our current working directory

    # git clone https://github.com/ooichman/iperfcon.git

Switch to the new namespace (if not already done)

    # oc project iperf

Now we will run the rollout for both Deployments

The iperf-server container has 2 environment variables through which we can run in the deployment:

   - IPERF_PROTOCOL - choose between tcp and udp (default: tcp)
   - IPERF_PORT - choose the port on which the iperf server will listen upon (default: 5001) (*this is very unclear - is it possible you actually wanted to say that the user can choose a port to which the server will connect in order to start gathering information?)

    # oc create -f iperfcon/iperf-server/pod-deployment-antiaffinity.yaml

Now we are ready to start deploying the iperf-client 

    # oc create -f iperfcon/iperf-client/pod-deployment-antiaffinity.yaml

Services deployment

    # oc create -f iperfcon/iperf-client/service.yaml
    # oc create -f iperfcon/iperf-server/service.yaml

Route deployment

    # oc create -f iperfcon/iperf-client/route.yaml

#### Interval

In order to start ruuning checks in an interval and obtaining the output from the **logs deploy** iperf-check, (unclear)

first we'll edit the deployment YAML and make sure all the values are in place :

    # vi iperfcon/iperf-check/pod-deployment.yaml

Once we are done with the setting the values, we can run the deployment :

    # oc create -f iperfcon/iperf-check/pod-deployment.yaml

#### exporter

another way of getting the result is running the exporter pod and then have prometheus obtaioning 
the result through the expoter:

    # oc create -f iperfcon/iperf-exportedr/pod-deployment.yaml

Later we can create a service and a route for the iperf-exporter:

    # oc create -f iperfcon/iperf-exporter/service.yaml
    # oc create -f iperfcon/iperf-exporter/route.yaml

### Avilability 

Now we'll make sure the pods are deployed as expected:

    # oc get pods -n iperf -o wide

### Ansible

Using Ansible for deployment streamlines the process , all we need to do is run the playbook from a station
connected to the OpenShift/Kuberenetes cluster

First we need to clone the repo 

    # git clone https://github.com/ooichman/iperfcon.git

Next we will run the Ansible playbook from it's parent directory:

    # cd iperfconf/Ansible
    # ansible-playbook -i inventory main.yaml

Once the playbook is completed, make sure the pods are deployed as expected:

    # oc get pods -n iperf -o wide

### Operator

Will be modified in the near future ...

## How to Use it
Now we will run the curl command to the route to get the results:

    # curl -X GET \
    http://iperf-client-router/iperf/api.cgi?server=iperf-server-service,port=5001,type=log,warnging=5000,critical=3000,format=M

The RESTAPI only expect a GET request with the following values :

- Server: the iperf-server service IP address or name
- Port: the port you are using on the iperf-server (the default is 5001)
- Type: the type of output you want to see, which can be either "html" , "json" or "logs" (lowercap latters ONLY!!)
- Format: the output format of bits we would want to see (K,M,G,T,k,m,g,t) 
- Warnging: the value for which the query will return "warnging" in case the output is less then the given value and higher
then the value "critical"
- Critical: the value for which the query will return "critical" in case the output is less then the given value

if you want to look at the results in a more designed output you can pipe it to jq

    # curl -X GET  \
      http://iperf-client-router/iperf/api.cgi?server=iperf-server-service,port=5001,type=json,format=M,critical=3000,warnging=5000 | \
      jq

