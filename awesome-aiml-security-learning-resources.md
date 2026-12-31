# Awesome AI/ML Security Learning Resources
![AI/ML Learning Resources](images/awesome-aiml-security-learning-resources.png)

AI/ML security is a fast-moving domain. It spans classical ML security (adversarial examples, model stealing, data poisoning), LLM-specific attacks (prompt injection, jailbreaks, training-data leakage, RAG/agent risks), MLOps supply-chain threats (model/artifact integrity, compromised pickles, malicious HuggingFace repos), and the governance side (EU AI Act, NIST AI RMF, ISO/IEC 42001).

## ToC
1. [Books](#books)
2. [Videos](#videos)
3. [Free/Paid Courses](#freepaid-courses)
4. [Free/Paid Labs](#freepaid-labs)
5. [Certifications](#aiml-security-certifications)
6. [Blogs/Articles](#blogsarticles)
7. [AI/ML Security Tools](#aiml-security-tools)
8. [Frameworks & Standards](#frameworks--standards)

## Books
1. [Adversarial AI Attacks, Mitigations, and Defense Strategies by John Sotiropoulos (Packt, 2024)](https://www.packtpub.com/en-us/product/adversarial-ai-attacks-mitigations-and-defense-strategies-9781835087985) - Practical overview of LLM and classical ML threats.
2. [Not with a Bug, But with a Sticker by Ram Shankar Siva Kumar, Hyrum Anderson (Wiley, 2023)](https://www.wiley.com/en-us/Not+with+a+Bug%2C+But+with+a+Sticker%3A+Attacks+on+Machine+Learning+Systems+and+What+To+Do+About+Them-p-9781119883982) - Highly recommended, accessible, industry-grounded.
3. [The Developer's Playbook for Large Language Model Security by Steve Wilson (O'Reilly, 2024)](https://www.oreilly.com/library/view/the-developers-playbook/9781098162184/)
4. [Generative AI Security by Ken Huang et al. (Springer, 2024)](https://link.springer.com/book/10.1007/978-3-031-54252-7)
5. [Practical Machine Learning for Computer Vision (O'Reilly)](https://www.oreilly.com/library/view/practical-machine-learning/9781098102357/) - Background reading.

## Videos
1. [Intro to LLM Security from WhyLabs](https://www.youtube.com/watch?v=dj1H4g4YSlU)
2. [Web LLM attacks - PortSwigger research](https://www.youtube.com/results?search_query=portswigger+llm)
3. [DEF CON AI Village talks](https://www.youtube.com/@aivillage)
4. [OWASP Top 10 for LLM Applications overview](https://www.youtube.com/results?search_query=owasp+top+10+llm)
5. [Simon Willison - Prompt injection explained](https://simonwillison.net/tags/promptinjection/) (blog with many talk videos)
6. [Lakera / HackAPrompt - adversarial prompt research](https://www.youtube.com/@lakera)

## Free/Paid Courses
1. [LLM CS-324 from Stanford University](https://stanford-cs324.github.io/winter2022/)
2. [COS 597G (Fall 2022) - Understanding Large Language Models, Princeton](https://www.cs.princeton.edu/courses/archive/fall22/cos597G/)
3. [Generative AI with LLMs - DeepLearning.AI + AWS on Coursera](https://www.coursera.org/learn/generative-ai-with-llms)
4. [IBM - Generative AI for Cybersecurity Professionals Specialization](https://www.coursera.org/specializations/generative-ai-for-cybersecurity-professionals)
5. [Johns Hopkins - AI for Cybersecurity Specialization](https://www.coursera.org/specializations/ai-for-cybersecurity)
6. [Generative AI Engineering with LLMs Specialization](https://www.coursera.org/specializations/generative-ai-engineering-with-llms)
7. [AttackIQ Academy - Foundations of AI Security (free)](https://www.academy.attackiq.com/courses/foundations-of-ai-security)
8. [Practical DevSecOps - Certified AI Security Professional (CAISP)](https://www.practical-devsecops.com/certified-ai-security-professional/)
9. [DeepLearning.AI - Red Teaming LLM Applications (short course, free)](https://www.deeplearning.ai/short-courses/red-teaming-llm-applications/)
10. [DeepLearning.AI - Quality and Safety for LLM Applications (free)](https://www.deeplearning.ai/short-courses/quality-safety-llm-applications/)
11. [Microsoft AI Red Team training (free)](https://learn.microsoft.com/en-us/security/ai-red-team/training) - Case studies and tooling for red teaming generative AI.
12. [SANS SEC545: GenAI and LLM Application Security](https://www.sans.org/cyber-security-courses/genai-llm-application-security/) - Paid.
13. [8kSec - AI Security Roadmap (free)](https://www.8ksec.io/roadmaps/ai-security/)

## Free/Paid Labs
1. [Gandalf by Lakera](https://gandalf.lakera.ai/) - Classic prompt-injection CTF.
2. [Prompt Airlines by Wiz](https://promptairlines.com/) - Prompt-injection challenges.
3. [Prompt Injection Playground - HackAPrompt](https://www.hackaprompt.com/)
4. [PortSwigger Web Security Academy - LLM attacks labs](https://portswigger.net/web-security/llm-attacks)
5. [Immersive Labs - AI/ML security modules](https://www.immersivelabs.com/)
6. [DeepLearning.AI LLM red-team notebooks (see short courses above)](https://www.deeplearning.ai/short-courses/)
7. [Damn Vulnerable LLM Agent by Reversec](https://github.com/ReversecLabs/damn-vulnerable-llm-agent)
8. [huntr.com](https://huntr.com/) - World's first bug-bounty platform for AI/ML.

## AI/ML Security Certifications
1. [Certified AI/ML Pentester (C-AI/MLPen) by The SecOps Group](https://pentestingexams.com/)
2. [CAISP - Certified AI Security Professional by Practical DevSecOps](https://www.practical-devsecops.com/certified-ai-security-professional/)
3. [AAISM - Advanced in AI Security Management by ISACA](https://www.isaca.org/credentialing/aaism) - Management-level; aimed at people already in security leadership.
4. [NVIDIA Deep Learning Institute - AI security modules](https://www.nvidia.com/en-us/training/)
5. [OSAI - OffSec AI Red Teamer (AI-300)](https://www.offsec.com/courses/ai-300/) - Proctored 24-hour practical exam against an AI-enabled environment.
6. [GAIPT - GIAC AI Penetration Tester](https://www.giac.org/certifications/offensive-ai-penetration-tester-gaipt) and [GAIPS - GIAC AI Platform Security](https://www.giac.org/certifications/ai-security-platform-security-gaips) - Offensive and defensive tracks.
7. [CompTIA SecAI+ (CY0-001)](https://www.comptia.org/en-us/certifications/secai/) - Vendor-neutral, launched February 2026; assumes prior security experience.

## Blogs/Articles
### Core standards & reference
1. [OWASP GenAI LLM Top 10 (2026)](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) - Current edition; replaces the 2025 list.
2. [OWASP LLM AI Security and Governance Checklist](https://genai.owasp.org/resource/llm-applications-cybersecurity-and-governance-checklist-english/)
3. [NIST AI Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework)
4. [NIST AI RMF Playbook](https://airc.nist.gov/airmf-resources/playbook/)
5. [NIST AI 100-2e2025 - Adversarial Machine Learning Taxonomy](https://csrc.nist.gov/pubs/ai/100/2/e2025/final)
6. [NIST AI 600-1 - Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
7. [MITRE ATLAS - adversary tactics for AI systems](https://atlas.mitre.org/)
8. [Google's Secure AI Framework (SAIF)](https://safety.google/cybersecurity-advancements/saif/)
9. [Microsoft - Threat Modeling AI/ML Systems](https://learn.microsoft.com/en-us/security/engineering/threat-modeling-aiml)
10. [Microsoft AI Red Team: Lessons from red teaming 100 GenAI products](https://www.microsoft.com/en-us/security/blog/2025/01/13/3-takeaways-from-red-teaming-100-generative-ai-products/)
11. [Failure Modes in Machine Learning (Berryville Institute / Microsoft)](https://securityandtechnology.org/wp-content/uploads/2020/07/failure_modes_in_machine_learning.pdf)
12. [EU AI Act - full text and summaries](https://artificialintelligenceact.eu/)
13. [ISO/IEC 42001:2023 - AI Management System](https://www.iso.org/standard/81230.html)

### Agentic AI security
14. [OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) - The definitive risk list for autonomous AI agents.
15. [OWASP Agentic Security Initiative resources](https://genai.owasp.org/2025/12/09/owasp-genai-security-project-releases-top-10-risks-and-mitigations-for-agentic-ai-security/)
16. [MCP Security overview and tools landscape (Adversa AI, Apr 2026)](https://adversa.ai/blog/top-mcp-security-resources-april-2026/)
17. [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) - Risks specific to Model Context Protocol servers and clients.
18. [MCP security best practices (official)](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices)
19. [The lethal trifecta for AI agents - Simon Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) - Why private data + untrusted content + external communication is dangerous.
20. [Orca AI Incident Archive](https://github.com/Continuum-AI-Corp/Orca-AI-Incident-Archive) - Open database of real-world AI agent security events since 2025 (prompt injection, MCP, agent supply chain, agents taking destructive actions), each record source-linked, graded for source quality and labelled for confirmed harm.

### Prompt injection / jailbreaks / RAG
21. [Prompt injection explained - Simon Willison archive](https://simonwillison.net/tags/promptinjection/)
22. [Prompt injection jailbreaking of LLM apps](https://ogre51.medium.com/security-of-llm-apps-prompt-injection-jailbreaking-fb9fc5c883a8)
23. [Riding the RAG Trail by Lasso Security](https://www.lasso.security/blog/riding-the-rag-trail-access-permissions-and-context)
24. [Security Risks with RAG Architectures - IronCore Labs](https://ironcorelabs.com/security-risks-rag/)
25. [Mitigating Security Risks in RAG LLM Apps - CSA](https://cloudsecurityalliance.org/blog/2023/11/22/mitigating-security-risks-in-retrieval-augmented-generation-rag-llm-applications)
26. [RAG: The Essential Guide - Nightfall](https://www.nightfall.ai/ai-security-101/retrieval-augmented-generation-rag)
27. [PortSwigger - Web LLM attacks](https://portswigger.net/web-security/llm-attacks)
28. [LLM Security portal (curated)](https://llmsecurity.net/)

### Operational / defensive
29. [Security Incident Response using LLMs - Mercari engineering](https://engineering.mercari.com/en/blog/entry/20241206-streamlining-security-incident-response-with-automation-and-large-language-models/)
30. [Safeguarding LLMs with LLM-Guard](https://medium.com/@dataenthusiast.io/language-models-at-risk-safeguarding-ai-with-llm-guard-11a3e7923af5)
31. [LLM Guard Playground](https://huggingface.co/spaces/protectai/llm-guard-playground)
32. [Threat Modeling AI/ML assessments - plot4.ai](https://plot4.ai/assessments/quick-check)
33. [What are foundation models - DataCamp](https://www.datacamp.com/blog/what-are-foundation-models)
34. [Anthropic - Responsible Scaling Policy and red teaming posts](https://www.anthropic.com/research)
35. [OpenAI - System Cards and safety evaluations](https://openai.com/safety)

### AI Agent Security Research
36. [AI Agent SRC Vulnerability Research](https://github.com/OLDBAI213/src-research) - AI agent learning SRC vulnerability research from scratch: research notes, framework analysis, 12 real cases, 30-day learning roadmap (Chinese).

## AI/ML Security Tools
### Guardrails / prompt defenses
1. [LLM Guard by Protect AI](https://github.com/protectai/llm-guard) - Input/output sanitization, PII, jailbreak, toxicity (archived; read for design ideas, not new deployments).
2. [Rebuff by Protect AI](https://github.com/protectai/rebuff) - Prompt-injection detector (archived).
3. [NVIDIA NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - Programmable guardrails for LLM apps.
4. [Purple Llama by Meta](https://github.com/meta-llama/PurpleLlama) - Safeguard models and security evaluations.
5. [Lakera Guard](https://www.lakera.ai/) - Commercial guardrail + detection.

### Model / artifact scanning
6. [ModelScan by Protect AI](https://github.com/protectai/modelscan) - Scans PyTorch/TF/Keras/HF for malicious serialization.
7. [Picklescan by Hugging Face](https://github.com/mmaitre314/picklescan)
8. [Fickling](https://github.com/trailofbits/fickling) - Pickle decompiler and static analyzer by Trail of Bits.
9. [Vigil LLM](https://github.com/deadbits/vigil-llm) - LLM prompt-injection scanner.
10. [NB Defense by Protect AI](https://github.com/protectai/nbdefense) - Notebook security scanner.

### Red teaming / adversarial testing
11. [Microsoft PyRIT](https://github.com/microsoft/PyRIT) - Python Risk Identification Toolkit for GenAI.
12. [Garak by NVIDIA](https://github.com/NVIDIA/garak) - LLM vulnerability scanner.
13. [Promptfoo](https://github.com/promptfoo/promptfoo) - LLM eval + red-team framework.
14. [Giskard](https://github.com/Giskard-AI/giskard-oss) - Open-source ML testing & red teaming.
15. [Adversarial Robustness Toolbox (ART) by IBM](https://github.com/Trusted-AI/adversarial-robustness-toolbox)
16. [CleverHans (Google)](https://github.com/cleverhans-lab/cleverhans) - Adversarial examples library (maintained-but-older).
17. [Foolbox](https://github.com/bethgelab/foolbox)
18. [TextAttack](https://github.com/QData/TextAttack) - NLP adversarial attacks.
19. [AI-exploits by Protect AI](https://github.com/protectai/ai-exploits) - Real-world AI/ML exploit repo.
20. [Inspect by the UK AI Security Institute](https://github.com/UKGovernmentBEIS/inspect_ai) - Framework for LLM evaluations.
21. [Agent Scan by Snyk](https://github.com/snyk/agent-scan) (formerly mcp-scan) - Scans AI agents, MCP servers and skills.

### MLOps / supply chain
22. [HiddenLayer](https://hiddenlayer.com/) - Commercial ML detection/response.
23. [Prisma AIRS by Palo Alto Networks](https://www.paloaltonetworks.com/ai-security/prisma-airs) - Commercial AI security platform; absorbed Protect AI.
24. [Robust Intelligence (now Cisco)](https://www.robustintelligence.com/)

### Observability / evaluation
25. [WhyLabs LangKit](https://github.com/whylabs/langkit) - LLM metrics for telemetry.
26. [Arize AI Phoenix](https://github.com/Arize-ai/phoenix) - Observability for LLM/RAG/agents.
27. [Langfuse](https://github.com/langfuse/langfuse) - Open-source LLM observability.

## Frameworks & Standards
1. [OWASP GenAI Security Project](https://genai.owasp.org/) - Home of the LLM and agentic Top 10 lists.
2. [OWASP ML Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/)
3. [MITRE ATLAS](https://atlas.mitre.org/)
4. [NIST AI RMF 1.0 + GenAI Profile](https://www.nist.gov/itl/ai-risk-management-framework)
5. [Google SAIF](https://safety.google/cybersecurity-advancements/saif/)
6. [ISO/IEC 42001:2023 - AI Management System](https://www.iso.org/standard/81230.html)
7. [EU AI Act](https://artificialintelligenceact.eu/)
8. [CSA AI Controls Matrix](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix)
9. [Databricks AI Security Framework (DASF)](https://www.databricks.com/resources/whitepaper/databricks-ai-security-framework-dasf)
10. [OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) - Released Dec 2025; covers agent goal hijacking, tool misuse, privilege abuse, memory poisoning, insecure inter-agent comms, and rogue agents.
11. [NIST CSF 2.0 Cyber AI Profile (NISTIR 8596, draft)](https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8596.iprd.pdf) - Guidance on securing AI systems using the NIST CSF 2.0 framework.
12. [OWASP AI Exchange](https://owaspai.org/) - Open guide to AI threats and controls.
13. [OWASP AI Testing Guide](https://owasp.org/www-project-ai-testing-guide/) - Test methodology for AI systems.
14. [Coalition for Secure AI (CoSAI)](https://www.coalitionforsecureai.org/) - Industry workstreams on AI supply chain and agent security.
