**## Welcome to the azure wiki!**

From Powershell: 

Connect-AzAccount

Log in to the browser as stated. 
[create RG] 
az group create --name myResourceGroup --location eastus

az group delete --name ExampleResourceGroup

We highly recommend that you ## **place each workload in an availability** set to avoid having a single point of failure in your VM architecture.

[create a new vm]
az vm create \
    --resource-group name \
    --name myVM \
    --image win2016datacenter \
    --admin-username administrator