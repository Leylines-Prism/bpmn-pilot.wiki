Each palette symbol has a meaning set by the standard. This memo groups them by family, then crosses events with what triggers them. The icons are the editor's own.

## The families

<table><thead><tr><th>Element</th><th>Role</th></tr></thead><tbody><tr><th colspan="2">Participants</th></tr><tr><td>Pool</td><td>A participant: an organization, a customer, a system. Each pool holds its own process.</td></tr><tr><td>Lane</td><td>A role, a department or a person inside a pool. It says who performs the activities it contains.</td></tr><tr><th colspan="2">Activities</th></tr><tr><td>Task</td><td>A unit of work that is not broken down any further.</td></tr><tr><td>Subprocess</td><td>Activities grouped under one name, collapsed (+ sign) or expanded on the canvas.</td></tr><tr><td>Call activity</td><td>Starts a process defined elsewhere, reusable by several diagrams. Thick border.</td></tr><tr><td>Event subprocess</td><td>Dotted border. No flow leads to it: it starts when its start event occurs while the process runs.</td></tr><tr><td>Transaction</td><td>Double-bordered subprocess whose activities succeed or are undone together.</td></tr><tr><td>Ad hoc subprocess</td><td>Tilde marker. Its activities run in the order the participants choose, with no imposed flow.</td></tr><tr><th colspan="2">Gateways</th></tr><tr><td>Exclusive</td><td>Exactly one branch is taken, based on a condition. As a join, it lets each arrival through.</td></tr><tr><td>Parallel</td><td>All branches start at once. As a join, it waits for every arrival.</td></tr><tr><td>Inclusive</td><td>One or more branches, based on their conditions. As a join, it waits for the branches that were started.</td></tr><tr><td>Event-based</td><td>The first of the following events to occur picks the branch.</td></tr><tr><td>Complex</td><td>A split or join rule written freely, for example 3 answers out of 5. Rare.</td></tr><tr><th colspan="2">Data and artifacts</th></tr><tr><td>Data object</td><td>Information produced or used during one process instance: a form, an invoice.</td></tr><tr><td>Data store</td><td>A database or an application that keeps information beyond the instance.</td></tr><tr><td>Annotation</td><td>A free comment linked to an element. It does not change the behavior.</td></tr><tr><td>Group</td><td>A dashed frame that groups elements visually, with no effect on the flow.</td></tr><tr><th colspan="2">Flows</th></tr><tr><td>Sequence flow</td><td>The order of execution, inside one pool.</td></tr><tr><td>Conditional flow</td><td>Taken only when its condition is true (diamond at the start).</td></tr><tr><td>Default flow</td><td>Taken when no other condition is true (slash at the start).</td></tr><tr><td>Message flow</td><td>An exchange between two pools, dashed. Never inside one pool.</td></tr></tbody></table>

## Task types

A small icon at the top left of the task says who or what performs it:

- **User**: a person, in an application
- **Manual**: a person, without an application
- **Service**: a system, through an automated call
- **Script**: a script run by the engine
- **Business rule**: a decision, often a DMN table
- **Send**: sends a message, then goes on
- **Receive**: waits for a message

## Markers

A marker at the bottom center of an activity says how it runs:

- **Loop**: repeats while a condition requires it
- **Parallel multi-instance**: one run per item of a list, at the same time
- **Sequential multi-instance**: one run per item, one after the other
- **Compensation**: undoes the work of an activity already completed
- **Ad hoc**: activities in a free order

<a id="event-matrix"></a>
## Event matrix

A single circle for a start, a double one for an intermediate event, a thick one for an end. A filled symbol throws, a hollow one catches. A dashed border marks a non-interrupting event: the activity or the process goes on. An empty cell is a combination the standard does not allow: the checks flag it (rule `bpmnpilot/event-triggers`), and the AI co-pilot cannot create it.

<table><thead><tr><th rowspan="2">Trigger</th><th colspan="3">Start</th><th colspan="4">Intermediate</th><th rowspan="2">End</th></tr><tr><th>Process</th><th>Event subprocess</th><th>Same, non-interrupting</th><th>Catch</th><th>Boundary</th><th>Non-interrupting boundary</th><th>Throw</th></tr></thead><tbody><tr><th>None<br><small>start or end with no specific trigger, milestone reached</small></th><td>●</td><td></td><td></td><td></td><td></td><td></td><td>●</td><td>●</td></tr><tr><th>Message<br><small>a message sent to or received from a participant</small></th><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td></tr><tr><th>Timer<br><small>a date, a delay or a cycle</small></th><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td></td><td></td></tr><tr><th>Conditional<br><small>a condition on the data becomes true</small></th><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td></td><td></td></tr><tr><th>Link<br><small>a jump to another place in the same process</small></th><td></td><td></td><td></td><td>●</td><td></td><td></td><td>●</td><td></td></tr><tr><th>Signal<br><small>a broadcast heard by everyone listening</small></th><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td></tr><tr><th>Error<br><small>a business failure that stops the activity</small></th><td></td><td>●</td><td></td><td></td><td>●</td><td></td><td></td><td>●</td></tr><tr><th>Escalation<br><small>a report to a higher level, not always interrupting</small></th><td></td><td>●</td><td>●</td><td></td><td>●</td><td>●</td><td>●</td><td>●</td></tr><tr><th>Compensation<br><small>triggers the undoing of work already done</small></th><td></td><td>●</td><td></td><td></td><td>●</td><td></td><td>●</td><td>●</td></tr><tr><th>Cancel<br><small>cancels a transaction</small></th><td></td><td></td><td></td><td></td><td>●</td><td></td><td></td><td>●</td></tr><tr><th>Terminate<br><small>stops the whole process at once</small></th><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>●</td></tr><tr><th>Multiple<br><small>any one of the listed triggers</small></th><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td></tr><tr><th>Parallel multiple<br><small>all of the listed triggers are required</small></th><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td></td><td></td></tr></tbody></table>

---

<sub>Page generated from the editor's help (v1.4.7). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
