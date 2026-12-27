### Nobuo Otoi — cybersecurity research, Tokyo

Independent cybersecurity researcher in Tokyo, publishing as [ba-cybersecurity.com](https://ba-cybersecurity.com/research/).

**Main line — vulnerabilities and ransomware.** Flaws in widely used open-source software and errors in Internet standards drafts, each shown with a reproduction, a counterexample or a proof and reported to the maintainers or authors: flaws in 15 projects have been fixed since October 2026, among them a critical authorization bypass in net-snmp for Node.js, and one IETF draft was corrected. Public radars follow when and how far JPCERT/CC alerts and WAF vendors' rules answer exploited vulnerabilities. On ransomware, two studies from public records: what attacks encrypted and what they could not reach, asset by asset in 158 incidents, and a comparison of 649 individuals named in enforcement records that shows no difference between ransomware and extortion actors and quiet intruders.

**Also** web application firewalls (which exclusions lose detection; [WAF Rule Watch](https://ba-cybersecurity.com/radar/waf/), listed in [Awesome-WAF](https://github.com/0xInfection/Awesome-WAF)), email security measurement, and open values in symmetric cryptography.

#### Recent results

Flaws reported to widely used software and fixed; errors found in two IETF documents close to publication (SUIT, CRI) and in one individual draft (ASRA), each shown with a counterexample and answered by an author on the IETF list; published cryptanalysis values improved, corrected or proved optimal.

| | |
|---|---|
| [net-snmp for Node.js (npm)](https://ba-cybersecurity.com/research/net-snmp-empty-user/) | An unauthenticated request with an empty user name could read every value an SNMP agent served, change writable ones and inject alerts. Reported with a suggested fix; released in 3.29.3 within a day ([GHSA-pg9p-672x-44jc](https://github.com/markabrahams/node-net-snmp/security/advisories/GHSA-pg9p-672x-44jc), Critical 9.1). |
| [gitolite](https://ba-cybersecurity.com/research/#impl) | A user denied access to a repository in a subdirectory could still push to it by writing its name as `team//secret`, if a broader rule allowed them. Reported with a suggested fix; fixed in 3.6.16 ([CVE-2026-158803](https://www.cve.org/CVERecord?id=CVE-2026-158803), High 8.1). |
| [FreeRADIUS](https://ba-cybersecurity.com/research/freeradius-teap/) | TEAP could accept a client without verifying any MAC. Reproduced and reported; fixed in source (v3.2.x), credited in the commit. |
| [Langfuse](https://ba-cybersecurity.com/research/langfuse-organization-invite/) | Any member, whatever their role, could invite users into the organization by naming a project of another organization. Reported; fixed and listed in the Hall of Fame on Langfuse's responsible-disclosure page. |
| [Mealie](https://ba-cybersecurity.com/research/mealie-notifier-reassignment/) | Any user could move an event notifier into another group or household by sending the tenant fields in an update, and then receive that household's activity. Reported; fixed in 3.31.0 ([GHSA-qwhr-6537-wj7f](https://github.com/mealie-recipes/mealie/security/advisories/GHSA-qwhr-6537-wj7f), Moderate). |
| [python-cwt (COSE)](https://ba-cybersecurity.com/research/cose-duplicate-label/) | A signed or encrypted COSE message with the same protected-header label twice was verified, silently keeping the last value, where RFC 9052 requires rejection. Reported; fixed the same day and released in 4.0.0. |
| [Other fixes](https://ba-cybersecurity.com/research/#impl) | acme2certifier (certificate issued without solving any challenge, with one supported non-default database handler), walt.id identity (someone else's credential accepted), Haraka (open relay with a non-default relay option), GLAuth (unauthenticated requests crash the LDAP server, High, [CVE-2026-160627](https://www.cve.org/CVERecord?id=CVE-2026-160627) credited to Bulwark Advisory LLC, [GHSA-q4p3-535j-qv7p](https://github.com/glauth/glauth/security/advisories/GHSA-q4p3-535j-qv7p)), Credo, ruby-jwt, wallabag, http-message-signatures, zkryptium. Ten of the fifteen projects have published an advisory. |
| [SUIT (IETF)](https://ba-cybersecurity.com/research/suit-version-comparison/) | A firmware version condition for a final release also accepted its pre-releases. Hand-checkable counterexample; an author confirmed the error, and revision -17 (2 Nov 2026) changed the encoding. [Code](https://github.com/otoinobuo/suit-verify) |
| [CRI (IETF CoRE)](https://ba-cybersecurity.com/research/cri-reference-resolution/) | One reference could resolve to two different addresses: 3 mismatches with RFC 3986, with counterexamples and fixes. An author replied that the necessary corrections will be made. [Code](https://github.com/otoinobuo/cri-verify) |
| [ASPA and ASRA (IETF SIDROPS)](https://ba-cybersecurity.com/research/aspa-asra-verification/) | ASPA route-leak detection proved correct in Lean 4 for paths of any length; the proposed ASRA extension can mark a correct route Invalid. Counterexample and proved fix; an author replied that they will re-check the algorithms and remove the issue. [Code](https://github.com/otoinobuo/aspa-verify) |
| [ECDSA weak-key rule (CA/B Forum draft ballot)](https://ba-cybersecurity.com/research/ecdsa-scalar-rule/) | The proposed rule rejects private scalars below 256 but accepts n − k and k⁻¹, recovered by the same search at the same cost. Keys derived from the eight eMudhra incident keys; Lean 4 proof. The drafter agreed they are as easy to attack but declined the change, citing no real-world cases. [Code](https://github.com/otoinobuo/ecdsa-scalar-verify) |
| [ARADI (NSA cipher)](https://ba-cybersecurity.com/research/aradi-6r-optimum/) | In CLAASP's model, the best six-round differential trail has weight 82, not the 84 that Table 4 of *CLAASPing ARADI* prints as optimal; lower bound from 945 DRAT-checked subproblems. Not an attack. [Code](https://github.com/otoinobuo/aradi-6r-optimum) |
| [Ascon](https://ba-cybersecurity.com/research/ascon-active-sboxes/) | Characteristics with fewer active S-boxes than the best published ones we found: 42 over 4 rounds (was 43), 68 over 5 (was 72). Not an attack. [Code](https://github.com/otoinobuo/ascon-trails) |
| [SPECK128 (NSA cipher)](https://ba-cybersecurity.com/research/speck128-12-rounds/) | No 12-round differential characteristic of weight 65 or less exists, so the known best weight 66 is optimal. The split and the 89 shortest subproblems carry DRAT certificates; a second encoding and solver agree. Not an attack. [Preprint](https://doi.org/10.5281/zenodo.24211677) |
| [SPEEDY-192 and Ballet](https://ba-cybersecurity.com/research/ballet-speedy-tables/) | SPEEDY-192: the four-round minimum number of active S-boxes, left open as [33, 34], is 34, and the best published three-round characteristic is optimal. Ballet: characteristics lighter than the published ones for 14 to 16 rounds, and DRAT certificates for the eight-round optima 37 and 38. Not an attack. [Code](https://github.com/otoinobuo/cipher-tables-certified) |
| [HIGHT (Korean and ISO standard cipher)](https://ba-cybersecurity.com/research/hight-optimal-trails/) | No 12-round differential characteristic of weight below 53 exists, so the best published one is optimal (that row was open); the optima for 1 to 11 rounds and all 2,777 pieces of the 12-round search have DRAT proofs checked by drat-trim. Linear characteristics: the optima for 10 to 12 rounds are 18, 22 and 25, the 10-round one below the best published 19, also with checked proofs. Not an attack. [Preprint v3](https://doi.org/10.5281/zenodo.25673569) |

All results and their status: [ba-cybersecurity.com/research](https://ba-cybersecurity.com/research/)

#### Papers and talks

| | |
|---|---|
| [What Ransomware Encrypted and What It Could Not: Asset-Level Evidence from 158 Publicly Documented Incidents](https://ba-cybersecurity.com/research/ransomware-encryption-reach/) | Technical report, December 2026. [Data and code](https://github.com/otoinobuo/ransomware-encryption-reach) |
| [Do Ransomware and Extortion Actors Differ from Quiet Intruders? A Comparison of Individuals Named in Public Cybercrime Enforcement Records, 2014–2026](https://ba-cybersecurity.com/research/ransomware-vs-covert-intruders/) | Preprint, December 2026. [Code](https://github.com/otoinobuo/ransomware-vs-covert-intruders) |
| [Which WAF Exclusions Lose Detection? Measuring Public ModSecurity and CRS Exclusion Files Against the CRS Regression Suite](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7769859) | Technical report, November 2026 (Zenodo; also on SSRN). [Code](https://github.com/otoinobuo/waf-exclusion-loss) |
| [RFC 10070 client-authentication audience: five open-source OAuth servers](https://ba-cybersecurity.com/research/rfc10070-audience-conformance/) | Conformance note, November 2026: all five still accept the token-endpoint URL that RFC 10070 forbids. Not a vulnerability. [Code](https://github.com/otoinobuo/rfc10070-aud-conformance) |
| [How Often Do Spam Filters' Hidden-Text Rules Flag Current Benign HTML Email?](https://ba-cybersecurity.com/research/hidden-text-benign-email/) | Talk, IEICE Technical Committee on Internet Architecture (IA), 3 December 2026 |
| [Hidden to Whom? Invisible Text in Ordinary HTML Email and the Rules Against It](https://doi.org/10.21203/rs.3.rs-11230329/v1) | Preprint, Research Square, November 2026 |
| [What the Inbox Remembers: Receiver-Side Longitudinal Measurement of Email Authentication and Inbound TLS, 2005–2026](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7552629) | Preprint, SSRN, October 2026 |
| [Japanese municipal websites: hosting and RPKI](https://ba-cybersecurity.com/research/jp-municipal-hosting-rpki/) | Dataset, Zenodo, doi:10.5281/zenodo.23692415 |

#### Radars and writing

| | |
|---|---|
| [Cyber Defense Observatory](https://ba-cybersecurity.com/) | Daily radars built from public sources: exploited vulnerabilities and how quickly Japanese alerts follow them, ransomware leak-site claims and negotiations, breaches disclosed in Japan and the US, WAF rule updates, PHP2Shell, web infrastructure. Data archive: [ba-radar-data](https://github.com/otoinobuo/ba-radar-data) (CC BY 4.0) |
| [What an AWS WAF log can and cannot tell you](https://ba-cybersecurity.com/writing/aws-waf-logs) | Article |
| [Exposed endpoint? Assess it. Don't scope it out.](https://ba-cybersecurity.com/writing/assess-dont-scope-out) | Article |
| [PHP's two critical RCEs (CVE-2026-109618, CVE-2026-109619)](https://ba-cybersecurity.com/writing/php-rce-cve-2026-109618) | What a WAF can and cannot do |

#### Links

[Research](https://ba-cybersecurity.com/research/) · [ORCID 0009-0001-1445-3612](https://orcid.org/0009-0001-1445-3612) · [Google Scholar](https://scholar.google.com/citations?user=VAyhjUUAAAAJ) · [SSRN](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=13422298) 

<sub><a href="https://ba-cybersecurity.com/">Nobuo Otoi (乙井信男) as ba-cybersecurity.com</a></sub>
