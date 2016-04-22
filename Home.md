Welcome to the ngActivitiRestService wiki!

### ngActivitiRestService methods and Activiti REST API mapping list

***

##### DeploymentService [API Doc](http://activiti.org/userguide/#_deployment)
  - listDeployments 
    [Doc](http://activiti.org/userguide/#_list_of_deployments)
  - getDeployment 
    [Doc](http://activiti.org/userguide/#_get_a_deployment)
  - createNewDeployment 
	[Doc](http://activiti.org/userguide/#_create_a_new_deployment)
  - deleteDeployment 
  	[Doc](http://activiti.org/userguide/#_delete_a_deployment)
  - listResourcesInDeployment 
  	[Doc](http://activiti.org/userguide/#_list_resources_in_a_deployment)
  - getDeploymentResources 
  	[Doc](http://activiti.org/userguide/#_get_a_deployment_resource)
  - getDeploymentResourcesContent 
  	[Doc](http://activiti.org/userguide/#_get_a_deployment_resource_content)

##### ProcessDefinitionsService [API Doc](http://activiti.org/userguide/#_process_definitions)
  - listProcessDefinitions 
  - getProcessDefinitions
  - UpdateCategoryForProcessDefinition
  - GetProcessDefinitionResourceContent
  - GetProcessDefinitionBPMNModel
  - suspendProcessDefinition
  - activateProcessDefinition
  - getAllCandidateStartersForProcessDefinition
  - addCandidateStartersToProcessDefinition
  - deleteCandidateStartersFromProcessDefinition
  - getCandidateStartersFromProcessDefinition

##### ModelsService [API Doc](http://activiti.org/userguide/#_models)
  - listModels
  - getModel
  - updateModel
  - createModel
  - deleteModel
  - setEditorSourceForModel
  - getExtraEditorSourceForModel
  - setExtraEditorSourceForModel

##### ProcessInstanceService
  - getProcessInstance
  - deleteProcessInstance
  - activateProcessInstance
  - startProcessInstance
  - listProcessInstance
  - queryProcessInstance
  - getDiagramForProcessInstance
  - getInvolvedForProcessInstance
  - addInvolvedForProcessInstance
  - removeInvolvedForProcessInstance
  - listVariablesForProcessInstance
  - getVariableForProcessInstance
  - createVariablesForProcessInstance
  - updateVariablesForProcessInstance
  - updateSingleVariableForProcessInstance
  - createBinaryVariablesOnProcessInstance
  - updateBinaryVariablesOnProcessInstance

##### ExecutionsService
  - getExecution
  - executeExecution
  - getActivesInExecution
  - listExecutions
  - queryExecutions
  - listVariablesForExecutions
  - getVariablesForExecutions
  - createVariablesOnExecutions
  - updateVariablesOnExecutions
  - updateVariableOnExecutions
  - createBinaryVariablesOnExecutions
  - updateBinaryVariablesOnExecutions

##### TaskService
  - getTask
  - listTasks
  - updateTask
  - queryTasks
  - deleteTask
  - getAllVariablesForTask
  - getAllVariableFromTask
  - getBinaryDataForVariable
  - createVariableOnTask
  - createBinaryDataOnTask
  - updateVariableOnTask
  - updateBinaryDataOnOnTask
  - deleteVariableOnTask
  - deleteAllLocalVariableOnTask
  - getAllIdentityLinksForTask
  - getAllIdentityLinksForTaskUsers
  - getAllIdentityLinksForTaskGroups
  - getSingleIdentityLinksOnTask
  - createCommentOnTask
  - getAllCommentsOnTask
  - getCommentOnTask
  - deleteCommentOnTask
  - getAllEventsOnTask
  - getEventOnTask
  - createAttachmentOnTask
  - createAttachmentOnTaskWithAttachedFile
  - getAllAttachmentsOnTask
  - getAttachmentOnTask
  - getContentForAttachment
  - deleteAttachmentOnTask

##### HistoryService
  - getHistoricProcessInstance
  - listHistoricProcessInstances
  - queryHistoricProcessInstances
  - deleteHistoricProcessInstances
  - getIdentityLinksOfHistoricProcessInstance
  - getBinaryDataForHistoricProcessInstance
  - createNewCommentOnHistoricProcessInstance
  - getAllCommentsOnHistoricProcessInstance
  - getCommentOnHistoricProcessInstance
  - deleteCommentOnHistoricProcessInstance
  - getSingleHistoricTaskInstance
  - getHistoricTaskInstances
  - queryHistoricTaskInstances
  - deleteSingleHistoricTaskInstance
  - getIdentityLinksOfHistoricTaskInstance
  - getBinaryDataForHistoricTaskInstance
  - getHistoricActivityInstances
  - queryHistoricActivityInstances
  - listHistoricVariableInstances
  - queryHistoricVariableInstances
  - getHistoricDetail
  - queryHistoricDetail
  - getBinaryDataForHistoricDetail

##### FormsService
  - getFormData
  - submitTaskFormData

##### DatabaseTablesService
  - listOfTables
  - getSingleTable
  - getColumnInfoForSingleTable
  - getRowDataForSingleTable

##### EngineService
  - getEngineProperties
  - getEngineInfo

##### JobsService
  - getJob
  - deleteJob
  - getExceptionStackTraceForJob
  - listJobs

##### UsersService
  - getUser
  - listUsers
  - updateUser
  - createUser
  - deleteUser
  - getUserPicture
  - updateUserPicture
  - listUserInfo
  - getUserInfo  
  - updateUserInfo
  - createUserInfoEntry
  - deleteUserInfo

##### GroupsService
  - getGroup
  - listGroup
  - updateGroup
  - createGroup
  - deleteGroup
  - getMemberInGroup
  - addMemberToGroup
  - deleteMemberFromGroup
