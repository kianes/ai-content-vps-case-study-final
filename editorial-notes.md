# Editorial Notes — Human Review Decisions

This document records representative changes made during the transition from AI-generated material to the final publication-style article.

The purpose is to make the human editorial layer visible: not just what the AI produced, but how the output was evaluated, constrained, and improved.

---

## Example 1 — Avoiding an absolute performance claim

### AI-style wording

> A VPS is always faster than shared hosting because it provides dedicated resources.

### Final editorial direction

> A VPS can provide more predictable resource allocation and greater control than shared hosting, but performance depends on the provider's infrastructure, workload, configuration, and plan.

### Why I changed it

The original statement treats performance as a universal property of VPS hosting. That is too broad.

The important distinction is between the potential benefits of a VPS and a guaranteed performance outcome.

---

## Example 2 — Clarifying virtual CPU resources

### AI-style wording

> A VPS with four CPUs has four dedicated physical CPU cores.

### Final editorial direction

> A VPS may be assigned four virtual CPUs, but this does not necessarily mean that four physical CPU cores are permanently dedicated to that virtual machine.

### Why I changed it

Virtual CPU allocation is an abstraction provided by the virtualization layer. The relationship between virtual CPUs and physical CPU resources depends on the underlying infrastructure and scheduling model.

This is a good example of a technically plausible statement that becomes misleading when written too literally.

---

## Example 3 — Avoiding an absolute security claim

### AI-style wording

> VPS hosting is completely secure because each virtual server is isolated from the others.

### Final editorial direction

> Virtualization can provide isolation between virtual environments, but a VPS still requires appropriate operating-system, application, access-control, firewall, patching, and backup practices.

### Why I changed it

Isolation is not the same as complete security.

The original wording could lead a beginner to believe that virtualization removes the need for normal security practices.

---

## Example 4 — Explaining control as a trade-off

### AI-style wording

> VPS hosting is better because it gives you full control of the server.

### Final editorial direction

> A VPS can provide substantially more control and configurability than shared hosting, but that control can also mean greater responsibility for configuration, updates, security, monitoring, and backups.

### Why I changed it

“More control” is not automatically “better.”

The final version presents control as a trade-off and connects it to the operational responsibilities that come with it.

---

## Example 5 — Removing provider-specific assumptions

### AI-style wording

> A VPS guarantees dedicated RAM, CPU, and storage performance.

### Final editorial direction

> The resources and performance characteristics of a VPS depend on the provider, plan, virtualization architecture, and resource-allocation model.

### Why I changed it

The original wording makes a provider-independent guarantee that cannot be generalized across VPS products.

---

## Editorial principle

The main editing principle used throughout the project was:

> Prefer precise, qualified statements over persuasive but universal claims.

The objective was not to make the AI output sound less polished. It was to make the content more technically defensible, transparent, and useful to the intended reader.
