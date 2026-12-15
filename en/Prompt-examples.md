Prompts to adapt, for every provider. The co-pilot answers in the prompt's language.

![Diagram drawn by the co-pilot from the prompt: a Company pool with Employee, Manager, Purchasing and Accounting lanes, a Request approved? decision, and message flows to a Supplier pool.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/docs/prompt-example.png)

*"Draw a purchase request: the employee enters the request, their manager accepts or rejects it. If accepted, purchasing orders from the supplier, then accounting pays the invoice. If rejected, the employee is told." One message, one pass.*

<details>
<summary>20 demo prompts, ready to copy and paste</summary>

## Model

**From a description**

```text
Draw our customer return process. The customer submits a return request. Customer service checks that the purchase is less than 30 days old: if not, the request is refused and the customer is told why. Otherwise, the warehouse receives the parcel and inspects the item. Accounting then refunds the customer, in full, or half the price if the item is damaged. One lane per department.
```

**From an attached document**

```text
Model the process described in the attached procedure, with one lane per role. Use the wording of the document for the task names. Then list what the document leaves unclear, instead of guessing.
```

Attachment: Word, Excel, PowerPoint, PDF or a whiteboard photo (see [Start from a file](AI-co-pilot)).

**From emails**

```text
Here are the emails exchanged when we took on our last supplier. Draw the process we actually followed, from the first contact to the first order. Add a text annotation on each step that nobody clearly owns.
```

Emails pasted after the prompt, or attached as .eml or .txt.

**Collaboration between organizations**

```text
Model the exchanges between the customer, our company and the carrier, with one pool each. The customer places an order. We confirm it and book the carrier. The carrier picks up the parcel, delivers it, and sends us the proof of delivery. We then invoice the customer.
```

**A step handed to an AI agent**

```text
After "Request received", add an AI agent step "Qualify the request". The agent can read the attachments, look up the customer file and compute the score. An advisor reviews its proposal before the decision. If the agent does not answer within 10 minutes, the request is handled manually.
```

See [Model an AI agent](Model-an-AI-agent-(ad-hoc-sub-process)).

## Bulk changes

**Styling by type or meaning**

```text
Make every manual task orange, with bold text. Put the end events that mean a failure in red.
```

**Types and naming**

```text
Turn every task done by a person into a user task, and every task done by a software system into a service task. Then rename the tasks that do not follow the "verb + object" form.
```

**Deadline on a task**

```text
Add a non-interrupting 3-day timer on the approval task. When it fires, send a reminder to the manager.
```

**Translation**

```text
Translate every label of the diagram into French, keeping the meaning and the naming conventions.
```

## Review, tidy up, export

**BPMN compliance review**

```text
Review this diagram against BPMN best practices. List the problems, most important first, with a concrete fix for each. Do not change anything yet.
```

**Fixes and layout**

```text
Fix the validation errors, then lay the diagram out cleanly. Do not add or remove steps: if a fix would change what the process does, ask me first.
```

**Process summary**

```text
Summarize this process in ten lines at most for a new team member: actors, sequence of steps and decisions.
```

**PDF export**

```text
Export the diagram as a PDF named "Customer returns".
```

The file downloads only when you click **Download**, under the answer.

**Process analysis**

```text
Read the process report, with a 100-token simulation. Suggest three improvements to the process itself, each with the change to the diagram and the expected effect. Do not change anything.
```

**Activity documentation**

```text
Fill in the Documentation field of every activity that has none, in one sentence: who does what, with what result.
```

**Branch probabilities**

```text
Set a probability on each flow leaving an exclusive gateway, based on the labels and the context. List your assumptions.
```

They feed the **Run** button of the heatmap.

**Task forms**

```text
Write the form of each user task: one field per piece of data the person enters, with the right type and the allowed values. Use as keys the variables read by the next gateways and decision tables, then tell me what the data check still flags.
```

Needs the [Task forms](Task-forms) module.

## Structured prompts

For a sharper result on the first try: a role, a context, modeling rules and an expected deliverable. The **Copy** button keeps the line breaks.

**Full process scoping**

```text
Role: you are a senior process analyst, strict about the BPMN 2.0 standard.
Context: an 80-person company. Onboarding a new employee involves HR, the manager, IT and facilities.
Goal: model the process, from the offer being accepted to the end of the probation period.
Modeling rules:
- one lane per actor, named after the role
- tasks named "verb + object", typed as user, service or manual
- a parallel gateway for what is prepared at the same time: workstation, accounts, badge
- a deadline 5 working days before the start date, with a reminder to the team concerned if the equipment is not ready
- two distinct ends: probation confirmed, probation ended
Deliverable: the tidied diagram, then the list of assumptions you made.
```

**Diagnosis, then target version**

```text
Role: continuous improvement consultant.
Step 1, diagnosis: analyze the open diagram without changing it. List the waiting times, duplicate data entry, back-and-forth between lanes, decisions with no owner and paths that lead nowhere.
Step 2, proposal: present at most five improvements, ranked by expected gain, each with the problem, the change to the diagram and the risk.
Step 3, only after I agree: apply the improvements I keep. Keep the names of unchanged steps, color new elements green and modified elements orange, then tidy up the diagram.
Constraint: no regulatory step disappears. When in doubt, ask me.
```

**Several organizations, with exceptions and deadlines**

```text
Context: a car insurance claim between the policyholder, the insurer and the approved garage. One pool per organization, exchanges as message flows.
Happy path: the policyholder files the claim online. The insurer checks the coverage, appoints an assessor, then approves the garage's quote. The garage repairs the car and invoices the insurer, who pays the invoice.
Exceptions to model:
- policy does not cover the claim: reasoned refusal sent to the policyholder, case closed
- missing supporting documents: reminder after 7 days (non-interrupting timer), case closed after 30 days (interrupting timer)
- quote above €5,000: approval by a manager
Requirements: events named as past states ("Claim filed"), an indicative probability on each branch, the Documentation field filled in for each insurer task.
To finish: check the diagram, fix what fails and sum up the process in five lines.
```

</details>

![Version 2: Customer pool linked by message flows, Automation (AI agent) lane and Manage the change subprocess.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/en-exemple-v2.webp)

*Version 2, two pools and a subprocess.*

---

<sub>Page generated from the editor's help (v1.5.3). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
