This section describes the process of deploying the backend system to the Azure service.

Note: The project is not always deployed and running in Azure. It is hosted on the server of the Industrial Engineering faculty in the Technion, along with other system components.

Azure hosts a resource called WebApp service, which can host and run our backend on a live server.

In order to create a webapp service in azure, please refer to the following Microsoft [documentation](https://docs.microsoft.com/en-us/azure/app-service/environment/app-service-web-how-to-create-a-web-app-in-an-ase).

The deployment process itself was handled very easily using Azure Toolkit For IntelliJ (install [here](https://plugins.jetbrains.com/plugin/8053-azure-toolkit-for-intellij), or from within intelliJ itself, following [this](https://docs.microsoft.com/en-us/java/azure/intellij/azure-toolkit-for-intellij-installation) guide).

After installing the toolkit plugin, there should now be a small icon for Azure in the project's description, with a "Run on Web App" option: ![](images/run-on-web-app-menu.png)
