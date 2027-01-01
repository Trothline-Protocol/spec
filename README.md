Copyright (c) 2026 Trothline Limited. Licensed under the Apache License, Version 2.0 ([http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0)).

**Document Version:** 1.0.0-draft  
**Status:** Draft for public comment. Not ready for production use.  
**Effective Date:** September 24, 2026  
**Copyright:** Copyright (c) 2026 Trothline Limited  
**License:** Licensed under the Apache License, Version 2.0 ([http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0))

# **Trothline Protocol: identity, routing and delegation auditing for autonomous AI agents**

**A Proposed Telecom-Inspired Open Standard for Global Autonomous AI Agent Identity, Routing, and Delegation Auditing.**

# **Overview**

Trothline Protocol adapts proven telecommunications architectural patterns (IMSI/MSISDN/HLR/CDR) to autonomous AI agent networks. It aims to solve the *N × M* credential and identity state explosion by reducing key management complexity to *O(N)* linear scaling, decoupling persistent cryptographic identities from dynamic operational endpoints, and generating Call Detail Record (CDR) audit trails.

# **Key Architectural Layers**

* **Layer 1: Two-Tier Identity Model (IMSI/MSISDN/HLR Equivalent)**
  * *Permanent Cryptographic Identity (Kpriv\_perm):* Secured in HSM/TEE enclaves; never exposed operationally.
  * *Rotatable Public Address (ADDRdyn):* Dynamic, routable address rotated periodically or per-session to prevent endpoint tracking.
  * *Central Trothline Registry:* Authoritative lookup resolving active public addresses to persistent identities and access policies.
* **Layer 2: Inline Policy Enforcement Proxy**
  * Intercepts outbound/inbound agent traffic, verifies cryptographic signatures, validates schemas, and enforces access control rules prior to downstream tool execution.
* **Layer 3: Transactional Delegation Auditing (CDR Model)**
  * Generates linear Call Detail Record (CDR) logs with parent-child transaction headers (*TXparent* → *TXchild*) to audit multi-hop agent delegation chains.

# **Try the Example (Python)**

A short Python example is in Appendix A.2 of [SPECIFICATION.md](SPECIFICATION.md). To try it, save that code as `trothline_proxy.py` and run the code below from the same folder.

The example is for illustration only. It signs payloads and creates headers and audit entries, but it does not conform to the specification, contact a registry, verify incoming signatures or enforce access policies. Do not use it in production.

## **Basic Usage**

```py
from trothline_proxy import TrothlineProxyMiddleware

# Initialize proxy with Trothline Registry URL and signing secret
proxy = TrothlineProxyMiddleware(
    registry_url="https://registry.trothline.org",
    secret_key="your_secure_secret_key"
)

# Intercept and sign an agent delegation payload
result = proxy.process_request(
    agent_id="agent_imsi_101",
    rotatable_address="msisdn_rot_alpha_001",
    payload={"action": "execute_tool", "tool": "data_parser", "params": {"file_id": "doc_101"}}
)

print("Headers:", result["headers"])
print("CDR Audit Entry:", result["cdr_record"])
```

# **Conformance Tests**

The conformance test suite has not been published yet. Appendix A.3 of [SPECIFICATION.md](SPECIFICATION.md) describes what it is intended to verify.

# **Repository Structure**

* [SPECIFICATION.md](SPECIFICATION.md): Trothline Protocol Technical Specification, including an illustrative Python example and a list of known gaps.
* [GOVERNANCE.md](GOVERNANCE.md): Governance structure, intellectual property policy and RFC process.
* [PRESS_RELEASE.md](PRESS_RELEASE.md): Press release.
* [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md): Apache License 2.0, copyright and trade mark notice.

# **Planned Framework Integrations**

The following integrations are planned and are not yet available in this repository:

* **LangChain:** Middleware wrappers and tool callbacks to inject X-TRTH-\* parent-child transaction headers and emit Call Detail Record (CDR) audit entries across multi-step execution chains.
* **AutoGen:** Conversational middleware adapters to manage dynamic address rotation and parent-child header propagation (X-TRTH-Parent-TX) across nested group chat conversations.
* **CrewAI:** Task and tool execution wrappers, using a **@trothline\_enforce** decorator, to provide payload signing and delegation audit trails for role-based agent fleets.

# **Specification & Governance**

* **Specification Text:** Licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).
* **Example Code:** Licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0) (includes standard copyright headers and NOTICE requirements).
* **Patent Policy:** Patent rights are covered by section 3 of the Apache License 2.0. See section 2.3 of [GOVERNANCE.md](GOVERNANCE.md).
* **Trade Marks:** Trothline™ and Trothline Protocol™ are trade marks of Trothline Limited. See [NOTICE.md](NOTICE.md).

# **Community & Contributing**

We welcome comments and suggestions from framework maintainers, enterprise security architects, and AI safety researchers. Please open a GitHub issue. We are not accepting pull requests from outside contributors until the Contributor License Agreement is published. The change process and code of conduct are in [GOVERNANCE.md](GOVERNANCE.md).
