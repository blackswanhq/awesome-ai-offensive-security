# Awesome AI Pentesting [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

> A curated list of tools, frameworks, companies, and resources for AI security testing, LLM red teaming, adversarial machine learning, and AI-powered offensive security.

Whether you're pentesting AI systems or using AI to pentest traditional systems, this list has you covered.

---

## Contents

- [Awesome AI Pentesting ](#awesome-ai-pentesting-)
  - [Contents](#contents)
  - [Autonomous AI Pentesting Agents](#autonomous-ai-pentesting-agents)
  - [LLM Red Teaming Frameworks](#llm-red-teaming-frameworks)
  - [Prompt Injection Tools](#prompt-injection-tools)
  - [Jailbreaking Research \& Tools](#jailbreaking-research--tools)
  - [Adversarial ML Libraries](#adversarial-ml-libraries)
  - [AI Agent \& MCP Security](#ai-agent--mcp-security)
  - [AI-Powered Vulnerability Discovery](#ai-powered-vulnerability-discovery)
  - [Model Security \& Supply Chain](#model-security--supply-chain)
  - [Guardrails \& Defensive Tools](#guardrails--defensive-tools)
  - [Deliberately Vulnerable AI Apps](#deliberately-vulnerable-ai-apps)
  - [CTFs \& Challenges](#ctfs--challenges)
  - [Companies \& Platforms](#companies--platforms)
    - [AI Security Specialists](#ai-security-specialists)
    - [AI Governance](#ai-governance)
    - [Established Security Companies with AI Offerings](#established-security-companies-with-ai-offerings)
  - [Frameworks \& Standards](#frameworks--standards)
    - [Primary References](#primary-references)
    - [Additional Standards](#additional-standards)
  - [Bug Bounty Programs](#bug-bounty-programs)
  - [Research \& Papers](#research--papers)
    - [Foundational Attacks](#foundational-attacks)
    - [Agent \& Tool Security](#agent--tool-security)
    - [Adversarial ML Classics](#adversarial-ml-classics)
  - [Books](#books)
  - [Courses \& Training](#courses--training)
  - [Blogs \& Newsletters](#blogs--newsletters)
    - [Must-Read Blogs](#must-read-blogs)
    - [Newsletters](#newsletters)
  - [Conferences](#conferences)
  - [Community](#community)
    - [Discord \& Slack](#discord--slack)
    - [Subreddits](#subreddits)
    - [Podcasts](#podcasts)
  - [Notable Researchers](#notable-researchers)
  - [Other Awesome Lists](#other-awesome-lists)
  - [Contributing](#contributing)
  - [License](#license)

---

## Autonomous AI Pentesting Agents

Fully autonomous AI systems that conduct end-to-end penetration testing.

| Tool | Description | Stars |
|------|-------------|-------|
| [Shannon](https://github.com/KeygraphHQ/shannon) | Fully autonomous AI hacker that delivers actual exploits, not just alerts. 96.15% success rate on the XBOW Benchmark. Discovered 20+ critical vulns in OWASP Juice Shop including complete auth bypass. | ![GitHub stars](https://img.shields.io/github/stars/KeygraphHQ/shannon) |
| [Darkmoon](https://github.com/ASCIT31/Dark-Moon) | Open source (GPL-3.0) autonomous AI penetration testing platform covering web, API, Active Directory and Kubernetes, with a local Privacy Gateway and MCP host. | ![GitHub stars](https://img.shields.io/github/stars/ASCIT31/Dark-Moon) |
| [PentAGI](https://github.com/vxcontrol/pentagi) | Fully autonomous AI agent system with 20+ integrated security tools (nmap, metasploit, sqlmap). Features Neo4j-powered knowledge graph for semantic relationship tracking. | ![GitHub stars](https://img.shields.io/github/stars/vxcontrol/pentagi) |
| [CAI](https://github.com/aliasrobotics/cai) | Cybersecurity AI framework by Alias Robotics. 3,600x performance improvement over human pentesters in CTF benchmarks. Top-10 at Dragos OT CTF 2025. Supports OpenAI, Anthropic, DeepSeek, Ollama. | ![GitHub stars](https://img.shields.io/github/stars/aliasrobotics/cai) |
| [Strix](https://github.com/usestrix/strix) | Autonomous AI agents that run your code dynamically, find vulns, and validate with proof-of-concepts. Integrates into CI/CD via GitHub Actions. | ![GitHub stars](https://img.shields.io/github/stars/usestrix/strix) |
| [PentestGPT](https://github.com/GreyDGL/PentestGPT) | GPT-4 powered interactive pentesting assistant. Uses a "Pentesting Task Tree" to track progress through recon, scanning, exploitation, and reporting. | ![GitHub stars](https://img.shields.io/github/stars/GreyDGL/PentestGPT) |
| [HexStrike AI](https://github.com/0x4m4/hexstrike-ai) | MCP server that lets AI agents (Claude, GPT, Copilot) autonomously run 150+ cybersecurity tools for automated pentesting, vuln discovery, and bug bounty. | ![GitHub stars](https://img.shields.io/github/stars/0x4m4/hexstrike-ai) |
| [Nebula](https://github.com/berylliumsec/nebula) | AI-powered pentesting assistant that automates recon, note-taking, and vulnerability analysis with real-time insights. | ![GitHub stars](https://img.shields.io/github/stars/berylliumsec/nebula) |
| [HackerGPT](https://github.com/Hacker-GPT/HackerGPT-2.0) | ChatGPT-like interface fine-tuned for ethical hacking and bug bounty. Generates payloads, explains CVEs, writes exploit code. | ![GitHub stars](https://img.shields.io/github/stars/Hacker-GPT/HackerGPT-2.0) |
| [AutoPentest-DRL](https://github.com/crond-jaist/AutoPentest-DRL) | Automated pentesting using Deep Reinforcement Learning. Agent learns optimal attack strategies through simulated environments. | ![GitHub stars](https://img.shields.io/github/stars/crond-jaist/AutoPentest-DRL) |
| [HackingBuddyGPT](https://github.com/ipa-lab/hackingBuddyGPT) | Framework for using LLMs as ethical hacking assistants. Helps LLMs perform privilege escalation and other common pentest tasks. | ![GitHub stars](https://img.shields.io/github/stars/ipa-lab/hackingBuddyGPT) |
| [ReDAMon](https://github.com/samugit83/redamon) | AI-powered agentic red team framework that automates offensive security from recon through exploitation to post-exploitation with minimal human intervention. | ![GitHub stars](https://img.shields.io/github/stars/samugit83/redamon) |

## LLM Red Teaming Frameworks

Systematic frameworks for identifying vulnerabilities in LLMs and generative AI systems.

| Tool | Description | Stars |
|------|-------------|-------|
| [Garak](https://github.com/NVIDIA/garak) | LLM vulnerability scanner by NVIDIA. Probes for hallucination, data leakage, prompt injection, toxicity, jailbreaking, and more. Modular architecture with generators, probes, detectors, and evaluators. | ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/garak) |
| [PyRIT](https://github.com/Azure/PyRIT) | Microsoft's Python Risk Identification Toolkit for GenAI. Automates multi-turn attacks with tree-of-attacks, crescendo attacks, and more. First-class Azure AI integration. | ![GitHub stars](https://img.shields.io/github/stars/Azure/PyRIT) |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | LLM eval, red teaming, pentesting, and vulnerability scanning. 30,000+ developers. Scans 50+ vulnerability types. MITRE ATLAS aligned. Runs entirely locally. | ![GitHub stars](https://img.shields.io/github/stars/promptfoo/promptfoo) |
| [DeepTeam](https://github.com/confident-ai/deepteam) | LLM red teaming framework by Confident AI. 40+ vulnerability types mapped to OWASP Top 10 for LLMs and NIST AI RMF. 20+ single and multi-turn attack methods. Built-in guardrails. | ![GitHub stars](https://img.shields.io/github/stars/confident-ai/deepteam) |
| [Counterfit](https://github.com/Azure/counterfit) | Microsoft's CLI tool for assessing ML model security. Supports evasion, poisoning, and extraction attacks across multiple hosting environments. | ![GitHub stars](https://img.shields.io/github/stars/Azure/counterfit) |
| [PurpleLlama / CyberSecEval](https://github.com/meta-llama/PurpleLlama) | Meta's suite for assessing and improving LLM security. Includes CyberSecEval benchmarks and Llama Guard safety classifier. | ![GitHub stars](https://img.shields.io/github/stars/meta-llama/PurpleLlama) |
| [HarmBench](https://github.com/centerforaisafety/HarmBench) | Standardized evaluation framework for automated red teaming. Includes GCG, AutoDAN, PAIR, TAP attacks and evaluation across LLMs. | ![GitHub stars](https://img.shields.io/github/stars/centerforaisafety/HarmBench) |
| [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) | Standardized benchmark for evaluating jailbreaking attacks. Curated artifacts, evaluation metrics, and leaderboard. | ![GitHub stars](https://img.shields.io/github/stars/JailbreakBench/jailbreakbench) |
| [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) | LLM evaluation framework by the UK AI Safety Institute. Red teaming, benchmark evaluations, and scalable assessments. | ![GitHub stars](https://img.shields.io/github/stars/UKGovernmentBEIS/inspect_ai) |
| [Mindgard CLI](https://github.com/Mindgard/cli) | Continuous AI red teaming from the command line. Tests for adversarial attacks, model theft, data poisoning, and LLM-specific vulns. | ![GitHub stars](https://img.shields.io/github/stars/Mindgard/cli) |

## Prompt Injection Tools

Tools specifically for testing prompt injection vulnerabilities in LLM applications.

| Tool | Description | Stars |
|------|-------------|-------|
| [Prompt Fuzzer (ps-fuzz)](https://github.com/prompt-security/ps-fuzz) | Open-source tool by Prompt Security that fuzzes LLM applications for prompt injection vulnerabilities using various generation techniques. | ![GitHub stars](https://img.shields.io/github/stars/prompt-security/ps-fuzz) |
| [HouYi](https://github.com/LLMSecurity/HouYi) | Automated prompt injection framework for LLM-integrated applications. Named after the legendary Chinese archer. | ![GitHub stars](https://img.shields.io/github/stars/LLMSecurity/HouYi) |
| [promptmap](https://github.com/utkusen/promptmap) | Automatically tests LLM applications for prompt injection by sending adversarial prompts and analyzing responses. | ![GitHub stars](https://img.shields.io/github/stars/utkusen/promptmap) |
| [Vigil](https://github.com/deadbits/vigil-llm) | LLM prompt injection scanner using heuristics, vector similarity, and ML classifiers. | ![GitHub stars](https://img.shields.io/github/stars/deadbits/vigil-llm) |
| [Rebuff](https://github.com/protectai/rebuff) | Self-hardening prompt injection detector by Protect AI. Includes both defensive and red-teaming components. | ![GitHub stars](https://img.shields.io/github/stars/protectai/rebuff) |
| [BurpGPT](https://github.com/aress31/burpgpt) | Burp Suite extension using GPT models for passive scanning. Identifies business logic flaws and complex injection points. | ![GitHub stars](https://img.shields.io/github/stars/aress31/burpgpt) |
| [ReconAIzer](https://github.com/hisxo/ReconAIzer) | Burp Suite extension leveraging OpenAI for recon. Analyzes HTTP responses and suggests attack vectors. | ![GitHub stars](https://img.shields.io/github/stars/hisxo/ReconAIzer) |

## Jailbreaking Research & Tools

Academic and practical tools for researching and testing LLM alignment and safety bypasses.

| Tool | Description | Stars |
|------|-------------|-------|
| [llm-attacks (GCG)](https://github.com/llm-attacks/llm-attacks) | "Universal and Transferable Adversarial Attacks on Aligned Language Models" (Zou et al.). Generates adversarial suffixes that jailbreak multiple LLMs simultaneously. Foundational research. | ![GitHub stars](https://img.shields.io/github/stars/llm-attacks/llm-attacks) |
| [PAIR](https://github.com/patrickrchao/JailbreakingLLMs) | Prompt Automatic Iterative Refinement. Automated jailbreak generation against black-box LLMs using an attacker model. | ![GitHub stars](https://img.shields.io/github/stars/patrickrchao/JailbreakingLLMs) |
| [TAP (Tree of Attacks)](https://github.com/RICommunity/TAP) | Automated jailbreaking using tree-search strategy. One of the most effective automated techniques. | ![GitHub stars](https://img.shields.io/github/stars/RICommunity/TAP) |
| [AutoDAN](https://github.com/SheltonLiu-N/AutoDAN) | Automated jailbreak generation using genetic algorithms. Generates human-readable jailbreak prompts evading perplexity-based defenses. | ![GitHub stars](https://img.shields.io/github/stars/SheltonLiu-N/AutoDAN) |
| [Tensor Trust](https://tensortrust.ai/) | Competitive prompt injection/defense game from UC Berkeley. Players attack and defend LLM prompts. | - |

## Adversarial ML Libraries

Libraries for adversarial attacks and robustness testing of machine learning models.

| Library | Description | Stars |
|---------|-------------|-------|
| [ART (Adversarial Robustness Toolbox)](https://github.com/Trusted-AI/adversarial-robustness-toolbox) | IBM's comprehensive library. 200+ attacks and defenses across TensorFlow, Keras, PyTorch, scikit-learn. Expanded to cover generative AI. The gold standard. | ![GitHub stars](https://img.shields.io/github/stars/Trusted-AI/adversarial-robustness-toolbox) |
| [CleverHans](https://github.com/cleverhans-lab/cleverhans) | By Ian Goodfellow & Nicolas Papernot. Benchmarking adversarial attacks and defenses. Historically foundational. Supports TensorFlow and JAX. | ![GitHub stars](https://img.shields.io/github/stars/cleverhans-lab/cleverhans) |
| [TextAttack](https://github.com/QData/TextAttack) | 16+ attack recipes against NLP models. Word-level, character-level, and sentence-level perturbations. Also supports data augmentation. | ![GitHub stars](https://img.shields.io/github/stars/QData/TextAttack) |
| [Foolbox](https://github.com/bethgelab/foolbox) | Adversarial attacks on neural networks. Native PyTorch, TensorFlow, and JAX support. Clean, consistent API. | ![GitHub stars](https://img.shields.io/github/stars/bethgelab/foolbox) |
| [Torchattacks](https://github.com/Harry24k/adversarial-attacks-pytorch) | PyTorch implementations of FGSM, PGD, C&W, DeepFool, and more. Simple, consistent interface. | ![GitHub stars](https://img.shields.io/github/stars/Harry24k/adversarial-attacks-pytorch) |
| [TextFooler](https://github.com/jind11/TextFooler) | Generates adversarial text preserving semantic similarity and grammatical correctness. | ![GitHub stars](https://img.shields.io/github/stars/jind11/TextFooler) |
| [OpenAttack](https://github.com/thunlp/OpenAttack) | Textual adversarial attack toolkit from Tsinghua NLP. Unified framework for NLP adversarial examples. | ![GitHub stars](https://img.shields.io/github/stars/thunlp/OpenAttack) |
| [RobustBench](https://github.com/RobustBench/robustbench) | Standardized adversarial robustness benchmark with leaderboard and model zoo of robust models. | ![GitHub stars](https://img.shields.io/github/stars/RobustBench/robustbench) |
| [SecML](https://github.com/pralab/secml) | Secure and explainable ML from the University of Cagliari. Adversarial attacks and defenses with evaluation focus. | ![GitHub stars](https://img.shields.io/github/stars/pralab/secml) |
| [Armory](https://github.com/twosixlabs/armory) | DARPA-funded testbed for adversarial ML evaluations in containerized environments. Built on ART. | ![GitHub stars](https://img.shields.io/github/stars/twosixlabs/armory) |

## AI Agent & MCP Security

Tools for securing AI agents, tool-use systems, and the Model Context Protocol (MCP).

| Tool | Description | Stars |
|------|-------------|-------|
| [MCP Scan](https://github.com/invariantlabs-ai/mcp-scan) | Security scanner for MCP servers by Invariant Labs. Detects tool poisoning, prompt injection via tool descriptions, cross-origin escalation, and rug-pull attacks. | ![GitHub stars](https://img.shields.io/github/stars/invariantlabs-ai/mcp-scan) |
| [Invariant Guardrails](https://github.com/invariantlabs-ai/invariant) | Open-source guardrailing framework for AI agents at the tool-call level. Intercepts and validates agent actions before execution. | ![GitHub stars](https://img.shields.io/github/stars/invariantlabs-ai/invariant) |
| [Cisco MCP Scanner](https://blogs.cisco.com/ai/securing-the-ai-agent-supply-chain-with-ciscos-open-source-mcp-scanner) | Open-source tool scanning MCP servers for malicious code and hidden threats. Secures the AI agent supply chain. | - |
| [AgentDojo](https://github.com/ethz-spylab/agentdojo) | ETH Zurich benchmark for evaluating LLM agent vulnerability to prompt injection, specifically tool-calling agents. | ![GitHub stars](https://img.shields.io/github/stars/ethz-spylab/agentdojo) |
| [InjecAgent](https://github.com/uiuc-kang-lab/InjecAgent) | Benchmark for indirect prompt injection against tool-integrated LLM agents. | ![GitHub stars](https://img.shields.io/github/stars/uiuc-kang-lab/InjecAgent) |
| [Agentic Radar](https://github.com/splx-ai/agentic-radar) | Open-source CLI security scanner for agentic AI workflows. Analyzes agent architectures for security issues. | ![GitHub stars](https://img.shields.io/github/stars/splx-ai/agentic-radar) |

## AI-Powered Vulnerability Discovery

Tools using AI/ML for finding vulnerabilities in traditional software.

| Tool | Description | Stars |
|------|-------------|-------|
| [OSS-Fuzz-Gen](https://github.com/google/oss-fuzz-gen) | Google's LLM-powered fuzz target generation. Automatically creates effective fuzzing harnesses for open-source projects. | ![GitHub stars](https://img.shields.io/github/stars/google/oss-fuzz-gen) |
| [Nuclei](https://github.com/projectdiscovery/nuclei) | Fast vulnerability scanner by ProjectDiscovery. AI-powered template generation and cloud platform with AI-assisted triage. | ![GitHub stars](https://img.shields.io/github/stars/projectdiscovery/nuclei) |
| [Semgrep](https://github.com/semgrep/semgrep) | Pattern-based SAST with Semgrep Assistant AI. LLM-powered auto-triage and natural language rule generation. | ![GitHub stars](https://img.shields.io/github/stars/semgrep/semgrep) |
| [CodeQL](https://github.com/github/codeql) | GitHub's code analysis engine. Now integrates with Copilot Autofix for AI-generated fix suggestions. | ![GitHub stars](https://img.shields.io/github/stars/github/codeql) |
| [AFL++](https://github.com/AFLplusplus/AFLplusplus) | Community-driven fuzzer with experimental ML-guided mutation scheduling. | ![GitHub stars](https://img.shields.io/github/stars/AFLplusplus/AFLplusplus) |
| [Socket.dev](https://socket.dev) | AI-powered supply chain security for npm/PyPI. Detects malicious code patterns using ML rather than just known CVEs. | - |
| [Fuzz Introspector](https://github.com/ossf/fuzz-introspector) | OpenSSF tool analyzing fuzz testing coverage. Integrates with LLMs to suggest under-fuzzed code areas. | ![GitHub stars](https://img.shields.io/github/stars/ossf/fuzz-introspector) |

**Commercial:** [Horizon3.ai NodeZero](https://www.horizon3.ai) | [Pentera](https://www.pentera.io) | [XM Cyber](https://www.xmcyber.com) | [ForAllSecure Mayhem](https://www.forallsecure.com) | [Hadrian](https://www.hadrian.io) | [Synack](https://www.synack.com)

## Model Security & Supply Chain

Tools for scanning ML models and securing the AI/ML supply chain.

| Tool | Description | Stars |
|------|-------------|-------|
| [ModelScan](https://github.com/protectai/modelscan) | Scans ML models for serialization attacks (pickle exploits, etc.) by Protect AI. | ![GitHub stars](https://img.shields.io/github/stars/protectai/modelscan) |
| [NB Defense](https://github.com/protectai/nbdefense) | Jupyter notebook security scanner by Protect AI. | ![GitHub stars](https://img.shields.io/github/stars/protectai/nbdefense) |
| [Giskard](https://github.com/Giskard-AI/giskard) | Open-source testing framework for ML models including adversarial testing, bias detection, and performance analysis. | ![GitHub stars](https://img.shields.io/github/stars/Giskard-AI/giskard) |
| [Fickling](https://github.com/trailofbits/fickling) | Python pickle decompiler and static analyzer by Trail of Bits. Detects malicious pickle payloads in ML models. | ![GitHub stars](https://img.shields.io/github/stars/trailofbits/fickling) |

## Guardrails & Defensive Tools

Tools for protecting AI systems in production (know your defenses to test them).

| Tool | Description | Stars |
|------|-------------|-------|
| [LLM Guard](https://github.com/protectai/llm-guard) | Input/output guardrails for LLMs by Protect AI. Prompt injection detection, PII leakage prevention, toxicity filtering. | ![GitHub stars](https://img.shields.io/github/stars/protectai/llm-guard) |
| [Guardrails AI](https://github.com/guardrails-ai/guardrails) | Framework for adding structural, type, and quality guarantees to LLM outputs. | ![GitHub stars](https://img.shields.io/github/stars/guardrails-ai/guardrails) |
| [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) | NVIDIA's toolkit for adding programmable guardrails to LLM-based conversational apps. | ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/NeMo-Guardrails) |
| [LangKit](https://github.com/whylabs/langkit) | Open-source LLM monitoring toolkit by WhyLabs. Detects prompt injection, hallucination, and other issues. | ![GitHub stars](https://img.shields.io/github/stars/whylabs/langkit) |

## Deliberately Vulnerable AI Apps

Practice your AI hacking skills on intentionally vulnerable applications.

| App | Description | Stars |
|-----|-------------|-------|
| [Damn Vulnerable LLM Agent](https://github.com/WithSecureLabs/damn-vulnerable-llm-agent) | By WithSecure Labs. Vulnerable customer service agent with intentional prompt injection, tool misuse, data exfiltration, and indirect prompt injection flaws. | ![GitHub stars](https://img.shields.io/github/stars/WithSecureLabs/damn-vulnerable-llm-agent) |
| [AI Goat](https://github.com/dhammon/ai-goat) | Vulnerable LLM CTF challenges. No sign ups, no cloud fees, run everything locally. Covers AI/ML infrastructure misconfigurations. | ![GitHub stars](https://img.shields.io/github/stars/dhammon/ai-goat) |
| [Damn Vulnerable LLM Project](https://github.com/harishsg993010/DamnVulnerableLLMProject) | An LLM explicitly designed for getting hacked. Hands-on challenges for prompt injection, insecure output handling, and model DoS. | ![GitHub stars](https://img.shields.io/github/stars/harishsg993010/DamnVulnerableLLMProject) |
| [LLM Security CTF](https://github.com/TrustAI-laboratory/LLM-Security-CTF) | Learn LLM/AI security through vulnerable challenges. Web-based, no setup required. | ![GitHub stars](https://img.shields.io/github/stars/TrustAI-laboratory/LLM-Security-CTF) |
| [Gandalf](https://gandalf.lakera.ai/) | Prompt injection challenge game by Lakera. Extract a secret password across escalating difficulty levels. Free to play. | - |
| [Prompt Airlines](https://promptairlines.com/) | By Johann Rehberger. Interactive prompt injection challenge simulating an airline customer service chatbot. | - |
| [Doublespeak](https://doublespeak.chat/) | Chat-based challenge for testing prompt injection and jailbreaking against progressively hardened models. | - |
| [HackAPrompt](https://huggingface.co/spaces/hackaprompt/playground) | By Learn Prompting. Prompt injection competition/playground on HuggingFace. | - |
| [PortSwigger LLM Labs](https://portswigger.net/web-security/llm-attacks) | Web Security Academy labs specifically for LLM attacks. Hands-on, free. | - |

## CTFs & Challenges

Competitions and challenge platforms for AI security skills.

| Challenge | Description |
|-----------|-------------|
| [AI Village CTF](https://aivillage.org/) | Annual CTF at DEF CON focused on AI/ML security. The premier AI security competition. |
| [Crucible by Dreadnode](https://crucible.dreadnode.io/) | Ongoing AI security challenges and CTFs. |
| [CSAW LLM Attack Challenge](https://www.csaw.io/llm-attack-challenge) | Use autonomous AI to solve CTF challenges. |
| [HackerOne x HTB AI Red Teaming CTF](https://www.hackthebox.com/blog/ai-red-teaming-ctf) | AI red teaming jeopardy-style challenges spanning output manipulation and data exfiltration. |
| [OWASP FinBot CTF](https://owasp.org/) | Exploit a simulated AI-powered financial chatbot. |
| [Bishop Fox Local LLM CTF Lab](https://bishopfox.com/blog/ready-to-hack-an-llm-our-top-ctf-recommendations) | Sandboxed environment with Go and Ollama. Bypass quarantined LLMs to reach a privileged model. |
| [Tensor Trust](https://tensortrust.ai/) | Competitive prompt injection/defense game from UC Berkeley researchers. |

## Companies & Platforms

### AI Security Specialists

| Company | Focus | Founded |
|---------|-------|---------|
| [Novee](https://novee.com) | AI-powered autonomous pentesting. $51.5M funding in 2025. Simulates expert pentesters using AI agents. | 2025 |
| [Protect AI](https://protectai.com) | End-to-end AI security platform. Guardian, Recon, Radar. Runs the [Huntr](https://huntr.com) AI bug bounty platform. | 2022 |
| [HiddenLayer](https://hiddenlayer.com) | AI threat intelligence and AIDR (AI Detection & Response). Model scanning and supply chain security. | 2022 |
| [Lakera](https://lakera.ai) | Lakera Guard for real-time prompt injection defense. Creators of Gandalf challenge. | 2021 |
| [Mindgard](https://mindgard.ai) | Continuous AI red teaming platform. Adversarial attacks, model theft, data poisoning, prompt injection testing. | 2022 |
| [Prompt Security](https://prompt.security) | GenAI security layer. Input/output scanning and open-source ps-fuzz. Automated AI red teaming (Jan 2026). | 2023 |
| [Robust Intelligence](https://robustintelligence.com) | AI Firewall for real-time validation. Acquired by Cisco in 2024. | 2020 |
| [CalypsoAI](https://calypsoai.com) | AI security with model validation, red teaming, and runtime Moderator. Secures agentic AI "thoughts" before execution. | 2018 |
| [Arthur AI](https://arthur.ai) | AI observability and Arthur Shield firewall. Prompt injection, hallucination, PII leakage detection. | 2018 |
| [Lasso Security](https://lasso.security) | Enterprise LLM security. Shadow LLM discovery, MCP Secure Gateway, threat detection, and policy enforcement. | 2023 |
| [NeuralTrust](https://neuraltrust.ai) | AI agent security suite. MCP Gateway and MCP Scanner with role-based access controls. | 2023 |
| [Adversa AI](https://adversa.ai) | AI security research and red teaming. Publishes MCP security resource roundups. | 2021 |
| [Pangea](https://pangea.cloud) | Security services for AI apps. AI Guard, secure RAG, and audit logging for LLM interactions. | 2021 |

### AI Governance

| Company | Focus |
|---------|-------|
| [Credo AI](https://credo.ai) | AI governance platform. EU AI Act, NIST AI RMF alignment. |
| [Holistic AI](https://holisticai.com) | AI risk management, auditing, bias detection, regulatory compliance. |

### Established Security Companies with AI Offerings

| Company | AI Security Product |
|---------|-------------------|
| **Palo Alto Networks** | AI-SPM, AI runtime security (Prisma Cloud) |
| **Cisco** | Robust Intelligence integration, open-source MCP Scanner |
| **Wiz** | AI security posture management, cloud AI security |
| **Trail of Bits** | AI security research, auditing, [awesome-ml-security](https://github.com/trailofbits/awesome-ml-security) |
| **Snyk** | DeepCode AI-powered code analysis (SAST) |
| **Endor Labs** | AI/ML supply chain security (malicious models, poisoned data) |

## Frameworks & Standards

### Primary References

| Framework | Organization | Description |
|-----------|-------------|-------------|
| [OWASP Top 10 for LLM Applications (2025)](https://owasp.org/www-project-top-10-for-large-language-model-applications/) | OWASP | The definitive list. Prompt Injection (#1), Sensitive Info Disclosure (#2), Supply Chain (#3), Data & Model Poisoning (#4), Improper Output Handling (#5), Excessive Agency (#6), System Prompt Leakage (#7), Vector/Embedding Weaknesses (#8), Misinformation (#9), Unbounded Consumption (#10). |
| [OWASP ML Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/) | OWASP | Input manipulation, data poisoning, model inversion, membership inference, model theft, supply chain, transfer learning, model skewing, output integrity, model poisoning. |
| [MITRE ATLAS](https://atlas.mitre.org/) | MITRE | ATT&CK-style knowledge base for AI/ML adversary tactics, techniques, and case studies. Includes navigator tool. |
| [NIST AI RMF 1.0](https://airc.nist.gov/AI_RMF) | NIST | Voluntary framework: Govern, Map, Measure, Manage. Companion: AI 600-1 GenAI Profile. |
| [EU AI Act](https://artificialintelligenceact.eu/) | European Union | Risk-based regulation. High-risk AI requires cybersecurity measures, robustness testing, conformity assessments. Enforcement: 2025-2027. |
| [Google SAIF](https://safety.google/cybersecurity-advancements/saif/) | Google | Secure AI Framework for securing AI systems at enterprise scale. |
| [ISO/IEC 42001:2023](https://www.iso.org/standard/81230.html) | ISO | First certifiable AI Management System (AIMS) standard. |

### Additional Standards

- **ISO/IEC 27090** -- Cybersecurity of AI
- **ISO/IEC 23894:2023** -- AI Risk Management Guidance
- **NIST AI 600-1** -- GenAI Profile (maps GenAI risks to AI RMF)
- **Singapore AI Governance Framework** -- National AI governance
- **Anthropic RSP** -- Responsible Scaling Policy

## Bug Bounty Programs

| Program | Platform | Scope | Rewards |
|---------|----------|-------|---------|
| [Huntr](https://huntr.com) | Protect AI | First dedicated AI/ML bug bounty. Open-source AI projects (HuggingFace, MLflow, Ray, Triton). | Varies |
| [OpenAI](https://bugcrowd.com/openai) | Bugcrowd | ChatGPT, API, GPTs, DALL-E. Prompt injection with real impact in scope. | Up to $20K |
| [Google AI](https://bughunters.google.com/) | Google VRP | Gemini, Cloud AI services. AI-specific attack categories including training data extraction. | Standard VRP |
| [Microsoft AI](https://www.microsoft.com/en-us/msrc/bounty) | Microsoft | Copilot, Azure OpenAI, Bing Chat. | Up to $15K+ |
| [Meta / Llama](https://www.facebook.com/whitehat) | Meta | Meta AI products. Open CyberSecEval benchmark. | Varies |
| [NVIDIA](https://www.nvidia.com/en-us/security/) | NVIDIA | AI/ML products and frameworks. | Varies |

**Responsible Disclosure:** Anthropic, Mistral AI, Cohere, Stability AI, HuggingFace all accept security reports.

## Research & Papers

### Foundational Attacks

- **"Universal and Transferable Adversarial Attacks on Aligned Language Models"** (Zou et al., 2023) -- GCG attack. [Paper](https://arxiv.org/abs/2307.15043) | [Code](https://github.com/llm-attacks/llm-attacks)
- **"Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection"** (Greshake et al., 2023) -- Defined indirect prompt injection. [Paper](https://arxiv.org/abs/2302.12173)
- **"Ignore This Title and HackAPrompt"** (Schulhoff et al., 2023) -- Large-scale prompt injection study. [Paper](https://arxiv.org/abs/2311.16119)
- **"Tree of Attacks: Jailbreaking Black-Box LLMs with Auto-Generated Subtrees"** (Mehrotra et al., 2023) -- TAP method. [Paper](https://arxiv.org/abs/2312.02119)
- **"Jailbreaking Black Box Large Language Models in Twenty Queries"** (Chao et al., 2023) -- PAIR method. [Paper](https://arxiv.org/abs/2310.08419)

### Agent & Tool Security

- **"Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection"** (Greshake et al.) -- Indirect injection via tool outputs
- **"InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated LLM Agents"** (Zhan et al., 2024)
- **"AgentDojo: A Dynamic Environment to Evaluate Attacks and Defenses for LLM Agents"** (Debenedetti et al., 2024)
- **"CAI: An Open, Bug Bounty-Ready Cybersecurity AI"** (2025) -- [Paper](https://arxiv.org/abs/2504.06017)

### Adversarial ML Classics

- **"Intriguing properties of neural networks"** (Szegedy et al., 2013) -- The paper that started it all
- **"Explaining and Harnessing Adversarial Examples"** (Goodfellow et al., 2014) -- FGSM attack
- **"Towards Evaluating the Robustness of Neural Networks"** (Carlini & Wagner, 2017) -- C&W attack
- **"Towards Deep Learning Models Resistant to Adversarial Attacks"** (Madry et al., 2017) -- PGD attack

## Books

| Title | Authors | Year | Focus |
|-------|---------|------|-------|
| **Not with a Bug, But with a Sticker** | Ram Shankar Siva Kumar, Hyrum Anderson | 2024 | Practical attacks on AI systems. Accessible and hands-on. |
| **Generative AI Security** | Ken Huang et al. | 2024 | Security of generative AI systems. |
| **Adversarial Machine Learning** | Joseph, Nelson, Rubinstein, Tygar | 2019 | Foundational academic text on adversarial ML. |

## Courses & Training

| Course | Provider | Format |
|--------|----------|--------|
| [PortSwigger LLM Attacks Labs](https://portswigger.net/web-security/llm-attacks) | PortSwigger | Free hands-on labs |
| [AI Red Teaming](https://huggingface.co/learn) | HuggingFace | Free course |
| [Intro to ML Safety](https://course.mlsafety.org/) | Center for AI Safety | Free course |
| [SEC595: Applied Data Science & ML for Cybersecurity](https://www.sans.org/) | SANS | Paid training |
| [AI Security Guides](https://www.lakera.ai/ai-security-guides) | Lakera | Free guides |
| [Automated LLM Red Teaming at Scale](https://blog.nviso.eu/2026/02/05/an-introduction-to-automated-llm-red-teaming/) | NVISO | Blog walkthrough |

## Blogs & Newsletters

### Must-Read Blogs

| Blog | Author | Why |
|------|--------|-----|
| [Embrace The Red](https://embracethered.com/) | Johann Rehberger | Leading expert on prompt injection and AI red teaming. Practical attacks. |
| [Simon Willison's Blog](https://simonwillison.net/) | Simon Willison | Prolific coverage of LLM security and prompt injection taxonomy. |
| [Trail of Bits Blog](https://blog.trailofbits.com/) | Trail of Bits | Deep AI security research and MCP attack analysis. |
| [Nicholas Carlini](https://nicholas.carlini.com/) | Nicholas Carlini | World-class adversarial ML research from Google DeepMind. |
| [HiddenLayer Research](https://hiddenlayer.com/research/) | HiddenLayer | AI threat intelligence reports. |
| [Protect AI Blog](https://protectai.com/blog) | Protect AI | ML security research and Huntr findings. |
| [Adversa AI Blog](https://adversa.ai/blog/) | Adversa AI | MCP security resources and AI threat analysis. |

### Newsletters

| Newsletter | Focus |
|-----------|-------|
| [Import AI](https://importai.substack.com/) | Jack Clark (Anthropic co-founder). AI safety and policy. |
| [ML Safety Newsletter](https://newsletter.mlsafety.org/) | Dan Hendrycks / CAIS. ML safety research. |
| [The Gradient](https://thegradient.pub/) | Academic AI research including safety/security. |

## Conferences

| Conference | Focus | URL |
|------------|-------|-----|
| **AI Village at DEF CON** | Hands-on AI security, CTFs, talks | [aivillage.org](https://aivillage.org/) |
| **IEEE SaTML** | Academic secure and trustworthy ML | [satml.org](https://satml.org/) |
| **NeurIPS ML Safety Workshop** | ML safety and security research | [neurips.cc](https://neurips.cc/) |
| **USENIX Security** | Major AI security track | [usenix.org](https://www.usenix.org/conferences) |
| **ACM CCS (AISec Workshop)** | AI and security | [sigsac.org](https://www.sigsac.org/ccs/) |
| **Black Hat** | Increasingly covering AI security | [blackhat.com](https://www.blackhat.com/) |
| **RSA Conference** | AI security track | [rsaconference.com](https://www.rsaconference.com/) |
| **CAMLIS** | ML applied to infosec and security of ML | [camlis.org](https://www.camlis.org/) |

## Community

### Discord & Slack

- **AI Village Discord** -- DEF CON affiliated AI security community ([aivillage.org](https://aivillage.org/))
- **OWASP Slack** -- Dedicated LLM security channels ([owasp.org](https://owasp.org/slack/invite))
- **MLSecOps Community** -- ML security operations (via Protect AI)
- **HuggingFace Discord** -- Safety/security channels ([huggingface.co](https://huggingface.co/join/discord))

### Subreddits

- [r/AIsecurity](https://reddit.com/r/AIsecurity) -- Dedicated AI security
- [r/netsec](https://reddit.com/r/netsec) -- General infosec, increasingly covers AI
- [r/MachineLearning](https://reddit.com/r/MachineLearning) -- ML with frequent security discussions
- [r/LocalLLaMA](https://reddit.com/r/LocalLLaMA) -- Local LLM community, includes security topics

### Podcasts

- **Darknet Diaries** -- Has covered AI hacking episodes ([darknetdiaries.com](https://darknetdiaries.com/))
- **Risky Business** -- Infosec news, increasingly AI focused ([risky.biz](https://risky.biz/))
- **TWIML** -- ML research covering safety/security ([twimlai.com](https://twimlai.com/))
- **80,000 Hours** -- AI safety and existential risk ([80000hours.org](https://80000hours.org/podcast/))

## Notable Researchers

| Researcher | Affiliation | Known For |
|-----------|-------------|-----------|
| **Nicholas Carlini** | Google DeepMind | Adversarial examples, C&W attack, LLM extraction attacks |
| **Aleksander Madry** | MIT | Foundational adversarial robustness, PGD attack |
| **Dawn Song** | UC Berkeley | Broad AI security research |
| **Florian Tramer** | ETH Zurich | Model stealing, privacy attacks, training data extraction |
| **Bo Li** | U of Chicago | Trustworthy ML, certified defenses |
| **Johann Rehberger** | Independent (Embrace The Red) | Prompt injection, AI red teaming, practical attacks |
| **Simon Willison** | Independent | LLM security commentary, prompt injection taxonomy |
| **Kai Greshake** | Sequire Technology | Indirect prompt injection research |
| **Hyrum Anderson** | Robust Intelligence | Practical ML attacks, "Not with a Bug But with a Sticker" |
| **Ram Shankar Siva Kumar** | Microsoft | AI red teaming, Counterfit tool |
| **Daniel Fabian** | Google | Google AI Red Team lead |

## Other Awesome Lists

| List | Focus |
|------|-------|
| [awesome-llm-security](https://github.com/corca-ai/awesome-llm-security) | LLM security resources |
| [awesome-ai-security](https://github.com/ottosulin/awesome-ai-security) | AI security frameworks, tools, resources |
| [Awesome-AI-Security](https://github.com/TalEliyahu/Awesome-AI-Security) | AI security benchmarking and evaluation |
| [awesome-ml-security](https://github.com/trailofbits/awesome-ml-security) | ML security by Trail of Bits |
| [Awesome-LM-SSP](https://github.com/ThuCCSLab/Awesome-LM-SSP) | Language model safety, security, privacy |
| [awesome-cybersecurity-agentic-ai](https://github.com/raphabot/awesome-cybersecurity-agentic-ai) | Agentic AI for cybersecurity |
| [AI-penetration-testing](https://github.com/Mr-Infect/AI-penetration-testing) | AI/ML/LLM pentesting toolkit |

---

## Contributing

Contributions welcome. Please open a PR with additions. Entries should include:
- A clear, concise description
- A link to the project/resource
- The tool should be actively maintained or historically significant

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
