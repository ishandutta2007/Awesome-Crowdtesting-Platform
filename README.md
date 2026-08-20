# Awesome-Crowdtesting-Platform

Markdown
## Top Dark Web Monitoring Tools Ecosystem


**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Dark Web Monitoring, Breach Intelligence, Credential Exposure, Threat Intelligence, Ransomware Monitoring, Brand Protection & Underground Intelligence*  
**Last updated: August 2026**


This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Dark Web Monitoring**. These tools monitor, index, search, correlate, and analyze information from dark-web forums, marketplaces, leak sites, ransomware sites, paste sites, underground communities, Telegram channels, credential dumps, stealer logs, and other sources of cyber-threat intelligence.


**Examples** include Constella Intelligence, DarkOwl, Recorded Future, Flare, SOCRadar, Cyble, SpyCloud, ZeroFox, Flashpoint, Searchlight Cyber, and other dark-web intelligence and exposure-monitoring platforms.


Dark Web Monitoring overlaps heavily with **Cyber Threat Intelligence (CTI), Digital Risk Protection (DRP), Brand Protection, External Attack Surface Management (EASM), Cyber Asset Attack Surface Management (CAASM), Credential Exposure Monitoring, Data Leak Monitoring, Ransomware Intelligence, Threat Actor Intelligence, Fraud Intelligence, and Security Operations**.


**Open-source emphasis**: This repository is heavily expanded with open-source tools for Tor/onion discovery, dark-web crawling, breach monitoring, threat-intelligence collection, OSINT investigation, IOC extraction, threat-actor research, paste monitoring, graph analysis, and intelligence aggregation. A complete commercial Dark Web Monitoring platform generally combines many of these capabilities behind a proprietary data-collection and intelligence layer.


Open-source projects such as **AIL Project, TorBot, Ahmia, Robin, darkdump, OnionSearch, ThreatIntel-Platform, MISP, OpenCTI, and IntelligenceX-compatible tooling** can provide important building blocks for self-hosted dark-web intelligence systems. The current open-source ecosystem is fragmented, so many projects provide a specific collection, search, analysis, or correlation capability rather than being a complete replacement for commercial platforms. :contentReference[oaicite:0]{index=0}


Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites or GitHub repositories.


## Table of Contents


- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [Additional Strong Open-Source Options](#additional-strong-open-source-options)
- [Open-Source Dark Web Monitoring Stack](#open-source-dark-web-monitoring-stack)
- [Important Dark Web Monitoring Concepts](#important-dark-web-monitoring-concepts)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)


## SaaS/Hosted Platforms


- **[Constella Intelligence](https://constella.ai/)**  
  Digital identity intelligence and exposure-monitoring platform aggregating compromised credentials, personal information, digital identities, and cybercrime intelligence.


- **[DarkOwl](https://www.darkowl.com/)**  
  Dark-web intelligence platform providing searchable and machine-readable access to dark-web content, including forums, marketplaces, paste sites, and other underground sources.


Recommended Open-Source Combinations

Basic Dark-Web Search

Tor + Ahmia + OnionSearch + TorBot

A simple self-hosted foundation for searching and crawling known onion services.

Dark-Web Intelligence Platform

AIL Project + Tor + OpenSearch + PostgreSQL

Use AIL for collection and processing, Tor for onion connectivity, and OpenSearch/PostgreSQL for searchable intelligence storage.

AI-Powered Dark-Web Investigation

Robin + Tor + Local LLM/Ollama + OpenSearch

Use Robin for automated search, filtering, IOC extraction, and investigation summaries, while using local models where appropriate. 
GitHub

Threat Intelligence Platform

MISP + OpenCTI + AIL

Use AIL as the dark-web collection layer, MISP for structured IOC intelligence, and OpenCTI for threat-actor and relationship modeling.

Credential Exposure Monitoring

HIBP + Leak/Breach APIs + AIL + OpenSearch

Monitor organizational domains, email addresses, usernames, and other approved selectors across available breach and intelligence sources.

External + Dark-Web Intelligence

Amass + Subfinder + httpx + AIL + MISP + OpenCTI

Connect external attack-surface discovery with underground intelligence to understand both the organization's Internet exposure and associated threat activity.

Full Open-Source Dark-Web Intelligence Stack

Tor → AIL/TorBot/Robin → Kafka/NiFi → Extraction → Entity Resolution → OpenSearch/PostgreSQL → MISP/OpenCTI → Neo4j → Grafana → SOC/SOAR

This architecture approximates the major functional layers of commercial dark-web intelligence platforms while keeping the individual components replaceable and self-hostable.

Important Dark Web Monitoring Concepts

A complete dark-web monitoring platform typically combines several capabilities:

Dark Web Monitoring — Continuous monitoring of underground sources for relevant intelligence.

Deep Web Monitoring — Monitoring sources not indexed by conventional search engines.

Tor Monitoring — Monitoring .onion services.

I2P Monitoring — Monitoring I2P-based underground resources.

Underground Forum Monitoring — Monitoring cybercrime and illicit forums.

Marketplace Monitoring — Monitoring underground marketplaces.

Ransomware Leak Monitoring — Monitoring ransomware groups' victim-publication sites.

Data Leak Monitoring — Detecting organizational information appearing in leaks.

Credential Leak Monitoring — Detecting exposed usernames and passwords.

Infostealer Monitoring — Monitoring stolen browser/session/credential information.

Stealer Log Monitoring — Monitoring intelligence derived from malware logs.

Paste Monitoring — Monitoring public and underground paste sites.

Telegram Monitoring — Monitoring relevant public channels and groups.

Threat Actor Monitoring — Tracking known cybercriminal groups and personas.

Cybercrime Forum Monitoring — Monitoring underground communities.

Brand Monitoring — Detecting unauthorized references to an organization or brand.

Executive Monitoring — Monitoring exposure of executives and employees.

VIP Monitoring — Monitoring high-value identities and accounts.

Domain Monitoring — Monitoring domains and subdomains.

Email Monitoring — Monitoring organizational email addresses.

Username Monitoring — Tracking usernames across sources.

Credential Monitoring — Detecting exposed authentication information.

Password Exposure Monitoring — Detecting known password exposure.

Session Cookie Monitoring — Detecting exposed authentication/session artifacts.

API Key Monitoring — Detecting leaked API credentials.

Cloud Credential Monitoring — Detecting exposed cloud authentication material.

Source-Code Leak Monitoring — Detecting source code and secrets exposure.

Repository Monitoring — Monitoring public repositories for sensitive information.

Secret Scanning — Identifying accidentally exposed secrets.

Data Dump Monitoring — Monitoring leaked databases and data dumps.

PII Exposure Monitoring — Detecting exposed personal information.

Identity Exposure Monitoring — Monitoring compromised digital identities.

Employee Exposure Monitoring — Tracking compromised corporate identities.

Third-Party Exposure Monitoring — Monitoring suppliers and partners.

Supply-Chain Intelligence — Monitoring risks associated with external organizations.

Threat Intelligence — Collecting intelligence about threats and adversaries.

Cyber Threat Intelligence — Security-focused intelligence collection and analysis.

Digital Risk Protection — Monitoring external digital threats.

Digital Risk Monitoring — Continuous monitoring of online exposure.

External Attack Surface Management — Monitoring externally observable infrastructure.

Attack Surface Discovery — Finding Internet-facing assets.

Brand Protection — Protecting brands against abuse and impersonation.

Executive Protection Intelligence — Monitoring threats and exposure associated with executives.

Fraud Intelligence — Monitoring fraud-related underground activity.

Cybercrime Intelligence — Intelligence about criminal ecosystems.

Threat Actor Intelligence — Profiling adversaries and their activities.

Threat Actor Tracking — Following activity over time.

Threat Actor Attribution — Associating activity with likely actors.

Threat Actor Profiling — Building structured actor profiles.

TTP Tracking — Tracking tactics, techniques, and procedures.

MITRE ATT&CK Mapping — Mapping threat activity to ATT&CK techniques.

Ransomware Intelligence — Tracking ransomware groups and victims.

Ransomware Group Tracking — Monitoring ransomware operations.

Ransomware Victim Monitoring — Detecting organizational appearance on leak sites.

Extortion Monitoring — Tracking extortion campaigns.

Leak-Site Monitoring — Monitoring data-publication infrastructure.

IOC Extraction — Extracting indicators of compromise.

IOC Correlation — Connecting indicators across sources.

IOC Enrichment — Adding context to indicators.

Indicator Lifecycle Management — Tracking indicator validity over time.

IP Intelligence — Intelligence associated with IP addresses.

Domain Intelligence — Intelligence associated with domains.

URL Intelligence — Intelligence associated with URLs.

Hash Intelligence — Intelligence associated with file hashes.

Cryptocurrency Intelligence — Tracking blockchain addresses and transactions.

Wallet Monitoring — Monitoring cryptocurrency addresses associated with threats.

Malware Intelligence — Intelligence about malicious software.

Malware Family Tracking — Monitoring malware families.

Stealer Intelligence — Intelligence from information-stealing malware.

Botnet Intelligence — Tracking botnet infrastructure and activity.

C2 Intelligence — Intelligence about command-and-control infrastructure.

Phishing Intelligence — Monitoring phishing infrastructure.

Impersonation Monitoring — Detecting impersonating websites and identities.

Typosquatting Monitoring — Detecting malicious lookalike domains.

Lookalike Domain Monitoring — Monitoring domains resembling legitimate organizations.

Fake App Monitoring — Detecting malicious applications impersonating organizations.

Fake Social Account Monitoring — Detecting impersonating social accounts.

Counterfeit Monitoring — Detecting counterfeit products and brands.

Fraud Monitoring — Monitoring fraud ecosystems.

Credential Stuffing Intelligence — Tracking stolen credentials used in attacks.

Account Takeover Intelligence — Monitoring indicators of compromised accounts.

Initial Access Broker Monitoring — Tracking sale of access to compromised organizations.

Access Broker Intelligence — Monitoring underground access brokers.

Exploit Intelligence — Monitoring exploit availability and discussion.

Zero-Day Intelligence — Monitoring discussion of newly discovered vulnerabilities.

Vulnerability Intelligence — Connecting vulnerabilities with underground activity.

Exploit Market Monitoring — Tracking exploit sales and discussions.

Cybercrime Marketplace Monitoring — Monitoring underground commercial ecosystems.

Forum Monitoring — Tracking discussions and posts.

Keyword Monitoring — Triggering collection based on specified keywords.

Selector Monitoring — Monitoring emails, domains, usernames, IPs, and other identifiers.

Entity Extraction — Extracting people, organizations, domains, IPs, and other entities.

Entity Resolution — Determining whether records refer to the same entity.

Identity Resolution — Connecting aliases and digital identities.

Threat Actor Alias Resolution — Connecting multiple actor aliases.

Data Deduplication — Removing duplicate intelligence.

Data Normalization — Standardizing heterogeneous intelligence.

Data Enrichment — Adding contextual intelligence.

Source Attribution — Tracking the origin of intelligence.

Source Reliability Scoring — Measuring confidence in intelligence sources.

Confidence Scoring — Assigning confidence to intelligence.

Intelligence Correlation — Connecting related observations.

Temporal Intelligence — Tracking how threats evolve over time.

Historical Intelligence — Searching historical underground activity.

Continuous Monitoring — Continuously evaluating selected sources and selectors.

Real-Time Monitoring — Detecting relevant intelligence with minimal delay.

Alerting — Notifying analysts when monitored information changes.

Change Detection — Detecting changes to monitored pages or records.

Snapshotting — Maintaining historical versions of monitored content.

Web Archiving — Preserving intelligence for later investigation.

Crawl Scheduling — Scheduling dark-web collection.

Distributed Crawling — Scaling collection across multiple workers.

Crawler Fingerprinting — Identifying collection behavior and source restrictions.

Tor Circuit Management — Managing Tor connections and circuits.

Onion Service Discovery — Finding .onion services.

Onion Link Graphing — Mapping relationships between onion services.

Dark-Web Search — Searching indexed underground content.

Dark-Web Indexing — Building searchable indexes of collected content.

Full-Text Search — Searching intelligence content at scale.

Semantic Search — Searching intelligence by meaning.

Vector Search — Embedding-based intelligence retrieval.

LLM-Assisted Investigation — Using language models to summarize and correlate intelligence.

AI Threat Intelligence — Applying AI to threat intelligence.

Automated IOC Extraction — Automatically extracting technical indicators.

Automated Entity Extraction — Automatically identifying relevant entities.

Automated Threat Classification — Categorizing collected intelligence.

AI-Powered Threat Actor Profiling — Building actor profiles using automated analysis.

Intelligence Summarization — Generating analyst-friendly summaries.

Natural-Language Intelligence Search — Asking questions over intelligence datasets.

Knowledge Graph — Representing entities and relationships as a graph.

Threat Intelligence Graph — Graph representation of indicators, actors, campaigns, and infrastructure.

Dark-Web Knowledge Graph — Connecting underground entities and activity.

Relationship Analysis — Identifying connections between entities.

Link Analysis — Investigating relationships between intelligence objects.

Campaign Tracking — Connecting activity into campaigns.

Threat Cluster Analysis — Grouping related threat activity.

Risk Scoring — Ranking observed intelligence according to risk.

Exposure Scoring — Measuring organizational exposure.

Priority Scoring — Prioritizing intelligence for analysts.

Business Context Enrichment — Connecting intelligence to business information.

Asset Context Enrichment — Connecting dark-web intelligence to organizational assets.

Identity Context Enrichment — Connecting exposed information to identities.

Threat-to-Asset Mapping — Connecting underground activity to organizational assets.

Credential-to-Identity Mapping — Connecting exposed credentials to employees or accounts.

Threat-to-Actor Mapping — Associating intelligence with threat actors.

Threat-to-Infrastructure Mapping — Associating threats with technical infrastructure.

Attack Path Intelligence — Connecting external intelligence to potential attack paths.

Security Operations Integration — Feeding intelligence into SOC workflows.

SIEM Integration — Sending intelligence into SIEM systems.

SOAR Integration — Automating responses to intelligence findings.

EDR Integration — Correlating threat intelligence with endpoint telemetry.

TIP Integration — Integrating with threat-intelligence platforms.

API-Based Intelligence — Providing intelligence through APIs.

Webhook Alerting — Sending real-time intelligence events.

Email Alerting — Delivering monitoring notifications through email.

Slack/Teams Alerting — Sending intelligence notifications to collaboration systems.

Case Management — Managing intelligence investigations.

Investigation Workspaces — Organizing analyst investigations.

Evidence Management — Preserving collected intelligence.

Chain of Custody — Maintaining provenance for evidence.

Operational Security — Protecting investigators and collection infrastructure.

Source Compartmentalization — Separating collection infrastructure and identities.

Legal/Compliance Controls — Ensuring collection and use complies with applicable laws.

Data Retention — Managing intelligence retention periods.

PII Handling — Protecting sensitive personal information.

Credential Handling — Securely managing exposed credential information.

Analyst Collaboration — Enabling multiple analysts to work on investigations.

Threat Intelligence Sharing — Sharing structured intelligence with trusted communities.

STIX/TAXII — Standardized exchange of threat intelligence.

MISP Events — Structured threat-intelligence records.

OpenCTI Knowledge Graph — Graph-based threat intelligence.

YARA Intelligence — Using YARA rules as part of malware intelligence workflows.

Sigma Intelligence — Using Sigma rules for detection engineering.

Detection Engineering — Converting intelligence into security detections.

Threat Hunting — Using intelligence to guide proactive investigations.

Proactive Threat Intelligence — Identifying threats before incidents occur.

Early Warning Intelligence — Detecting signals of emerging threats.

Continuous Threat Exposure Management — Continuously identifying and prioritizing exposure.

Digital Risk Protection — Reducing risks across external digital environments.

Cyber Threat Exposure — Measuring organizational exposure to cyber threats.

External Intelligence Fusion — Combining multiple intelligence sources.

Multi-Source Correlation — Correlating independent sources for stronger intelligence.

Intelligence Automation — Automating collection, processing, and dissemination.

Intelligence-as-Code — Managing intelligence workflows programmatically.

MCP Threat Intelligence — Exposing intelligence capabilities to AI agents through Model Context Protocol.

Agentic Threat Intelligence — Using autonomous AI agents for intelligence collection and analysis.

How to Contribute

Fork the repo.

Add/edit entries in README.md (follow the existing format).

Include: name, official link or GitHub repository, 1–2 sentence description, and whether it is SaaS/hosted or open-source.

Prefer projects with active repositories and meaningful documentation.

For open-source projects, accurately identify the primary capability — dark-web crawling, search, breach monitoring, threat intelligence, OSINT, graph analysis, IOC enrichment, or supporting infrastructure.

Do not label a general-purpose OSINT tool as a complete dark-web monitoring platform unless it actually provides dark-web monitoring functionality.

Verify the project's current license before adding it.

Do not include leaked datasets, stolen credentials, illicit marketplaces, or other unlawful data merely because they are publicly accessible.

Submit a PR with a short explanation.

Star the repo if you find it useful!

Disclaimer

This is a community-curated list — not exhaustive and not an endorsement.

Dark-web monitoring overlaps significantly with CTI, DRP, EASM, CAASM, breach monitoring, credential monitoring, brand protection, fraud intelligence, and threat intelligence.

The open-source ecosystem for complete commercial-grade dark-web monitoring platforms is considerably smaller than the commercial ecosystem. Many open-source projects therefore provide individual collection, search, crawling, intelligence, graph, or correlation capabilities rather than a complete Constella/DarkOwl/Recorded Future equivalent.

Open-source, source-available, open-core, and hosted offerings are not equivalent. Always verify the current license and self-hosting terms before adoption.

Dark-web and underground-source collection can involve legally and ethically sensitive material. Organizations should establish appropriate authorization, legal review, privacy controls, and operational-security procedures before collecting or processing such data.

Do not access, purchase, redistribute, or interact with illicit content merely for monitoring purposes unless you have a lawful and authorized basis to do so.

Dark-web crawlers and Tor-based collection systems can expose investigators and infrastructure to operational, technical, and legal risks.

Collected intelligence may contain credentials, personal information, malware, or other dangerous material. Treat it as sensitive data and implement appropriate isolation, access controls, encryption, retention, and malware-handling procedures.

Intelligence obtained from underground sources may be incomplete, outdated, manipulated, or incorrectly attributed. Validate important findings through multiple independent sources.

Self-hosted open-source systems require appropriate security hardening, patching, monitoring, backups, and maintenance.

Made for CISOs, threat-intelligence teams, SOC analysts, threat researchers, digital-risk teams, fraud teams, incident responders, OSINT investigators, security researchers, and developers building modern dark-web intelligence platforms.
Let's make dark-web monitoring more open, transparent, interoperable, self-hostable, and intelligence-driven.
