Once you have deployed your Kubernete Cluster you have to add a jovial namespace.

Then with the namespace created you only have to deploy the [yaml of jovial](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/hub/deploy-hub.yaml)

* Note: Make sure that the network specified in the yaml is the same as your jovial namespace.

As you can see in the yaml we use a docker registry to have ours docker image, including the jupyterhub image