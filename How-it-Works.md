*Figure 1: The solution components that drive the Artifact Management Framework*
![](https://raw.githubusercontent.com/wiki/brendon-colburn/d365-artifact-management/SolutionComponents_1_0_0_1.png)

Take a moment to familiarize yourself with all the solution components shown above.  I will now give an explanation of what each component brings to the Artifact Management Framework. 

Jump to the following Components: [Artifact](https://github.com/brendon-colburn/d365-artifact-management/wiki/How-it-Works#artifact) | [Artifact Rule](https://github.com/brendon-colburn/d365-artifact-management/wiki/How-it-Works#artifact-rule) | [Artifact OnCreate Account](https://github.com/brendon-colburn/d365-artifact-management/wiki/How-it-Works#artifact-oncreate-account) | [Artifact OnCreate Case](https://github.com/brendon-colburn/d365-artifact-management/wiki/How-it-Works#artifact-oncreate-case) | [Artifact Types](https://github.com/brendon-colburn/d365-artifact-management/wiki/How-it-Works#artifact-types) | [Artifact Update Case](https://github.com/brendon-colburn/d365-artifact-management/wiki/How-it-Works#artifact-update-case) | [Artifact Upload Check](https://github.com/brendon-colburn/d365-artifact-management/wiki/How-it-Works#artifact-upload-check) | [MCS.ArtifactManagement](https://github.com/brendon-colburn/d365-artifact-management/wiki/How-it-Works#mcs.artifactmanagement) | [Delete of Account SDK Message Processing Step](https://github.com/brendon-colburn/d365-artifact-management/wiki/How-it-Works#delete-of-account-sdk-message-processing-step) | [Delete of Case SDK Message Processing Step](https://github.com/brendon-colburn/d365-artifact-management/wiki/How-it-Works#delete-of-case-sdk-message-processing-step)


## Artifact
*Figure 2: An example artifact*
![](https://raw.githubusercontent.com/wiki/brendon-colburn/d365-artifact-management/exampleartifact.png)

The Artifact is an entity that gets created, updated, and deleted based on defined Artifact Rules. The following fields give context in regards to the Artifact:
* Name - The name of the Artifact, derived from the Artifact Rule Name
* Artifact Rule - A lookup to the associated Artifact Rule, necessary for underlying functionality.
* Artifact Type - A customizable option set that contains the artifact types for an organization. Mainly used for reporting needs.
* Association - The person, place, or thing to which this Artifact is directly associated.  This is helpful to the user when multiple artifacts of the same type have been uploaded as it brings context to each item in the list of artifacts.
* Account - The account associated with the case as a lookup to the Artifact.  This enables Artifacts from multiple cases to show on an Account form and through reporting.
* Contact - The contact associated with the case as a lookup to the Artifact.  Same reasoning for Account applies here.
* Expense - A lookup to a custom entity. Not part of the base solution but shown because it applies to when solution developers cater Artifact Management to their needs.
* Date Requested - CreatedOn renamed to better reflect business process
* Review Status - A customizable option set for reflecting the current review status of the Artifact
* Upload Date - When the file was uploaded to the Artifact
* Upload State - A customizable option set that is helpful as a link when surfacing Artifacts on Dynamics 365 portals
* Comments / Instructions - Provides the user with information on what is considered valid for the requested artifact
* Owner - When triggered by the portal this should be SYSTEM, when a system user makes a change that generates an artifact they are the owner
* Notes Section - Where the file is attached to the artifact

## Artifact Rule
*Figure 3: An example artifact rule list*
![](https://raw.githubusercontent.com/wiki/brendon-colburn/d365-artifact-management/exampleartifactrulelist.png)

*Figure 4: An example artifact rule*
![](https://raw.githubusercontent.com/wiki/brendon-colburn/d365-artifact-management/exampleartifactrule.png)

An Artifact Rule is an entity record that defines a scenario in which an artifact should be created along with details about metadata that should be populated on the generated artifact.  The list of Artifact Rules is the engine that drives Artifact Management Solution in a given Dynamics 365 CE Organization.  Artifact Rules consist of the following attributes:
* Name - The name of the rule.  Best practice is to have this be a combination of Artifact type and the context in which the rule runs.
* Artifact Type - A customizable option set that contains the artifact types for an organization.
* IsMandatory - Can be leveraged using portal customization to force a portal user to upload a file to said the generated artifact to proceed.
* Parent Record - Specifies the parent record to listen for in create and update event scenarios.
* Related Record - Specifies the related record to listen for in create and update event scenarios.
* Question Identifier - The schema name of the attribute on the parent record, or the related record if specified, that gets checked on change of the parent/related record
* Success Indicator - The attribute value of the question identifier that results in an artifact being generated for the parent/related record
* Specifier Lookup - If necessary, a specifier lookup can be provided that states that the Association of the artifact should be populated using a related record to the parent record using the lookup schema name
* Specifier - Dictates the Association of the generated artifact. Executes in 3 contexts:
> Static - Entering a specifier that is surrounded with "quotes" a string literal is set as the association of the generated artifact.

> Parent/Related Record Specific - If the specifier doesn't require a lookup (the attribute lives on the parent/related record) entering the the schema name of the attribute results in it's value being populated as the association of the generated artifact.

> Lookup Specific - If a specifier lookup is provided, the schema name specified results in the attribute value on the lookup record populating the generated artifact

* Portal Comments / Instructions - The detailed instructions to be populated for all artifact generated under this rule

## Artifact OnCreate Account


## Artifact OnCreate Case


## Artifact Types


## Artifact Update Case


## Artifact Upload Check


## MCS.ArtifactManagement


## Delete of Account SDK Message Processing Step
	

## Delete of Case SDK Message Processing Step
	

