# Azure Machine Learning Automation

## Automation PowerShell script example for automating Azure Machine Learning experiments.

### This repository contains a sample PowerShell script made by utilizing Azure Machine Learning PowerShell module.

_Link to module : https://github.com/hning86/azuremlps _

This walk-through is based on a Machine learning experiment in Azure Machine Learning Workspace as follows: 

1. The experiment already exists in an existing Azure Machine Learning workspace.
2. The experiment has the necessary data sets and machine learning models in the workspace.
3. The experiment also has input and output nodes which fetch and push data into SQL server database respectively.
4. It is required to deploy this experiment to another resource group having a different Azure Machine Learning workspace in the same or different Azure subscription (provided the Azure service principal has access to both Azure subscriptions).

With the use of the sample script one can achieve the following

1. Deploy existing Azure Machine Learning experiments from one workspace to another.
2. Import data sets and models alongwith the experiment metadata.
3. As the SQL nodes in the experiment need to be authenticated, the same cannot be automated but is implemented through a 4 minutes time-out halt of the script so that the user can go to AML workspace, authenticate the nodes and once the same is done, the script will resume execution.
5. Run the experiment to test if everything works.
6. On successful execution publish the experiment as a web service for client applications to consume the same.

