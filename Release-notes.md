## V1.0.2
1. BUG Fix：Fix BpmnFlowParser parse jsonPrettySchema exception
1. BUG Fix：Adjust Recording flow execution history switch（FlowConstants.FLOW_PROPERTY_RECORD_HISTORY）process logic
1. Function Change：Catch exception in COMPLETE Event of FlowEngine
1. Function Enhance：Supporting exp format of EventNodeAction 
1. Function Enhance：Supporting start node of FlowNodeAction
1. Function Enhance：More flexible configuration of post handler
1. Other：Change test cases directory

## V1.0.3
1. Function Enhance: add filter of NodePreHandler and NodePostHanlder.

## V1.0.4
1. Function Enhance：Add Event support on transition of fsm.
1. Function Enhance：init style changed from listen ContextRefreshEvent to implementing SmartLifecycle interface.

## V1.0.5
1. Function Enhance：Add interrupt ability of flow engine and fsm.
2. Bug Fix：Fix fug about parsing 'createExp' of fsm.

## V1.0.6
1. Function Enhance: Bpmn flow definition add self PreHandler and Action ability.
2. Function Enhance: Flow engine and Fsm add init check.
3. Bug Fix: Fix bpmn parellel gateway bug.

## V1.0.7
1. New Feature: Flow definition and flow parser support customize elements. Demo can be seen in funcall_test_001.json of easyflow-extension moduel.
2. New Feature: Add ReusableThreadFlowRunner for parallel nodes.
3. Function Enhance: Supporting put null value into Param、Result and Context.
4. Function Enhance: Add preNodes property in pre part of flow definition. Demo can be seen in flow_prehandler_001.json.
5. New Feature: Add FlowUtil and FsmUtil for accessing node or state properties.
6. Module Adjust: Add easyflow-flow-extension module for extension function of jd-easyflow.
7. New Feature: Add FunCall(Function Call) function supporting param transfer.
8. New Feature: Add FlowSession supporting data transfer cross flow request.

## V1.0.8
1、New Feature: Adding Flow level PreHandler and PostHandler.

## V1.0.9
1. New Feature: Add InterruptNodeAction and InterruptFlowListener in easyflow-flow module.
2. New Feature: Add parse listener in FlowParser and FsmParser.
3. New Feature: Add more support about "Inclusive Gateway" in easyflow-bpmn module.
4. New Feature: Add "Terminate End Event" support in easyflow-bpmn module.

## V1.1.0
1. New Feature: Bpmn module adding Sub Process, Call Activity, Transaction, Loop support.
2. Feature Enhance: Enhance function of FlowNodeAction.
3. Feature Enhance: Upgrade bpmn js to v13.2.1.
4. Other: Remove dependencies of commons-io and commons-collection.
5. Other: Add database script about persistence(process-latest.sql).

## V1.1.1
1. New Feature: Support multiple flow in one flow definition file
2. New Feature: Bpmn module adding Complex Gateway、Pool、Data Store support
3. Feature Enhance: Add log flag on flow definition
4. Feature Adjust: Move LoopNodeAction to core module easyflow-flow

## V1.1.2
1. Feature Enhance: Supporting more bpmn elements
2. Bug Fix: Fix bpmn default flow converter bug

## V1.1.3
1. Feature Adjust: Format of fsm and flow parse listener is changed to createExp format
2. Feature Adjust: The name of Listener and Filter in BPMN panel is changed to Listeners and Filters

## V1.1.4
1. New Feature: Flow and Fsm elements implement LifeCycle interface
2. New Feature:  Fsm add filter support

## V1.1.5
1. Bug Fix: Fix escaped character incorrect issue when converting BPMN xml to json
1. Feature Enhance: Adding 'category' form element on BPMN Designer
1. Other: Adding field and index on database script

## V1.1.6
1. Feature Enhance: Adding Biz Context to the Context of Flow Engine and Fsm Context & Adding dataMap to Result
1. Feature Enhance: Adding properties to FlowEngine and FsmManager
1. Feature Enhance: Adding timeout support on FlowEngine Multi-Thread Runner
1. Feature Enhance: Adding row mode of properties element on BPMN Pannel
1. Feature Enhance: Adding TransitionUtil for manually Post
1. Performance Optimize: Optimize Map performance of SPEL root
1. Performance Optimize: Change Stack to ArrayDeque of FlowContextImpl

## V1.1.7
1. New Feature: Adding customizing ElEvaluator ability

## V1.1.8
1. Function Adjust：Inner key prefix adjust to start with underline(_).
1. Performance Optimize：Flow performance optimize
1. Feature Enhance：Add methods and constants about namespace
1. New Feature: Add POC class of flow engine and fsm

## V1.1.9
1. Feature Enhance: Adding parentContext and parentNodeContext field in FlowContext, And applying to FlowNodeAction.
1. Spel Mistake Correct：'seDataMap' method name in FlowParam、FlowResult、FsmParam and FsmResult correct to 'setDataMap'

## V1.2.0
1. API MODIFY!: Decoupling common-lang3 jar. Replace org.apache.commons.lang3.tuple.Pair/Triple with com.jd.easyflow.flow.util.Pair/Triple
1. Function Enhance: Adding listener and filter of FlowPreandler and FlowPostHandler
1. Dependency Adjust: Changing the version of activiti-bpmn-converter from 7.1.134 to 7.1.0.M6

## V1.2.1
1. New Feature: Adding timeout ciruit breaker in flow extension module
1. Function Optimize:  Adjusting Spring ApplicationContext of Flow Engine and Fsm Manager injecting manner

## V1.2.2
1. Function Adjust：FlowContextImpl and FlowSessionImpl Support put null value (throw exception before)
1. Function Adjust：The type of currentLoopIndex in LoopNodeAction change from int to long
1. Function Adjust：Spel context in TimeoutNodeActionFilter adding timeoutConfig 
1. Function Enhance：Adding log flag in InclusiveCheckPreHandler/MultiCheckPreHandler/SessionMultiCheckPreHandler.

## V1.3.0
1. Adjust log flag logic of flow engine.
1. Add timeoutMillis on TimeoutNodeActionFilter and Add interruptOnTimeout on TimeoutTemplate.
1. I18n adjustment.

## V1.3.1
1. Bug Fix. Fix BPMN Designer Unique ID validation logic
1. Dependency upgrade. Upgrade spring to 5.3.39
1. Naming correct. Correct "pannel" to "panel" in BPMN Designer code

## V1.4.0
1. New Feature Release. Open source process and task module.

## V1.4.1
1. Function Optimize: Optimize log print about exception print, supporting logFlag
1. Bug Fix: Fix bpmn file exporting issue
1. Bug Fix: Fix parallel gateway and inclusive gateway NPE exception in special scenario

## V1.4.2
1. Function Optimize: Optimize  log print about JSON print
1. Function Enhance: Add 'result' field in event object of FLOW_ENGINE_COMPLETE and FSM_MANAGER_COMPLETE event
1. Bug Fix: Fix return null in ExpFilter issue
1. Function Optimize: Add field in ActionParseParam, PostParseParam and PreParseParam
1. Function Enhance: Add global pre and post listener on FlowParser and FsmParser
1. Function Adjust: Add NodeContext and FlowContext on param of NodePrePropertyGetter

## V1.5.0
1. Function Adjustment: FlowContext, FlowContextImpl, FlowParam, FlowResult have removed the setData method. The dataMap or data is initialized to ConcurrentHashMap.
1. Function Adjustment: properties of Flow, FlowNode, NodeImpl, Fsm, State, StateImpl is adjusted to fixed ConcurrentHashMap.
1. Function Enhancement: Add buildAndInit method in FlowBuilder, FsmBuilder.
1. New Function: Add throwExceptionOnTimeout field in MultipleThreadFlowRunner and ReusableThreadFlowRunner, default to false.
1. Code Improvement: Add JsonIgonre annotation in FlowContext, Flow, FsmContext.
1. Function Enhancement: Add parseEl field in FlowParseEvent, FsmParseEvent.
1. Function Enhancement: Full support for inclusive gateways has been implemented. See InclusiveCheckPreHandler, ProcessInclusiveCheckHelper, and other related classes for details.
1. New Function: MultiCheckPreHandler and InclusiveCheckPreHandler have added a list of executing preceding nodes, with the key being FlowConstants.NODECTX_PREVIOUS_NODES.
1. Function Adjustment: NodePrePropertyGetter has changed getCheckType(NodeContext nodeContext, FlowContext flowContext) back to getCheckType(), and added the getPreNodes() method.
1. Function Enhancement: Added FlowNodeLinkUtil and FsmStateLinkUtil for connectivity judgment of process definitions. Enhanced process definition connectivity check capabilities. See AllFlowNodeLinkChecker, FlowNodeLinkCheckFlowParseListener, AllFsmStateLinkChecker, FsmStateLinkCheckFsmParseListener, and other related classes for details.
1. Function Adjustment: Adjusted the package path of ExpNodeActionDotCheckFlowParseListener.
1. Function Enhancement: The timeout extension module has added TimeoutFlowFilter. Added a singleton method getInstance to TimeoutTemplate.
1. Function Adjustment: Adjusted the logic for getting preCheckType and configPreCheckNodes in StdProcessFlowListener. Generally, there is no impact on most scenarios.
1. Function Adjustment: Removed the defaultExecMode field from TaskClientService.
1. Function Adjustment: Corrected the SQL file syntax.
1. Function Adjustment: Added dataviewcfg.selectTypeTip to the message of dataview.

## V1.6.0
1. Feature Enhancement: FlowEventListener adds the base class BaseFlowEventListener, and the built-in listeners are adjusted to inherit from this class. The acceptedEvents attribute can be configured.
1. Feature Enhancement: Each Filter in the flow module adds a base class for easier use by the user.
1. Feature Enhancement: All Filters in the flow module are uniformly managed in the newly added FilterManager. The get/set methods for Filters in Flow and FlowEngine are removed. The internal processing logic of all Filters is optimized, and FilterChain is adjusted from a class to an interface.
1. New Feature: The Filter in the flow module adds the getOrder method. On the one hand, it supports sorting Filters by order from large to small. On the other hand, if the order is less than 0, it will be executed after the listener. The base class BaseFilter has the order attribute. The related functions in the process module also add order support.
1. Function Adjustment: The reference of the currentNode returned by runNode in BaseFlowRunner is adjusted (no impact if the NodeContext return value of the node Filter remains unchanged). After executing FlowPreHandler, the result is placed in the context for the Listener to use (this Listener is rarely used).
1. Function Adjustment: Some set methods in NodeContext are adjusted from public to protected to prevent accidental calls in NodeAction. If needed, NodeContextAccessor can be used.
1. Feature Enhancement: EventNodeAction and EventPostHandler add the autoAddEventFlowListener field, which is true by default. It automatically adds EventFlowListener without the need for configuration in the process definition.
1. Feature Enhancement: The process definition parsing adds support for types such as event and interrupt. When parsing BPMN, it is directly parsed as "type": "event".
1. New Functionality: The buildAndInit method of FlowBuilder adds a flowParser parameter.
1. Feature Enhancement: The conditional branch in ConditionalNodePostHandler is adjusted from Map to object to improve performance. The result of ExecutorNodePostHandler is adjusted from List<String> to Object to support more types. The parsing capability of AbstractNodePostHandler is enhanced, supporting the configuration of createExp, and dataMap also supports createExp and fixedValue.
1. Feature Enhancement: FlowNodeLinkUtil adds support for toMap, and FsmStateLinkUtil adds support for toState.
1. Function Adjustment: The usage of the filter result in the state machine TransitionImpl is adjusted (no impact if the migration filter result remains unchanged).
1. Bug Fix: The problem with the dataview self custom control is fixed.

## V1.6.1
1. Bug Fix: Fix inner filter of flow engine issue.
1. Function Enhancement: Add BaseNodeFilter.

## V1.6.2
1. New Feature: The easyflow-flow, easyflow-flow-bpmn, and easyflow-process modules have added compensation capabilities.
1. New Feature: The easyflow-flow-extension module has added a dead loop node checker.
1. New Feature: The easyflow-flow-extension module has added thread-level Interrupt capability after process interruption.
1. New Feature: The easyflow-process-client module has added a check for the NO_OPENING mode of the start node.
1. Enhancement: The easyflow-process-client module has added the ability for nodes to flow back to themselves.
1. Enhancement: MultipleThreadFlowRunner has added support for interruption after exceptions.
1. Enhancement: The put method of NodeContext has been adjusted to be thread-safe.
1. Enhancement: FlowNodeAction has added the ability to rewrite the logic for handling input and output parameters.
1. Enhancement: Nodes have added the NODECTX_NEXT_NODES attribute for logical post-nodes.
1. Optimization: Lock granularity has been refined.
1. Code Optimization: Some redundant code has been deleted.

## V1.6.3
1. Enhancement: FlowContext,FlowParam,FlowResult and NodeContext implements Serializable interface.
1. New Feature: easyflow-flow-extension module add FlowParam serialization ability.

## V1.6.4
1. Function Enhancement: The JSON tool class abstracts JsonFacade to support different implementation adaptations.
1. Function Enhancement: EventNodeAction, NodePostHandler, and LoopNodeAction now support parsing in scenarios where parseEl is false.
1. Bug Fix: The process definition modification page in the management backend has added validation to prevent the process ID from being modified. The process definition list page now supports server-side null field non-returning JSON serialization configuration. Fixed the issue where the process definition ID field was mistakenly taken as the sub-process definition ID when adding a new process definition. Fixed the missing placeholder index issue in the messages file.
1. Function Enhancement and Adjustment: The return type of the schedule method in ProcessScheduleExport has been adjusted from ExportResponse<Object> to ExportResponse<ScheduleProcessRes>. The return type of the executeTask method in ProcessTaskExport has been adjusted from ExportResponse<Object> to ExportResponse<ExecuteTaskRes>. The ProcessExecuteRes class in the ProcessScheduleClientService has added the result and dataMap fields.
1. Function Enhancement and Adjustment: In StdFlowEngineImpl, when parsing process definitions, the version number of sub-processes is uniformly set to be the same as the main process version. All sub-processes are uniformly placed in memory with the same version number as the main process.
1. Function Enhancement and Adjustment: When reporting process definitions, all sub-processes are also reported, with the version number being the same as the main process version. The process definition save has improved locking and transaction functionality. Fixed the issue where the latest flag was not updated when modifying sub-processes.
1. Function Adjustment: The StdSubFlowParseListener class has been removed from the process-client module.
1. Function Enhancement: FlowNodeAction has added the ability to pass in a Flow object.

## V1.6.5
1. Function Enhancement and Bug Fixing: The process instance view page and task view page in the management backend have added compatibility for displaying non-database-maintained process definitions. The process instance detail page has added a field for the parent process instance number. The bug that prevented the process definition editing page from forcing the modification of parent-child processes has been fixed.
1. New Function: ProcessInstanceExport has added a method to query process instances based on the parent process instance number. An index needs to be added to parent_instance_no.
1. Function Enhancement: When the start node is null during workflow execution and the process definition has no start node, the execution from null has been adjusted to throw an exception. The start node check mechanism for process initiation has been improved.
1. Function Improvement: When re-executing a process instance, the logic for updating the parent process instance number has been added to solve the problem of inconsistent data in abnormal scenarios.

## V1.6.6
1. Remove the commons-lang3 dependency and adjust the related code.
1. Adjust the package paths of PropertyUtil and MessageUtil, and define SpelHelper as a Spring bean for initialization.
1. Move the flow.local.load and flow.local.push configurations in StdFlowEngineImpl and StdFsmManager to the XML file.

## V1.6.7
1. Internal logic adjustment: Removed unused methods in CacheService.
1. Internal logic adjustment: SpelHelper was deleted, and related functions were moved to SpelEvaluator.
1. Function enhancement: FlowNodeAction now supports multi-level sub-process scenarios when sub-process configuration is in properties.
1. Internal logic adjustment: The code in the Action annotation of Export was changed from a number to a method name.
1. Internal logic adjustment: Dependency on commons-lang3 was removed.
1. New feature: Added a node rollback method ProcessToolExport.rollbackNode.
1. Bug fix: Fixed the issue where, in persistent mode, when a node was imported and changed to ACTIVE, the retry pre-judgment was false, causing it not to be executed.

## V1.6.8
1. Enhancement of process instance execution record function: The persistence scenarios of ProcessNodeExecution have been expanded, supporting no persistence, persistence when flowing to the next node (default), persistence when an event occurs or when flowing to the next node, and full persistence. During persistence, event ID and actionResult records have been added.
1. Enhancement: StdProcessFsmListener has added the function of automatically filling _state_enter or _state_check based on processInstance when the event is empty.
1. Enhancement: The CountDownLatch in MultipleThreadFlowRunner has been abstracted as Lock.
1. Enhancement: The StdNodeContext has added the actionResult field.
1. Bug fix: Fixed the issue where ElRootMap's containsKey returned null (no related impact).

## V1.6.9
1.Function adjustment: The Lock in MultipleThreadFlowRunner is restored to CountDownLatch (no impact on functionality).

## V1.6.10
1. Function Enhancement: Added card element in the dynamic form dataview.
1. Function Enhancement: Added methods for expression template calculation in the ElEvaluator of the process engine.
1. Function Enhancement and Adjustment: Added JSON serialization functionality in the process parameter persistence and set it as the default method.
1. Function Adjustment: Changed the default event of the event node in the workflow module process engine from NONE to empty.
1. Function Enhancement: Added the updateProcessExtData method in the ProcessRuntimeManager.
1. Function Enhancement: Added the refresh time point, process context, and node context in the array parameters of the workflow refresh event.
1. Function Enhancement: Added the flowBeforeProcess configuration in the workflow refresh.
1. Function Enhancement: Added the NODE_INSTANCE_EXEC_START and NODE_INSTANCE_EXEC_END events in the workflow module.

## V1.6.11
1. New Function. Pagination query method for process node execution records (process_node_execution) has been added.
2. Function Enhancement. The isCount() method for pagination queries is now enabled, default is true.
3. Function Enhancement. Getter and setter methods have been added to some class fields.

## V1.7.0
The relevant code has been modified to support JDK9+. The changes are as follows:
1. The javax.annotation.PostConstruct and javax.annotation.Resource annotations have been removed from the Java classes and replaced with Spring XML configuration.
1. The javax.servlet-related classes in the Controller have been removed and replaced with Spring's NativeWebRequest to obtain relevant data. The related methods have been adjusted.
1. The sample has added JakartaSampleAuthFilter to support Jakarta EE.

## V1.7.1
1. Add the formId configuration at the process level in taskDetail of process definition.
1. Add a prompt message of force update process definition.
1. Adjust the event sequence of StdProcessFsmListener to be consistent with StdProcessFlowListener.
1. Add ExportRequestBuilder on the client side to support the construction of extended fields.
1. Remove the unused insertSelective method in Mapper.xml.

## V1.7.2
1. The log printing switch function of TimeoutTemplate has been improved.
1. The task detail page in the management backend supports custom pages; the semantic adjustment of empty configuration for pageId and formId (from "" to null).
1. Fixed the issue of error reporting when clicking the edit button on the process list page.
1. Added error node information in ProcessException when the error code is PR_0101.

## V1.7.3
* Spelling error correction: Fixed some spelling errors in words.
* Distributed lock: Adjusted some non-static methods in LockUtil to static, and improved the support for expiration time in DbLockService.
* BPMN: Fixed the issue with the format condition processing in BaseFlowNodeConverter's createExp, which is rarely used.
* Process instance: Fixed the pageUrl redirection issue in ProcessInstanceController, which is rarely used.
* Task approval: Changed the form element for the approver in the approval page from input to textarea, fixed the validation logic in ProcessTaskDomainService's canWithdrawTask, and fixed the logical deletion issue in processTaskMapper.xml's deleteByTaskNo.
* State machine: Adjusted firstTransitionResut in FsmResult to firstTransitionResult.
* Process engine: Fixed the assignment issue of loopMaxCount in LoopNodeAction.

## V1.7.4
* Enhancement: Added SQLite support for data  
* Enhancement: Added border option to the BPMN designer property panel  
* Enhancement: Process module now supports instanceNo parameter as input  
* Improvement: Optimized English spelling

## V1.7.5
* Feature Enhancement: Upgraded bpmnjs to 18.16.0
* Feature Enhancement: Added support for querying all pending tasks and time range filtering in task approval
* Bug Fix: Fixed the incorrect condition check for createdDateStart in ProcessTaskMapper.xml

## V1.7.6
1. Fixed the issue of incorrect node indexing in Flow.setNodeList(), enabling accurate positioning when navigating to previous/next nodes.  
1. Resolved a counter race condition in MultipleThreadFlowRunner that could prematurely determine workflow completion during parallel execution.  
1. Corrected a typo in ProcessRuntimeManager.getActiveProcessInstanceByProcessTypeAndBizNo, where the process type comparison was incorrectly self-referenced in cache hit conditions.  
1. Fixed an issue in ProcessRuntimeManager.getNodeInstances where context objects were mistakenly stored in cache, causing node instance cache invalidation.  
1. Addressed semantic inconsistency in BaseFlowRunner where empty successor node arrays were not properly excluded from end-node counting.  
1. Enhanced FsmManager.loadFsm with null protection for fsmPath and support for loading multiple paths separated by commas, aligning its capabilities with FlowEngineImpl.loadFlow.

## V2.7.7

1. Renamed public Lock APIs: doInlock → doInLock, doInlockWithKey → doInLockWithKey, accquireLock → acquireLock
1. Added a check in Fsm: "exit if neither the state nor the event has changed, and the previous transition did not post a new state/event", fixing an infinite loop caused by the filter short-circuiting
1. In the Process module, the two flush points AFTER_NODE and AFTER_PROCESS were swapped; they have been corrected
1. In the Process module, the PROCESS_INSTANCE_START event now passes the fully created instance object
1. In Mapper.xml, prefix queries changed from || '%' to concat(..., '%')
1. After a successful distributed-lock renewal, the local expiration time is now refreshed; the renewal Lua script now includes the previously missing ARGV[2] parameter
1. In the BPMN designer, note-box dragging and width resizing are now converted according to the canvas zoom level, fixing the issue where notes could not be dragged/resized after zooming
1. Other minor feature improvements and bug fixes
