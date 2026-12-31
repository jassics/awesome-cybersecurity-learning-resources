# Awesome Cybersecurity Learning Resources
One place to find cybersecurity learning material: books, videos, courses, labs, tools, certifications, newsletters and reference standards. It is for people starting out and for working professionals who need a good source quickly.

![cybersecurity learning resources](images/awesome-cybersecurity-learning-resources.png)

## ToC
1. [Start here](#start-here)
2. [Domain guides](#domain-guides)
3. [Quick reference for professionals](#quick-reference-for-professionals)
4. [What changed recently](#what-changed-recently)
5. [Books](#books)
6. [Videos](#videos)
7. [Free/Paid Courses](#freepaid-courses)
8. [Free/Paid Labs](#freepaid-labs)
9. [Certifications](#certifications)
10. [Newsletters and podcasts](#newsletters-and-podcasts)
11. [Articles and communities](#articles-and-communities)
12. [Events and conferences](#events-and-conferences)
13. [Related repositories](#related-repositories)
14. [Contributing](#contributing)

## Start here
| You are | Read first | Then |
|---------|------------|------|
| New to IT and security | [Foundations](awesome-foundations-learning-resources.md) | One beginner lab path, then pick a domain |
| A developer | [Application security](awesome-appsec-learning-resources.md) | [API security](awesome-api-security-learning-resources.md), [DevSecOps](awesome-devsecops-learning-resources.md) |
| A sysadmin, cloud or DevOps engineer | [Cloud security](awesome-cloud-security-learning-resources.md) | [IAM](awesome-iam-identity-security-learning-resources.md), [Containers](awesome-container-security-learning-resources.md) |
| Aiming for a SOC or defender role | [SOC / blue team](awesome-soc-blue-team-learning-resources.md) | [DFIR](awesome-dfir-learning-resources.md), [Threat intelligence](awesome-threat-intel-learning-resources.md) |
| Aiming for an offensive role | [Penetration testing](awesome-pentest-learning-resources.md) | [Red team and AD](awesome-red-team-ad-learning-resources.md), [Bug bounty](awesome-vulnerability-management-learning-resources.md#bug-bounty-learning) |
| Coming from audit, legal or project work | [GRC](awesome-grc-learning-resources.md) | [Security leadership](awesome-security-leadership-learning-resources.md) |
| Building or securing AI systems | [AI/ML security](awesome-aiml-security-learning-resources.md) | [Security architecture](awesome-security-architecture-learning-resources.md) |
| A senior engineer, lead or CISO | [Security leadership](awesome-security-leadership-learning-resources.md) | [Security architecture](awesome-security-architecture-learning-resources.md), [Quick reference](#quick-reference-for-professionals) |

## Domain guides
**Foundations**
- [Cybersecurity foundations](awesome-foundations-learning-resources.md)
- [Network security](awesome-network-security-learning-resources.md)
- [Cryptography](awesome-cryptography-learning-resources.md)

**Build and secure**
- [Application security](awesome-appsec-learning-resources.md)
- [API security](awesome-api-security-learning-resources.md)
- [DevSecOps](awesome-devsecops-learning-resources.md)
- [Cloud security](awesome-cloud-security-learning-resources.md)
- [Container and Kubernetes security](awesome-container-security-learning-resources.md)
- [IAM and identity security](awesome-iam-identity-security-learning-resources.md)
- [AI/ML security](awesome-aiml-security-learning-resources.md)
- [Security architecture and threat modeling](awesome-security-architecture-learning-resources.md)

**Attack and test**
- [Penetration testing (web)](awesome-pentest-learning-resources.md)
- [Red team and Active Directory](awesome-red-team-ad-learning-resources.md)
- [Mobile security](awesome-mobile-security-learning-resources.md)
- [Binary exploitation](awesome-binary-exploitation-learning-resources.md)
- [OSINT](awesome-osint-learning-resources.md)

**Detect and respond**
- [SOC / blue team](awesome-soc-blue-team-learning-resources.md)
- [Digital forensics and incident response](awesome-dfir-learning-resources.md)
- [Threat intelligence](awesome-threat-intel-learning-resources.md)
- [Malware analysis and reverse engineering](awesome-malware-reversing-learning-resources.md)
- [Vulnerability management and bug bounty](awesome-vulnerability-management-learning-resources.md)

**Specialized environments**
- [ICS / OT security](awesome-ics-ot-security-learning-resources.md)
- [IoT and hardware security](awesome-iot-hardware-security-learning-resources.md)
- [Blockchain and smart contract security](awesome-blockchain-security-learning-resources.md)

**Govern and lead**
- [Governance, risk and compliance](awesome-grc-learning-resources.md)
- [Security leadership](awesome-security-leadership-learning-resources.md)

## Quick reference for professionals
Bookmark these. They are primary sources, not commentary.

| Need | Go to |
|------|-------|
| Is this CVE being exploited? | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), [EPSS](https://www.first.org/epss/) |
| Look up a vulnerability | [CVE](https://www.cve.org/), [NVD](https://nvd.nist.gov/), [OSV](https://osv.dev/), [GitHub Advisories](https://github.com/advisories), [EUVD](https://euvd.enisa.europa.eu/) |
| Score severity | [CVSS v4.0 calculator](https://www.first.org/cvss/calculator/4.0) |
| Attacker and defender techniques | [MITRE ATT&CK](https://attack.mitre.org/), [D3FEND](https://d3fend.mitre.org/), [ATLAS (AI)](https://atlas.mitre.org/) |
| Weakness types | [CWE](https://cwe.mitre.org/), [CWE Top 25](https://cwe.mitre.org/top25/) |
| OWASP Top 10 lists | [Web](https://top10.owasp.org/2025/), [API](https://api-security.owasp.org/editions/2023/en/0x00-header/), [LLM](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/), [Agentic](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/), [Mobile](https://owasp.org/www-project-mobile-top-10/), [CI/CD](https://owasp.org/www-project-top-10-ci-cd-security-risks/) |
| How to build it securely | [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/), [ASVS](https://asvs.owasp.org/) |
| How to test it | [OWASP WSTG](https://owasp.org/www-project-web-security-testing-guide/stable/), [MASTG (mobile)](https://mas.owasp.org/MASTG/) |
| Hardening baselines | [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) |
| Control frameworks | [NIST CSF 2.0](https://www.nist.gov/cyberframework), [NIST SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), [CIS Controls](https://www.cisecurity.org/controls) |
| Detection rules | [Sigma](https://github.com/SigmaHQ/sigma), [Elastic](https://github.com/elastic/detection-rules), [Splunk](https://github.com/splunk/security_content) |
| Living-off-the-land binaries | [GTFOBins](https://gtfobins.org/), [LOLBAS](https://lolbas-project.github.io/), [LOLDrivers](https://www.loldrivers.io/) |
| Decode or transform data | [CyberChef](https://gchq.github.io/CyberChef/) |
| Incident response guidance | [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final), [CISA playbooks](https://www.cisa.gov/resources-tools/resources/federal-government-cybersecurity-incident-and-vulnerability-response-playbooks) |
| Define a term | [NIST glossary](https://csrc.nist.gov/glossary) |

## What changed recently
Older courses and blog posts may not reflect these. Checked in December 2026.

| Change | Why it matters |
|--------|----------------|
| [CompTIA Security+ V8 (SY0-801)](https://www.comptia.org/en/certifications/security/v8/) launched in November 2026 | The English SY0-701 exam is [reported to retire on June 11, 2027](https://www.decryptiondigest.com/blog/security-plus-sy0-701-retirement-june-11-2027-what-holders-need-to-know). Match your study material to the version you book. |
| Microsoft [AZ-500 retired](https://www.pearsonvue.com/us/en/microsoft/updates.html) on August 31, 2026 | [SC-500](https://learn.microsoft.com/en-us/credentials/certifications/cloud-and-ai-security-engineer-associate/) covers cloud and AI security instead. |
| [ISC2's free CC exam program](https://www.isc2.org/insights/2026/04/one-million-certified-cyber-conclusion) closed to new participants on May 20, 2026 | CC is now a paid exam for new candidates. |
| AWS Security Specialty moved to [SCS-C03](https://aws.amazon.com/certification/certified-security-specialty/) in December 2025 | SCS-C02 material is out of date. |
| Cisco CyberOps became [CCNA / CCNP Cybersecurity](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/cybersecurity/ccna-cybersecurity/exams-and-training.html) in 2026 | Same track, new name in job adverts. |
| [OWASP GenAI LLM Top 10 (2026)](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) was published | Replaces the 2025 list. |
| [OWASP MASTG v2](https://mas.owasp.org/MASTG/) and [MASWE v1](https://mas.owasp.org/MASWE/) were released in 2026 | Mobile test cases were reorganized. |
| [NVD limits full enrichment](https://www.nist.gov/news-events/news/2026/04/nist-updates-nvd-operations-address-record-cve-growth) to prioritized CVEs since April 15, 2026 | A missing NVD score does not mean low risk. |

## Books
Books that are useful whatever domain you choose.

1. [Secure By Design](https://www.amazon.in/Secure-Design_p1-Dan-Bergh-Johnsson/dp/1617294357) - Highly recommended.
2. [Security Engineering 3rd Edition](https://www.amazon.in/Security-Engineering-Building-Dependable-Distributed/dp/1119642787)
3. [The Web Application Hacker's Handbook](https://www.amazon.in/Web-Application-Hackers-Handbook-Exploiting-ebook/dp/B005LVQA9S) - This was my first book when I started working as a penetration tester in 2014.
4. [Thinking Security](https://www.amazon.in/Thinking-Security-Addison-Wesley-Professional-Computing-ebook/dp/B018WFEESS)
5. [Schneier on Security](https://www.amazon.in/Schneier-Security-Bruce/dp/0470395354) - A little old now, but still useful for an overall idea of security. I enjoyed reading it!
6. [The Phoenix Project](https://www.amazon.in/Phoenix-Project-Helping-Business-Grayscale/dp/9355428588)

## Videos
1. [How to build a career in Cybersecurity](https://www.youtube.com/watch?v=TPoI1vwcdxo)
2. [Cybersecurity Roadmap for Beginners](https://www.youtube.com/watch?v=-qklv1WXdmo)
3. [Most underrated skills in Cybersecurity](https://www.youtube.com/watch?v=bUn_4b-Bkms)
4. [Top 3 skills for a successful career in Cybersecurity](https://www.youtube.com/watch?v=j2IyXcZ2VTY)
5. [Professor Messer](https://www.youtube.com/@professormesser) - Free CompTIA courses.
6. [Simply Cyber by Gerald Auger](https://www.youtube.com/@SimplyCyber) - Daily threat briefing and career advice.
7. [DEF CON conference archive](https://www.youtube.com/@DEFCONConference)

## Free/Paid Courses
1. [Foundations of Cybersecurity by Google](https://www.coursera.org/learn/foundations-of-cybersecurity)
2. [Google Cybersecurity Professional Certificate](https://www.coursera.org/professional-certificates/google-cybersecurity)
3. [Certified in Cybersecurity Specialization by ISC2](https://www.coursera.org/specializations/certified-in-cybersecurity)
4. [CS50's Introduction to Cybersecurity (Harvard, free)](https://cs50.harvard.edu/cybersecurity/)
5. [Microsoft SC-900 Fundamentals](https://learn.microsoft.com/en-us/certifications/security-compliance-and-identity-fundamentals/)
6. [Cisco Networking Academy - free cybersecurity courses](https://www.netacad.com/cybersecurity)
7. [CISA GRC Study Portal](https://cisa-grc-study-portal.nealfrazier.tech) - Free, no-signup browser-based CISA exam simulator using official ISACA 5-domain weights with flashcards, evidence mapper, GRC crosswalk, and risk register.

## Free/Paid Labs
Practice only on systems you own or are explicitly allowed to test.

**General and offensive**
1. [Hack The Box](https://www.hackthebox.com/) - Recommended.
2. [TryHackMe](https://tryhackme.com/) - Guided; the easiest start.
3. [PortSwigger Web Security Academy](https://portswigger.net/web-security/all-labs) - Free. Must go through.
4. [VulnHub](https://www.vulnhub.com/) - Downloadable vulnerable VMs.
5. [OverTheWire (free)](https://overthewire.org/wargames/) - Linux and security wargames.
6. [picoCTF](https://picoctf.org/) - Beginner-friendly CTF.
7. [Hacker101 by HackerOne](https://www.hacker101.com/)
8. [Parrot CTF](https://parrot-ctfs.com/)
9. [CTFtime](https://ctftime.org/) - Calendar of CTF events.
10. [Dark-Moon](https://github.com/ASCIT31/Dark-Moon) - Open-source (AGPL-3.0), self-hosted AI penetration testing tool. Run it only against labs or systems you may test.
11. [VibeHacking](https://github.com/lsszz2100/VibeHacking) - Free AI-era security curriculum (75 sections, 526 chapters) with a browser terminal wargame of 4,375 challenges.
12. [Ratchet Station](https://ratchetstation.dev/) - Free, open-source vulnerable web app with a live target covering OWASP Top 10 (2025) categories; each captured flag is patched and the next version ships harder. Also runs locally with Docker.
13. [HackLab Trainer](https://github.com/NullAITech/hacklab-trainer) - Open-source (MIT) local Python & pentest-scripting workbench with 32 modules, 95 checks, 37 live examples, and a built-in loopback practice lab (zero external CDNs).

**Defensive**

14. [LetsDefend](https://www.letsdefend.io/) - Guided SOC incidents.
15. [CyberDefenders](https://cyberdefenders.org/) - Blue-team and DFIR challenges.
16. [KC7 (free)](https://kc7cyber.com/) - Story-driven threat hunting with KQL.
17. [RangeForce](https://www.rangeforce.com/) - Blue-team labs.
18. [SOC Home Lab](https://github.com/szzxli/soc-home-lab) - Browser-based SOC home lab with CISA KEV hunt packs and detection demos, no install.

## Certifications
Certifications help with HR filters and structure your study. Skills, write-ups and references get you hired. Each domain guide lists its own; use the [Security Certification Roadmap](https://pauljerimy.com/security-certification-roadmap/) to compare them all.

| Stage | Commonly requested |
|-------|--------------------|
| Entry | ISC2 CC, CompTIA Security+, Microsoft SC-900 |
| Defender | CompTIA CySA+, BTL1, HTB CDSA, Microsoft SC-200, GCIH |
| Offensive | eJPT, PNPT, HTB CPTS, OSCP |
| Cloud | AWS Security Specialty, Microsoft SC-500, CCSK, CCSP |
| AppSec / DevSecOps | CSSLP, OSWE, CDP, CKS |
| AI security | CompTIA SecAI+, CAISP, OSAI, GAIPT |
| Audit and risk | CISA, CRISC, CGRC, ISO 27001 Lead Auditor |
| Senior and leadership | CISSP, CISM, ISSAP |

<details>
<summary><b>Certifications by provider</b></summary>

| Provider | Certifications |
|----------|----------------|
| ISC2 | CC, SSCP, CISSP, CCSP, CSSLP, CGRC, ISSAP |
| ISACA | CISA, CISM, CRISC, CGEIT, CDPSE, AAISM |
| CompTIA | Security+, CySA+, PenTest+, SecurityX (formerly CASP+), SecAI+ |
| OffSec | OSCP, OSEP, OSWA, OSWE, OSED, OSEE, OSMR, OSWP, OSAI |
| GIAC (SANS) | GSEC, GCIH, GCIA, GCFA, GREM, GPEN, GWAPT, GCSA, GCLD, GCPN, GWEB, GSLC, GAIPS, GAIPT |
| Hack The Box | CPTS, CWES, CWEE, CDSA |
| INE Security | eJPT, eCPPT, eWPT, eWPTX, eMAPT |
| Altered Security / Zero-Point Security | CRTP, CRTE, CARTP / CRTO |
| Microsoft | SC-900, SC-200, SC-300, SC-500, SC-100 |
| AWS / Google Cloud | Security Specialty (SCS-C03) / Professional Cloud Security Engineer |
| CNCF | KCNA, KCSA, CKA, CKS |
| Cloud Security Alliance | CCSK, CCAK |
| EC-Council | CEH, CHFI, CPENT, CSA, ECIH, ECDE, CASE, CCISO |
| Practical DevSecOps | CDP, CDE, CCSE, CCNSE, CTMP, CASP, CSSE, CAISP |
| APIsec University | CASA, ACP |

</details>

## Newsletters and podcasts
Pick two or three. You will not read them all.

1. [tl;dr sec by Clint Gibler](https://tldrsec.com/) - Weekly AppSec, cloud and AI security digest (recommended).
2. [Risky Business](https://risky.biz/) - Podcast and newsletter.
3. [Dark Reading](https://www.darkreading.com/newsletter-signup/) - Recommended.
4. [Krebs on Security](https://krebsonsecurity.com/subscribe/)
5. [Schneier's Crypto-Gram](https://www.schneier.com/crypto-gram/) - Very interesting one.
6. [The Hacker News](https://thehackernews.com/#email-outer)
7. [SANS newsletters](https://www.sans.org/newsletters/)
8. [Detection Engineering Weekly](https://www.detectionengineering.net/)
9. [CloudSecList](https://cloudseclist.com/) - Cloud security.
10. [AWS Security Digest](https://awssecuritydigest.com/)
11. [Cloud Security Newsletter](https://www.cloudsecuritynewsletter.com/)
12. [APIsecurity.io](https://apisecurity.io/) - API security.
13. [Zero Day by Kim Zetter](https://www.zetter-zeroday.com/)
14. [CSO Online](https://www.csoonline.com/newsletters/signup/)
15. [OpenSSF blog](https://openssf.org/blog/) - Open-source supply chain.
16. [Security Magazine](https://www.securitymagazine.com/)
17. [Cyber Magazine](https://cybermagazine.com/)
18. [Darknet Diaries](https://darknetdiaries.com/) - Podcast; true stories, good for beginners.
19. [CyberWire Daily](https://thecyberwire.com/podcasts/daily-podcast) - Short daily news podcast.

## Articles and communities
1. [Reddit: How to get started in Cybersecurity](https://www.reddit.com/r/cybersecurity/comments/ti6a1n/how_to_get_started_into_cybersecurity/)
2. [Quora: How do I start a career in cybersecurity](https://www.quora.com/How-do-I-start-a-cybersecurity-career-from-scratch-with-zero-knowledge)
3. [SANS posters and cheat sheets (free)](https://www.sans.org/posters/)
4. [The Book of Secret Knowledge](https://github.com/trimstray/the-book-of-secret-knowledge) - Broad collection of tools and cheat sheets.
5. [Minimum Cybersecurity Stack for Small MSP Clients](https://izikipizi.github.io/nizlo-msp-operations-resources/minimum-cybersecurity-stack-small-msp.html) - Outcome-focused guide covering identity, endpoint, email, backup, logging, and incident-response baselines without prescribing specific vendors.
6. [Awesome Hacking](https://github.com/Hack-with-Github/Awesome-Hacking) - Index of other security lists.

## Events and conferences
Attend, volunteer or present. Look for local chapters near you, such as BSides Bangalore, Null Hyderabad or Nullcon Goa.

| Meetup/Conference | Type |
|-------------------|------|
| [Null](https://null.community/) | Chapters |
| [Nullcon](https://nullcon.net/) | International |
| [DEF CON](https://defcon.org/) | International |
| [Black Hat](https://www.blackhat.com/) | International |
| [OWASP](https://owasp.org/chapters/) | Chapters |
| [BSides](https://bsides.org/) | Chapters |
| [CXO Cywayz](https://cxocywayz.com/) | Chapters |
| [The Hackers Meetup](https://thehackersmeetup.org/) | Chapters |
| [bi0s](https://bi0s.in/) | Chapters |
| [ISC2](https://www.isc2.org/chapters) | Chapters |
| [ISACA](https://www.isaca.org/membership/local-chapters) | Chapters |
| [DevSecCon by Snyk](http://devseccon.com/) | International |

## Related repositories
1. [Security Study Plan](https://github.com/jassics/security-study-plan)
2. [Security Interview Questions](https://github.com/jassics/security-interview-questions)
3. [Awesome AWS Security](https://github.com/jassics/awesome-aws-security)
4. [Awesome GenAI Security](https://github.com/jassics/awesome-genai-security)
5. [Awesome Claude Security](https://github.com/jassics/awesome-claude-security)
6. [Cybersecurity career roadmap](https://github.com/jassics/cybersecurity-roadmap)
7. [Cybersecurity FAQs](https://github.com/jassics/cybersecurity-career-faq)
8. [Cybersecurity Slides](https://github.com/jassics/cybersecurity-slides)
9. [Python for Cybersecurity](https://github.com/jassics/python-for-cybersecurity)
10. [Learn Linux Commands](https://github.com/jassics/learn-linux-commands)

## Contributing
Corrections and additions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first, then open a pull request or contact **Sanjeev** on [LinkedIn](https://www.linkedin.com/in/jassics/).

> [!NOTE]
> This list does not accept affiliate, referral or sponsored links; please report any you find. A listing is not an endorsement, and prices, exam versions and free tiers change, so check the provider's page before you pay.
