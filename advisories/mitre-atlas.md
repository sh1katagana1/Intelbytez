# Advisory - MITRE ATLAS: Adversarial Threat Landscape for AI Systems

***

## Executive summary
MITRE ATLAS (Adversarial Threat Landscape for AI Systems) is a living knowledge base for describing how adversaries attack AI-enabled systems, misuse AI capabilities, and cause harmful autonomous behavior materially enabled by AI. MITRE models adversary **tactics** (the goal or reason for an action) and **techniques** (the method used to achieve it), along with sub-techniques, mitigations, case studies, threat entities, and software. The project is modeled after MITRE ATT&CK and is intended to help security teams reason about, assess, and communicate threats to AI systems. It draws on observed incidents and realistic demonstrations from AI red teams and security researchers. 

The 2026.11 release contains **16 tactics, 137 techniques, and 98 sub-techniques**, plus 44 mitigations, 85 case studies, 50 entities, and 39 software records. A sub-technique specializes a broader technique, therefore, the 137 parent techniques and 98 sub-techniques are separate counts. The total number of technique entries is 235. Technique-to-tactic mappings can be many-to-many, so adding the number of entries shown under every tactic may count some entries more than once. 

ATLAS covers more than model attacks. Its scope includes the surrounding software and infrastructure, training and retrieval data, model interfaces, AI agents and their tools, accounts and credentials, hardware, and the people and workflows connected to AI services. Its matrix includes familiar enterprise intrusion goals as well as two AI-specific organizing concepts: **AI Model Access** and **AI Attack Adaptation**. It also represents techniques across Predictive AI, Generative AI, Agentic AI, and Cyber or enterprise environments, as applicable to each entry.

ATLAS is a descriptive threat framework, not a maturity standard, risk score, compliance checklist, or ordered attack recipe. A technique’s presence in the matrix does not establish that a particular system is vulnerable or that a particular adversary used it. Teams should use it to structure threat modeling, red teaming, incident analysis, and control coverage, then validate relevance and evidence in their own environment.

## How to read ATLAS

- **Tactic:** the adversary’s objective at a point in an operation, such as gaining access, collecting AI artifacts, or affecting system integrity.
- **Technique:** a method an adversary may use to pursue a tactic. Techniques describe behavior at a useful level for threat analysis, not necessarily a specific tool or exploit.
- **Sub-technique:** a more specific variation under a parent technique. For example, a broad data or prompt technique may have distinct direct, indirect, or otherwise specialized forms.
- **Technique identifier:** ATLAS identifiers use the `AML.T` prefix (for example, `AML.T0051`). Sub-techniques append a numeric suffix (for example, `AML.T0000.001`). Tactics use `AML.TA` identifiers.
- **Relationships:** one technique may support more than one tactic, and techniques are not required to occur in a fixed order. The matrix is a navigation and analytic aid, not a step-by-step kill chain.
- **Maturity:** the dataset distinguishes behaviors described as *Realized*, *Demonstrated*, or *Feasible*. These labels help indicate the kind of supporting evidence; they are not a severity ranking or likelihood score.
- **Platform:** technique records identify applicable platform contexts, including Predictive AI, Generative AI, Agentic AI, and Cyber. A technique can apply to more than one.
- **ATT&CK alignment:** an ampersand (`&`) on the ATLAS site marks an entry adapted from or aligned with MITRE ATT&CK. This reflects overlap with conventional enterprise behavior; ATLAS adds AI-specific context and coverage.

For exact, current wording, evidence, platforms, references, sub-techniques, and relationships, use the [ATLAS website](https://atlas.mitre.org/) or the [versioned 2026.11 data file](https://github.com/mitre-atlas/atlas-data/blob/main/dist/v6/ATLAS-2026.11.yaml). The descriptions below explain the purpose of each tactic and summarize the technique families represented under it; they are an orientation to the catalog, not replacements for MITRE’s entry-level definitions.

## Tactics and technique coverage

The tactics are presented in ATLAS matrix order. Counts change between releases, and a technique can be mapped to multiple tactics. The names in bold are technique examples or families from the ATLAS catalog. Consult the linked release data for the complete entry list and exact mappings.

### 1. Reconnaissance — `AML.TA0002`

**Goal:** Gather information about a target’s AI systems, people, research, and deployment choices to plan or tailor later activity.

**Technique coverage:** 
1. Public research and technical databases
2. AI vulnerability and exposure research
3. Victim-owned websites
4. Application and source-code repositories
5. Active scanning
6. Identification of targets indexed by retrieval-augmented generation (RAG)
7. Increasingly autonomous reconnaissance. 

Examples include **Search Open Technical Databases** (`AML.T0000`), **Search Application Repositories**, **Search Victim-Owned Websites**, **Active Scanning**, **Gather RAG-Indexed Targets**, and **Autonomous Reconnaissance**. Reconnaissance can reveal model families, exposed services, integrations, data sources, agent entry points, and likely attack paths.

**Defensive focus:** 
1. Limit unnecessary disclosure of AI architecture and deployment details
2. Monitor scanning and enumeration of AI endpoints, repositories, and agent trigger channels
3. Treat public information as useful targeting context even when it is not itself sensitive.

### 2. Resource Development — `AML.TA0003`

**Goal:** Obtain, create, or compromise resources that can support an operation.

**Technique coverage:** 
1. Acquiring AI models, datasets, tools, accounts, infrastructure, and other artifacts developing capabilities
2. Publishing poisoned or deceptive artifacts
3. Staging capabilities for later use. 

Examples include **Acquire Public AI Artifacts**, **Acquire Infrastructure**, **Develop Capabilities**, **Obtain Capabilities**, **Establish Accounts**, **Publish Poisoned AI Artifacts** (including models, datasets, or agent tools), **Publish Hallucinated Entities**, and **Stage Capabilities**. This tactic concerns reusable preparation; the later adaptation of those resources to a particular target is covered by AI Attack Adaptation.

**Defensive focus:** 
1. Establish provenance and integrity checks for models, datasets, packages, agent tools, and containers
2. Review accounts and infrastructure used in AI development
3. Maintain an AI bill of materials and trusted-source policy.

### 3. AI Attack Adaptation — `AML.TA0001`

**Goal:** Turn general capabilities, target knowledge, objectives, or observations into outputs adapted to a target or current operational conditions. This tactic was previously named **AI Attack Staging**, its identifier remains the same.

**Technique coverage:** 
1. Crafting adversarial data, prompts, retrieval content, deepfakes, or malicious commands
2. Manipulating or replicating model behavior
3. Verifying an attack
4. Adapting actions or tool instructions for autonomous agents. 

Examples include **Craft Adversarial Data**, **LLM Prompt Crafting**, **Retrieval Content Crafting**, **Generate Deepfakes**, **Generate Malicious Commands**, **Manipulate AI Model Artifact**, **Replicate AI Model Behavior**, **Autonomous Attack-Path Adaptation**, and **Autonomous Attack Orchestration**. The category captures preparation and iterative tailoring that can happen before access and repeatedly during an operation.

**Defensive focus:** 
1. Test systems against target-relevant adversarial inputs
2. Monitor repeated probing and adaptation patterns
3. Ensure that downstream tools and workflows do not treat model-generated content as trusted instructions by default.

### 4. Initial Access — `AML.TA0004`

**Goal:** Establish an initial foothold in an AI system or the network, device, service, or workflow that hosts or uses it.

**Technique coverage:** Conventional entry vectors adapted to AI deployments, including **Phishing**, **Valid Accounts**, **Supply Chain Compromise**, exploitation of public-facing applications, drive-by compromise, crafted links, and exposed or misconfigured AI services. AI-specific paths include prompt infiltration through public-facing applications and exploitation of automated artifact-processing pipelines. Initial access may target a model-serving endpoint, a development or deployment system, a user, an edge device, or an AI-enabled product.

**Defensive focus:** 
1. Harden and patch exposed services
2. Protect identities and secrets
3. Review AI and software supply chains
4. Isolate artifact-processing pipelines
5. Include AI services, agent builders, and model registries in external attack-surface management.

### 5. AI Model Access — `AML.TA0000`

**Goal:** Obtain some level of access to an AI model, from direct access to its internals to indirect interaction through an API or AI-enabled product.

**Technique coverage:** **Full AI Model Access**, **AI Model Inference API Access**, access through an **AI-Enabled Product or Service**, and **Physical Environment Access** to the sensors or surroundings supplying model inputs. The level of access affects what an adversary can observe, infer, manipulate, or feed into the system. Model access can support attack development as well as direct operations.

**Defensive focus:** 
1. Apply least privilege to models and supporting artifacts
2. Separate training, evaluation, and production access
3. Rate-limit and monitor inference interfaces
4. Protect model files and weights
5. Secure the physical environment and sensors where relevant.

### 6. Execution — `AML.TA0005`

**Goal:** Run adversary-controlled code or cause an AI component, agent, user, or system to perform an action.

**Technique coverage:** **Command and Scripting Interpreter**, **User Execution**, **LLM Prompt Injection**, **AI Agent Tool Invocation**, **Deploy AI Agent**, and exploitation of AI artifact loaders or processing systems. Execution can occur through ordinary software mechanisms or through an AI component that interprets an instruction and invokes a connected capability. Tool invocation is especially important for agentic systems because the model’s effective reach depends on the authority granted to its tools.

**Defensive focus:** 
1. Constrain tool permissions and execution environments
2. Require validation and authorization for consequential actions
3. Sandbox untrusted artifacts
4. Log prompts, tool calls, and resulting actions with appropriate privacy controls
5. Separate instructions from untrusted content.

### 7. Persistence — `AML.TA0006`

**Goal:** Maintain access or preserve an adversary’s influence through restarts, credential changes, model updates, or other interruptions.

**Technique coverage:** 
1. Creating accounts
2. modifying agent configurations
3. poisoning training data, RAG stores, or agent memory and learning environments
4. persisting through AI artifacts
5. prompt self-replication. 

Examples include **Create Account**, **Modify AI Agent Configuration**, **Training Data Poisoning**, **RAG Poisoning**, **AI Agent Context Poisoning**, **AI Agent Tool Data Poisoning**, and **LLM Prompt Self-Replication**. Persistence may be embedded in data or configuration and can survive after the initial intrusion path is closed.

**Defensive focus:** 
1. Track changes to models, datasets, retrieval indexes, agent instructions, tools, and identities
2. Use signed and versioned artifacts
3. Review unexpected configuration changes
4. Support rollback to known-good state.

### 8. Privilege Escalation — `AML.TA0012`

**Goal:** Gain permissions beyond the adversary’s existing level, including elevated access to AI data, infrastructure, tools, or administrative functions.

**Technique coverage:** Exploiting weaknesses or misconfigurations, abusing legitimate access, and escaping a restricted execution boundary. 

Examples include **Exploitation for Privilege Escalation**, **Escape to Host**, and abuse of overly permissive AI agent or service identities. In AI environments, a seemingly narrow foothold can become high impact if an agent, notebook, pipeline, or model-serving identity has broad access to data or infrastructure.

**Defensive focus:** 
1. Enforce least privilege for people, services, and agents
2. Isolate workloads; protect administrative interfaces
3. Test privilege boundaries between AI components, tool runners, data stores, and hosts.

### 9. Defense Evasion — `AML.TA0007`

**Goal:** Avoid or impair detection and defenses, including AI-enabled security controls.

**Technique coverage:** 
1. Evading AI models or detectors
2. Manipulating model files or artifacts to impair scanning
3. Obfuscating files or information
4. Masquerading
5. Tampering with AI model behavior
6. Exploiting weaknesses in artifact inspection or security analytics. 

Examples include **Evade AI Model**, **Obfuscated Files or Information**, **Masquerading**, **Corrupt AI Model Files to Impair Scanning**, **Manipulate AI Model Artifact**, and **Manipulate AI Model at Runtime**. Some techniques target the security model itself; others make malicious artifacts or actions harder to identify.

**Defensive focus:** 
1. Validate models and artifacts independently of a single AI-based scanner
2. Preserve provenance and integrity evidence
3. Use layered detection
4. Monitor for changes to model behavior, security pipelines, and inspection results.

### 10. Credential Access — `AML.TA0013`

**Goal:** Obtain credentials, tokens, keys, or other secrets that enable access to AI services, data, infrastructure, and accounts.

**Technique coverage:** Credential theft or extraction using conventional enterprise methods, plus theft of API keys and secrets used by AI applications, models, notebooks, agent tools, and cloud services. A compromised AI integration can expose credentials through its environment, logs, configuration, or delegated access.

**Defensive focus:** 
1. Keep credentials out of prompts, datasets, source code, and model outputs
2. Use short-lived scoped credentials and managed secret stores
3. Rotate exposed keys
4. Monitor use of AI service credentials for unexpected locations, volumes, or actions.

### 11. Discovery — `AML.TA0008`

**Goal:** Understand the compromised environment and identify AI assets, data, services, tools, identities, and paths that can advance the operation.

**Technique coverage:** 
1. Discovering AI artifacts and model families
2. Identifying agent configurations and runtime capabilities
3. Enumerating enterprise resources, cloud services, processes, and AI infrastructure
4. Reconstructing an agent’s environment. 

Examples include **Discover AI Artifacts**, **Discover AI Model Family**, **Discover AI Agent Runtime Capabilities**, **AI Agent Environment Reconstruction**, and enterprise resource or environment discovery. Discovery may reveal the model, its tools, reachable data, and the authority available to the agent.

**Defensive focus:** 
1. Inventory AI assets and dependencies
2. Monitor unusual enumeration of model registries, vector databases, experiment trackers, notebooks, and agent tools
3. Make service boundaries and ownership visible to defenders.

### 12. Lateral Movement — `AML.TA0015`

**Goal:** Move from an initial foothold to other systems or components in the AI environment.

**Technique coverage:** Pivoting across enterprise services, AI development and operations systems, model registries, experiment trackers, vector databases, notebooks, training pipelines, and agent-connected resources. Techniques include exploitation of remote services and misuse of credentials or trusted connections. Agents may be attractive pivots because their permissions can exceed those of the user who initiated a task.

**Defensive focus:** 
1. Segment AI lifecycle components and environments
2. Restrict network paths between inference, training, data, and control planes
3. Audit cross-service identities
4. Alert on unusual connections from model and agent workloads.

### 13. Collection — `AML.TA0009`

**Goal:** Gather AI artifacts and related information needed for the adversary’s objective or a later operation.

**Technique coverage:** Collecting models, datasets, prompts, outputs, RAG content, AI service data, agent tool data, and other information from repositories, registries, object stores, and connected services. 

Examples include **AI Artifact Collection**, **Data from AI Services**, **Data from AI Services: RAG Databases**, **Data from AI Services: AI Agent Tools**, and collection of model outputs or training-data information. Collection is distinct from exfiltration: it describes gathering data, while exfiltration describes moving it out.

**Defensive focus:** 
1. Classify and protect AI artifacts and data sources
2. Log sensitive reads and bulk access
3. Apply access controls to retrieval stores and tools
4. Review what data an AI service is permitted to expose in responses.

### 14. Command and Control — `AML.TA0014`

**Goal:** Communicate with and direct compromised systems, agents, or infrastructure.

**Technique coverage:** Establishing communication channels and controlling compromised resources, sometimes through ordinary web traffic, remote services, or agent messaging. ATLAS includes **Cyber Communication Channel** and autonomous-agent communication forms such as direct agent communication or communication via shared artifacts. In agentic environments, coordination can be distributed across agents, tools, or shared state rather than a single obvious controller.

**Defensive focus:** 
1. Monitor outbound connections and agent-to-agent pathways
2. Restrict egress
3. Identify unexplained shared artifacts or coordination channels
4. Record tool and workflow provenance so that autonomous actions can be traced.

### 15. Exfiltration — `AML.TA0010`

**Goal:** Remove AI artifacts or other information from the target environment.

**Technique coverage:** Moving data through an inference API, an AI application’s user interface, agent tools, command-and-control channels, or alternate channels. 

Examples include **Exfiltration via AI Inference API**, **Exfiltration via AI User Interface**, and **Exfiltration via AI Agent Tool Invocation**. Exfiltrated material can include model weights, prompts, training or retrieval data, credentials, and sensitive information surfaced in model outputs.

**Defensive focus:** 
1. Apply egress controls and data-loss monitoring to AI endpoints and tool integrations
2. Constrain response and export capabilities
3. Detect unusual query and output patterns
4. Test whether sensitive data can be induced to appear in user-visible or agent-generated content.

### 16. Impact — `AML.TA0011`

**Goal:** Disrupt availability, undermine integrity, create harmful outcomes, or erode confidence in AI systems and their outputs.

**Technique coverage:** 
1. Poisoning or tampering with models and data
2. Causing harmful or misleading outputs
3. Degrading or denying service
4. Manipulating recommendations and decisions
5. Exploiting hardware or accelerator behavior
6. Causing reputational, operational, or financial harms. 

Examples include **Poison AI Model** and its training-data, training-process, and model-update variations; **Manipulate AI Model at Runtime**; **Induce Hardware Faults**; **Activate Hardware Trojan**; **Cost Harvesting**; and **External Harms**. Impact can be direct (service disruption) or subtle (a model continues to run while producing attacker-favorable behavior).

**Defensive focus:** 
1. Protect model and data integrity through provenance, validation, monitoring, and rollback
2. Test availability and resource-consumption limits
3. Define human review for high-impact decisions
4. Monitor outcome quality and drift as well as infrastructure health.

## Applying ATLAS in security work

1. **Define the system boundary.** Include models, datasets, RAG stores, prompts and templates, agent planners and memory, tools, APIs, identity systems, cloud infrastructure, hardware, users, and operational workflows.
2. **Choose relevant platforms and use cases.** Map each component to the ATLAS platform contexts that apply: Predictive AI, Generative AI, Agentic AI, and Cyber. A traditional enterprise technique may still be relevant when the target includes AI assets.
3. **Select plausible tactics and techniques.** Start with the system’s exposure, trust boundaries, data sensitivity, autonomy, and tool permissions. Do not assume every ATLAS entry applies to every AI deployment.
4. **Map controls and telemetry.** For each selected behavior, identify preventive controls, monitoring sources, response actions, and evidence gaps. Use the linked ATLAS mitigations and case studies to extend the analysis.
5. **Test safely and specifically.** Use authorized red teaming or validation to establish whether a technique is feasible in the actual environment and whether controls detect or constrain it.
6. **Record version and evidence.** Cite the ATLAS release and technique ID. Separate observed behavior from a hypothesized path, and preserve the evidence supporting each mapping.
7. **Revisit the mapping.** ATLAS is a living knowledge base. Review new releases when AI architecture, tools, threats, or assessment scope changes.

## Scope and limitations

- ATLAS catalogs adversary behavior, it does not prescribe a single secure architecture or guarantee that an unmapped attack is impossible.
- Technique mappings are analytic relationships, not proof of causation or proof that an attack occurred.
- AI risks also arise from design flaws, accidents, misuse, and harmful outputs without a malicious adversary. Those issues may require additional safety, privacy, reliability, and governance frameworks alongside ATLAS.
- A technique name alone is not a detection rule. Defenders need local telemetry, context, baselines, and tested response procedures.
- Counts and labels are version-dependent. Renames and reorganizations occur; for example, AI Attack Staging became AI Attack Adaptation in release 2026.08. Preserve identifiers and release references when maintaining historical mappings.

## References

- [MITRE ATLAS website and live matrix](https://atlas.mitre.org/)
- [ATLAS data repository and releases](https://github.com/mitre-atlas/atlas-data/releases)
- [ATLAS 2026.11 release notes](https://github.com/mitre-atlas/atlas-data/releases/tag/v2026.11)
- [ATLAS 2026.11 machine-readable YAML](https://github.com/mitre-atlas/atlas-data/blob/main/dist/v6/ATLAS-2026.11.yaml)
- [ATLAS website update history](https://github.com/mitre-atlas/atlas-website/tree/main/public/content/update-files)
