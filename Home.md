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

##### ProcessInstanceService [API Doc](http://activiti.org/userguide/#_process_instances)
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

##### ExecutionsService [API Doc](http://activiti.org/userguide/#_executions)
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

##### TaskService [API Doc](http://activiti.org/userguide/#_tasks_2)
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

##### HistoryService [API Doc](http://activiti.org/userguide/#_history)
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

##### FormsService [API Doc](http://activiti.org/userguide/#_forms)
  - getFormData
  - submitTaskFormData

##### DatabaseTablesService [API Doc](http://activiti.org/userguide/#_database_tables)
  - listOfTables
  - getSingleTable
  - getColumnInfoForSingleTable
  - getRowDataForSingleTable

##### EngineService [API Doc](http://activiti.org/userguide/#_engine)
  - getEngineProperties
  - getEngineInfo

##### RunTimeService [API Doc](http://activiti.org/userguide/#_runtime)
  - runtimeSignal

##### JobsService [API Doc](http://activiti.org/userguide/#_jobs)
  - getJob
  - deleteJob
  - getExceptionStackTraceForJob
  - listJobs

##### UsersService [API Doc](http://activiti.org/userguide/#_users)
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

##### GroupsService [API Doc](http://activiti.org/userguide/#_groups)
  - getGroup
  - listGroup
  - updateGroup
  - createGroup
  - deleteGroup
  - getMemberInGroup
  - addMemberToGroup
  - deleteMemberFromGroup