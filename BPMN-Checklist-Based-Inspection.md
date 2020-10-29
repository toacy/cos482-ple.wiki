Checklist de inspeção retirado do artigo "A Checklist-based Inspection Technique for Business Process Models", publicado pelo professor Guilherme Horta Travassos e seus alunos Rafael Maiani de Mello e Rebeca Campos Motta

### Static verification group.

- [ ] Are all activities clearly described? Are they easy to understand?
- [ ] Is there any activity which the description should provide more information?
- [ ] Does each activity exclusively provide the sufficient and necessary information to be
correctly understood? Is there any unnecessary information, although eventually correct?
- [ ] Does any activity describe operational details out of the business process modeling
context, such as software algorithms or tasks performed and managed by third-parties?
- [ ] Does any activity in the model represent, indeed, a process event?
- [ ] Should any activity be dismembered into two or more activities (or even into a new
process) to be in compliance with the abstraction level followed by the model?
- [ ] Does any activity refer to a nonexistent process/subprocess?
- [ ] Should any activity be represented as a process/subprocess call?
- [ ] Are the model pools and lanes clearly described and free from unnecessary information?
- [ ] Is it possible to identify each one in the business process description?
- [ ] Is there any activity associated with an incorrect pool/lane?
- [ ] Does each annotation is clearly and correctly described, containing only relevant
information regarding the business process?
- [ ] Is there any annotation in the model that should be represented as an event or even as an
activity?


### Process flow verification group.
- [ ] Does each sequence composed of two activities can be clearly interpreted, allowing the
understanding of the whole business process described in the model? Is there no
confusing or incomplete sequence of activities?
- [ ] Is each sequence of activities in compliance with the business process?
- [ ] Is there any activity in the model out of the process scope?
- [ ] Is there any activity relevant to the business process omitted from the model?
- [ ] Should any decision gateway (exclusive, inclusive or complex) in the model be in fact
represented as a parallel gateway or vice versa?
- [ ] Is there any fork, join or merge between two or more activity flows that should not be
synchronized (controlled)? Is there any fork, join or merge in the model that should be
synchronized?
- [ ] Are all gates (conditions) required in the decision gateways correctly provided (clearly
described and free of unnecessary information)? Are all these conditions feasible from
the business process’ point of view?
- [ ] Is there any redundant default gate in the model, since the other gates from the same
gateway can cover all possible alternatives?
- [ ] Is there any exclusive gateway composed by a non-exclusive set of gates?
- [ ] Is there any exclusive event-based gateway in which one or more event-based gates are
in fact simple data-based gates?
- [ ] Is there any exclusive event-based gateway composed of a single event-based gate?
- [ ] Are there concurrent activities also represented as non-concurrent ones in the model?
- [ ] Are all conditional, error, cancellation, timer, message, link and signal events clearly
and correctly described in the model?
- [ ] Is there any event of the business process omitted from the model?
- [ ] Should any catching event be characterized as a throwing event (or vice versa)?
- [ ] Are all events in the model associated with a suitable event type?
- [ ] Is it possible to identify the source of each signal event and link received by all
activities in the model?
- [ ] Is there any signal event that should be better characterized as a message event?
- [ ] Is there any error event that should be better characterized as a cancellation event?
- [ ] Do all error events adequately represent errors in the business process execution?
- [ ] Are all technology for sending-receiving messages correctly described in the model
events?
- [ ] Is there any timer event not effectively based on a temporal condition? Is there any
timer event based on cyclic temporal condition although the business process had
specified a specific date/time to it happens (or vice-versa)?
- [ ] Is there any multiple events in the model not connected to two or more distinct process
events?
- [ ] Should be any conditional event in the model implemented as a decision gateway or
vice versa?
- [ ] Are all compensation events associated with the right compensation activities?
- [ ] Is there any pool/lane neglected in the model, omitting (for instance) a department, role
or area described in the business process?
- [ ] Are there similar/identical activities in the model performed by different pools/ lanes?
- [ ] Do all model transactions support all BPMN conditions to be characterized as that?
- [ ] Does each loop sub-process present only the tasks that should be repeated under the
conditions given?
- [ ] Are all loop sub-processes conditions correctly provided (clearly described and free of
unnecessary information)? Are all these conditions feasible from the business process?
- [ ] Is there any serial loop sub-process that should be implemented as parallel or vice
versa?
- [ ] Is there any incomplete ad hoc activity or even incorrectly classified as ad-hoc?
- [ ] Does each group highlighted in the model is composed of elements from the same
category, helping to understand the business process better?
- [ ] Taking into account all combinations of events and gates presented in the model, can
we ensure that all possible scenarios of the process execution are correct?
- [ ] Is there any inconsistency among the model elements? For instance, does any
subsequence of activities contradict another subsequence or even does any gateway
from the model gateway contradict another one?
- [ ] Is there a clear correlation between the process model element in a lower level of
abstraction and another model describing the same process in a higher level of
abstraction?

### Data objects verification group.
Description
- [ ] Are all data objects in the model part of the business process? Are they clearly described
without unnecessary/redundant information?
- [ ] Is there any missing data object in the model?
- [ ] Are all data objects represented in the model generated, consulted or modified by the
activities associated with them? Do the directions of the arrows in such associations
correctly represent such behaviors?
- [ ] Is it possible to clearly understand each data object property/state? Is there no
unnecessary or redundant information in such descriptions?
- [ ] Is there any relevant data object property/state omitted from the model?
- [ ] Is there two similar sub-flows (or more) in the model in which the data object
properties/states diverge?
- [ ] Do the possible model execution scenarios suggest any divergence with a data object
state/property?