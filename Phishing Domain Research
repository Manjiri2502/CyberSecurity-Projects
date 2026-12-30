# Phishing Domain Research: PhishTank and URLhaus

**Author:** Manjiri Harmalkar, Cybrot Technologies
**Sources:** [PhishTank](https://phishtank.org) and [URLhaus](https://urlhaus.abuse.ch)

> ⚠️ **Warning:** This repository references malicious infrastructure. URLs and IP addresses are defanged (`hxxp`, `[.]`). Do not visit them or download anything from them outside an isolated analysis environment. Screenshots also show URLs in their original form.

## Contents

- [Objective](#objective)
- [Methodology](#methodology)
- [PhishTank: brand impersonation](#phishtank-brand-impersonation)
- [URLhaus: malware distribution](#urlhaus-malware-distribution)
- [Indicators of compromise](#indicators-of-compromise)
- [PhishTank vs URLhaus](#phishtank-vs-urlhaus)
- [Recommendations](#recommendations)
- [Limitations](#limitations)

## Objective

Identify and analyse publicly reported phishing and malicious URLs, determine which organisations are being impersonated, and collect Indicators of Compromise (IOCs) to understand the campaigns and their risks.

## Methodology

1. Searched PhishTank by targeted brand for three financial institutions: **ABSA Bank**, **Bank of America / MBNA** and **Barclays**.
2. Reviewed 20 records per brand (60 in total), noting verification status, availability, naming patterns and shared infrastructure.
3. Reviewed recent URLhaus entries, noting status, tags and hosting.

Status values are those shown by each platform when the data was captured (URLhaus entries dated 23 November 2026). They will have changed since.

## PhishTank: brand impersonation

| Brand | Records | Verified phish | Online | Online and verified | Date range of records |
|---|---:|---:|---:|---:|---|
| ABSA Bank | 20 | 6 | 1 | 0 | Sep 2024 to Sep 2026 |
| Bank of America / MBNA | 20 | 4 | 5 | 1 | Aug 2026 to Nov 2026 |
| Barclays | 20 | 12 | 1 | 1 | Apr 2024 to Nov 2026 |
| **Total** | **60** | **22** | **7** | **2** | |

The other 38 records are marked **Unknown** (not verified) and should not be treated as confirmed phishing. Some point to legitimate services.

### ABSA Bank

<img width="1062" height="691" alt="image" src="https://github.com/user-attachments/assets/c4baa23b-10a3-429f-8dfe-a9511d9f8ba0" />


- Four verified records share the host `klapaucios-noply-recmobil[.]pagina-oficial[.]ws` with different paths and parameters (IDs 8773119, 8773104, 8773103, 8773084).
- Brand-themed domain: `absareversal[.]co[.]za` (ID 9242543, verified, offline).
- Portuguese-language URL patterns appear, so the intended victim geography is worth investigating.
- URL shorteners and redirect paths (`/redirecionando/`) appear in several unverified records.
- The only online record (ID 9206849, a Google Sites page) is unverified.

The original research also noted these groupings, which are not visible in the screenshot above:

| Infrastructure | PhishTank IDs |
|---|---|
| `tinyurl[.]com` (shared shortener) | 8739726, 8739724, 8739017, 8739016 |
| `honeydew-moose-561901[.]hostingersite[.]com` | 8739032, 8739027 |
| `c11553b[.]vps-kinghost[.]net` | 8739031, 8739018 |
| `redpenstacklocal[.]com` | 8739035, 8739033 |

### Bank of America / MBNA

<img width="1062" height="763" alt="image" src="https://github.com/user-attachments/assets/286da003-4954-4a65-b927-f21326f0e87f" />

- Brand-impersonating domains: `bankofamericalivesupport[.]com`, `bankofamerica[.]xin`, `okta[.]bofa-update[.]com`, `boadashboard-com[.]vercel[.]app`.
- Cloud and hosting platforms (Vercel, AWS, Azure) and tracking or redirect links appear.
- Hosting is diverse, with no single dominant cluster.

| PhishTank ID | Host | Verification |
|---|---|---|
| 9555090 | `boadashboard-com[.]vercel[.]app` | **Verified phish** |
| 9550291 | `courseworks2[.]columbia[.]edu` | Unknown (university platform) |
| 9531575 | `htytwerghnjas[.]us[.]cc` | Unknown |
| 9530666 | `okta[.]bofa-update[.]com` | Unknown (brand-like, review first) |
| 9529292 | `dream[.]magneticbycifor[.]ro` | Unknown |

The original research also noted bofaanti-frauddept[.]com, Wix and Weebly hosting, and these online records, which are not visible in the screenshot: 9366613 (`update[.]dip[.]vn`), 9366612 (`t[.]co`), 9360324 (`shopy[.]com[.]pk`).

### Barclays

<img width="1062" height="583" alt="image" src="https://github.com/user-attachments/assets/811a2b79-a5b4-4aa0-bfd9-c8dede949614" />


- Domains use Barclays-like names, such as `barclaysnet-webhelp[.]com`, `konten-barclays[.]de` and `barclaycerdus[.]top`.
- Authentication paths such as `/auth/login.php` appear.
- The only online record is verified: ID 9266472 on `blank-page-redirect-gvai[.]bolt[.]host`.

| Infrastructure | PhishTank IDs |
|---|---|
| `barclays-easy[.]meinkundenbereich[.]org` | 9365214, 9365213 |
| `amesulfe[.]s3-website[.]ap-southeast-4[.]amazonaws[.]com` | 9365216, 9365215 |
| `hibazwaj1758642672513[.]1581904[.]meusitehostgator[.]com[.]br` | 9238525, 9238524 |

The original research also grouped further Barclays-themed support domains (IDs 8383537, 8370643, 8365531, 8365298, 8352695, 8350925, with 8941593), suggesting fake customer-support activity.

**Note:** shared hosting, URL patterns or redirect services alone do not show that URLs belong to the same operator or campaign.

## URLhaus: malware distribution

URLhaus tracks URLs used to distribute malware. It complements PhishTank, which focuses on phishing.

<img width="1062" height="625" alt="image" src="https://github.com/user-attachments/assets/f3a3525f-f49d-41ac-9466-effe5d8c623a" />

The snapshot holds **15 URLs** (11 online, 4 offline) on **13 unique hosts**: 8 IP addresses and 5 domain-based hosts.

| Tag | Observed on | Interpretation |
|---|---|---|
| Mozi | 7 IP-based URLs | Botnet malware distribution |
| 32-bit, elf, mips | 2 of the Mozi URLs | Linux / IoT device malware |
| Amos | scope68[.]com | macOS information stealer |
| ClickFix | scope68[.]com | Social-engineering delivery technique |
| Foxveil | scope68[.]com | Malware-associated campaign indicator |
| LummaStealer | Raw GitLab URL | Information stealer |
| hype | HFinex.zip URLs | Needs further validation |

Tags are community-submitted and give initial context, not confirmation.

### 1. Mozi-related infrastructure

| URL | Status |
|---|---|
| `hxxp://61[.]53[.]109[.]209:56312/bin.sh` | Online |
| `hxxp://182[.]119[.]231[.]61:50390/i` | Online |
| `hxxp://182[.]119[.]231[.]61:50390/bin.sh` | Online |
| `hxxp://82[.]59[.]136[.]23:41098/i` | Online |
| `hxxp://113[.]229[.]118[.]247:48740/i` | Online |
| `hxxp://27[.]206[.]60[.]67:34423/i` | Offline |
| `hxxp://125[.]41[.]2[.]240:33435/i` | Offline |

The repeated `/i` and `/bin.sh` paths suggest a common delivery pattern. This data does not show whether any host is an active command-and-control server.

Two further URLs use the same `/i` pattern but carry no tags: `27[.]44[.]144[.]196:32947` and `188[.]150[.]237[.]238:34099` (both online).

### 2. macOS delivery chain: Amos / ClickFix / Foxveil

| URL (truncated by URLhaus) | Status | Tags |
|---|---|---|
| `hxxps://scope68[.]com/f/hjyzam087lx6gnvy44p9wa/rs...` | Online | Amos, ClickFix, Foxveil, Mach-O, macOS, ua-curl |
| `hxxps://scope68[.]com/curl/sqzl9ry2ics/gat9xjur6h...` | Offline | Amos, ClickFix, Foxveil, macOS, ua-curl, zsh |

The Mach-O, zsh and curl indicators are consistent with a macOS malware delivery chain, with ClickFix as a possible initial access method.

### 3. Password-protected ZIP distribution

| URL | Status |
|---|---|
| `hxxps://kplks[.]hypstok[.]info/HFinex.zip` | Online |
| `hxxps://kplkss[.]hypstok[.]info/HFinex.zip` | Online |
| `hxxps://stcb[.]topickks[.]icu/HFinex.zip` | Offline |

The shared filename across domains is a useful correlation point. Password protection can help an archive evade automated inspection.

### 4. LummaStealer

`hxxps://gitlab[.]com/blackcold/skriptgg/-/raw/mai...` (online, truncated by URLhaus). The abuse is of a legitimate platform, so block the specific repository path, not `gitlab.com`.

## Indicators of compromise

A machine-readable list is in [`iocs.csv`](iocs.csv). Its `evidence` column separates indicators visible in the screenshots from those recorded only in the original research. Validate before blocking.

**Domains:** `hypstok[.]info`, `topickks[.]icu`, `scope68[.]com`, `fixiow[.]icu`, `whispragency[.]com`, `zenithsgroupadvisor[.]com`, `servoxs[.]com`, `shandysip[.]com`, `thegifthive[.]co[.]za`, `importexportsgenius[.]com`, `documentazione[.]siap[.]cloud`

**IP addresses (Mozi snapshot):** `61[.]53[.]109[.]209`, `182[.]119[.]231[.]61`, `82[.]59[.]136[.]23`, `113[.]229[.]118[.]247`, `27[.]206[.]60[.]67`, `125[.]41[.]2[.]240`

**IP addresses (original research):** `182[.]117[.]68[.]51`, `170[.]84[.]133[.]228`, `110[.]186[.]230[.]34`, `125[.]42[.]119[.]250`, `222[.]137[.]140[.]116`, `188[.]240[.]231[.]64`, `146[.]56[.]164[.]121`, `45[.]61[.]163[.]210`, `107[.]174[.]33[.]38`

The original research also noted repeated Formbook / PowerShell tags on `whispragency[.]com`, password-protected archives on `fixiow[.]icu` subdomains, and MopsStealer tags on several GitHub-hosted URLs.

## PhishTank vs URLhaus

| Feature | PhishTank | URLhaus |
|---|---|---|
| Focus | Phishing URLs | Malware distribution URLs |
| Best for | Credential-theft site detection | Malware threat detection |
| Verification | Community voting on phish reports | Community submissions with tags and status |
| Payload information | Not a primary feature | Available |
| Blocking integration | Data feed and API | Feeds, DNS blocklists, IDS/IPS rulesets |

## Recommendations

1. Prioritise the two records that are both online and verified (IDs 9555090 and 9266472), and report them to the hosting providers and affected brands.
2. Manually verify the unverified online records before any blocking.
3. Re-check status of all indicators, as it changes quickly.
4. Monitor for new brand-like domain registrations for all three banks.
5. Keep historical ABSA records for spotting reused infrastructure.

## Limitations

- A sample of 20 records per brand is not representative of overall phishing volume, so brands should not be ranked from it.
- No URLs were independently verified or sandboxed; findings rely on platform data.
- Status and tags reflect a point in time.

## Disclaimer

For educational and defensive security research only.
