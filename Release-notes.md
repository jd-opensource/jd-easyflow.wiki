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
1. Function Enhance：Bpmn flow definition add self PreHandler and Action ability.
2. Function Enhance：Flow engine and Fsm add init check.
3. Bug Fix：Fix bpmn parellel gateway bug.
