# Fact-Check Notes

This document records the main technical claims checked during the editorial process. It is not intended to be a complete technical specification of every VPS platform.

## Claim 1 — A VPS is a virtualized computing environment

**Working statement:** A VPS is a virtual server environment backed by physical infrastructure.

**Assessment:** Supported.

**Reasoning:** Virtualization allows multiple virtual machines to run on shared physical hardware. A VM presents virtualized CPU, memory, networking, and storage to the guest operating system.

**References:**

- Red Hat — What is virtualization?
  https://www.redhat.com/en/topics/virtualization/what-is-virtualization
- Red Hat — What is a virtual machine?
  https://www.redhat.com/en/topics/virtualization/what-is-a-virtual-machine

## Claim 2 — A hypervisor manages access to physical resources

**Working statement:** A hypervisor is a virtualization layer that manages virtual machines and their access to physical resources.

**Assessment:** Supported.

**Reference:**

- Red Hat — What is a hypervisor?
  https://www.redhat.com/en/topics/virtualization/what-is-a-hypervisor

## Claim 3 — Virtual resources should not automatically be described as permanently dedicated physical hardware

**Working statement:** A VPS specification such as virtual CPUs should not automatically be interpreted as an equivalent number of physically dedicated CPU cores.

**Assessment:** Requires qualification, but appropriate for the article.

**Reasoning:** Resource scheduling and allocation depend on the virtualization platform and service configuration. The article therefore avoids promising a fixed mapping between virtual resources and physical hardware.

**Reference:**

- Red Hat — What is a hypervisor?
  https://www.redhat.com/en/topics/virtualization/what-is-a-hypervisor

## Claim 4 — VPS, shared hosting, and dedicated hosting involve different infrastructure models

**Working statement:** Shared hosting, VPS hosting, and dedicated hosting represent different levels of physical-resource sharing and customer control.

**Assessment:** Supported as a general comparison, with provider-specific variation.

**Reference:**

- AWS — What is VPS? Virtual Private Server Explained
  https://aws.amazon.com/what-is/vps/

## Claim 5 — A VPS is not automatically “faster” than shared hosting

**Working statement:** Performance depends on workload, hardware, virtualization architecture, configuration, and provider implementation.

**Assessment:** Appropriate qualification.

**Reasoning:** A blanket “VPS is faster” statement is too broad. The practical advantage may instead be greater control, configurability, or more predictable resource behavior depending on the service.

**Reference:**

- AWS — What is VPS? Virtual Private Server Explained
  https://aws.amazon.com/what-is/vps/

## Claim 6 — A VPS is not automatically secure

**Working statement:** Virtualization and isolation do not eliminate the need for operating-system, application, credential, firewall, patching, and backup practices.

**Assessment:** Appropriate qualification.

**Editorial decision:** The article avoids presenting VPS isolation as a complete security guarantee.

## Verification policy

For production publication, provider-specific claims should be checked against the provider's current documentation rather than generalized from this case study.

The article intentionally avoids:

- provider-specific CPU guarantees
- provider-specific network guarantees
- uptime guarantees
- pricing claims
- security guarantees
- claims about a particular hypervisor being universally superior
