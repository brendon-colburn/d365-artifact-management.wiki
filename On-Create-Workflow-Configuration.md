*Figure 1: An example OnCreate Workflow*
![](https://raw.githubusercontent.com/wiki/brendon-colburn/d365-artifact-management/oncreateworkflow1.png)

*Figure 2: The input parameters of the OnCreate Custom Workflow Activity*
![](https://raw.githubusercontent.com/wiki/brendon-colburn/d365-artifact-management/oncreateworkflow2.png)

Out of the box the Artifact Management Framework comes equipped to handle rules based on the creation of Accounts and Cases, as shown in previous figures. In order to configure the framework to run within the context of another entity the following steps must be performed prior to creating associated artifact rules:
1. Create a 1:N relationship between the entity you wish to run Artifact Management and the Artifact Entity.
2. Create a N:1 relationship between the entity you wish to run Artifact Management on and the Case Entity.
3. Create a new workflow in your Dynamics 365 CE Organization that runs in the context of the entity you wish to use Artifact Management on.
4. Specify that it executes on create synchronously.
5. Add the MCS.ArtifactManagement.ProcessingOnCreate Custom Workflow Activity as a step
6. Click View Properties on the step once it shows.
7. Specify the schema name of the lookup on the configured entity that points back to a case.
6. Specify the schema name of configuration entity lookup that lives on the Artifact Entity.
7. Activate the workflow