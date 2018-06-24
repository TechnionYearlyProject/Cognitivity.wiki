As written in [this](https://github.com/TechnionYearlyProject/Cognitivity/wiki/Development---Advisory-and-Coding-Standards) section, you are highly recommended to use the following tools. This developer installation guide is partly about these tools:
* [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* [Angular4](https://angular.io/guide/setup)
* [Java](https://java.com/en/download/)
* [IntelliJ](https://www.jetbrains.com/idea/download/#section=linux)
* [Visual studio code](https://code.visualstudio.com/Docs/setup/setup-overview)
* [MySQL](https://dev.mysql.com/downloads/installer/)
* [Docker](https://docs.docker.com/install/)
* [Azure Toolkit For IntelliJ](https://github.com/TechnionYearlyProject/Cognitivity/wiki/Backend-Deployment-to-Azure)
* [Postman](https://www.getpostman.com/apps)

After installing these, you can start by cloning our [repo](https://github.com/TechnionYearlyProject/Cognitivity):
![](images/cloned_repo.png)


Frontend Code View:
![](images/client_code.png)

Compiling the code:
* From the client directory, run:
1. npm install
2. npm start

***

Backend Code View:
![](images/backend_code.png)

compiling the new code:
* From the code directory, run:
1. mvn clean compile
* You can also run:
2. mvn clean cobertura:cobertura
This will compile the code, run the tests, and produce a code coverage report

