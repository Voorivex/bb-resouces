# Bug Bounty Resources

A curated list of resources for learning bug bounty hunting and keeping your methodology current: write-ups, talks, labs, blogs, people and communities.

Every link was checked on 2026-12-06. Found a dead link, or a resource that belongs here? Open an issue or a pull request.

## Contents

- [Write-ups](#write-ups)
    - [Recon and JavaScript Analysis](#recon-and-javascript-analysis)
    - [XSS and Client-Side](#xss-and-client-side)
    - [Authentication, OAuth and Account Takeover](#authentication-oauth-and-account-takeover)
    - [Access Control and IDOR](#access-control-and-idor)
    - [SSRF](#ssrf)
    - [Injection and RCE](#injection-and-rce)
    - [Request Smuggling and Web Cache](#request-smuggling-and-web-cache)
    - [Business Logic and Race Conditions](#business-logic-and-race-conditions)
    - [Cloud and Infrastructure](#cloud-and-infrastructure)
    - [Methodology and Career](#methodology-and-career)
- [Videos and Talks](#videos-and-talks)
- [Practice Labs](#practice-labs)
- [Blogs to Follow](#blogs-to-follow)
- [Newsletters](#newsletters)
- [Podcasts](#podcasts)
- [Medium Tags to Follow](#medium-tags-to-follow)
- [People to Follow](#people-to-follow)
    - [X (Twitter)](#x-twitter)
    - [GitHub](#github)
    - [YouTube](#youtube)
- [Communities](#communities)

## Write-ups

Grouped by topic, newest first. Tags name the techniques each write-up teaches.

### Recon and JavaScript Analysis

| Write-up | Author | Year | Tags |
| :--- | :--- | :---: | :--- |
| [ASP.NET MVC View Engine Search Patterns](https://lab.ctbb.show/research/asp-net-mvc-view-engine-search-patterns) | Diyan Apostolov | 2025 | `Recon` `Info Disclosure` |
| [Source Code Disclosure in ASP.NET apps](https://ptswarm.com/blog/source-code-disclosure-in-asp-net-apps/) | Arseniy Sharoglazov | 2024 | `Info Disclosure` `Recon` |
| [Client-side JavaScript Instrumentation](https://blog.doyensec.com/2023/09/25/clientside-javascript-instrumentation.html) | Dennis Goodlett | 2023 | `Recon` `JavaScript` |
| [Finding that one weird endpoint, with Bambdas](https://portswigger.net/research/finding-that-one-weird-endpoint-with-bambdas) | James Kettle | 2023 | `Recon` `Methodology` |
| [What Does This Key Open? - Docker Container Images (4/4)](https://labs.watchtowr.com/what-does-this-key-open/) | Aliz Hammond | 2023 | `Recon` `Info Disclosure` |
| [An Out Of Scope domain Leads To a Critical Bug\[$1500\]](https://medium.com/@shakti.gtp/an-out-of-scope-domain-leads-to-a-critical-bug-1500-f228d2c7db4b) | shakti mohanty | 2022 | `Recon` `Methodology` |
| [Maximizing the potential of the “Subfinder”](https://muhdaffa.medium.com/maximizing-the-potential-of-the-subfinder-562fc7e7e9e4) | Muhammad Daffa | 2022 | `Recon` |
| [How I Scored 1K Bounty Using Waybackurls](https://infosecwriteups.com/how-i-scored-1k-bounty-using-waybackurls-717d9673ca52) | Sicksec | 2021 | `Recon` |
| [Javascript for bug bounty hunters - part 1](https://bitthebyte.medium.com/javascript-for-bug-bounty-hunters-part-1-dd08ed34b5a8) | Ahmed Ezzat (BitTheByte) | 2020 | `JavaScript` `Recon` |
| [Javascript for bug bounty hunters - part 2](https://bitthebyte.medium.com/javascript-for-bug-bounty-hunters-part-2-f82164917e7) | Ahmed Ezzat (BitTheByte) | 2020 | `JavaScript` `Recon` |
| [Javascript for bug bounty hunters - part 3](https://bitthebyte.medium.com/javascript-for-bug-bounty-hunters-part-3-3b987f24ab27) | Ahmed Ezzat (BitTheByte) | 2020 | `JavaScript` `Recon` |
| [Recon - my way.](https://medium.com/@ehsahil/recon-my-way-82b7e5f62e21) | Sahil Ahamad | 2018 | `Recon` `Methodology` |

### XSS and Client-Side

| Write-up | Author | Year | Tags |
| :--- | :--- | :---: | :--- |
| [Cookie Chaos: How to bypass __Host and __Secure cookie prefixes](https://portswigger.net/research/cookie-chaos-how-to-bypass-host-and-secure-cookie-prefixes) | Zakhar Fedotkin | 2025 | `CSRF` `Account Takeover` |
| [Exploring the DOMPurify library: Hunting for Misconfigurations (2/2)](https://mizu.re/post/exploring-the-dompurify-library-hunting-for-misconfigurations) | Mizu | 2025 | `XSS` `JavaScript` |
| [Make Self-XSS Great Again](https://blog.slonser.info/posts/make-self-xss-great-again/) | Slonser | 2025 | `XSS` |
| [Nonce CSP bypass using Disk Cache](https://jorianwoltjer.com/blog/p/research/nonce-csp-bypass-using-disk-cache) | Jorian Woltjer | 2025 | `CSP` `XSS` |
| [Stealing HttpOnly cookies with the cookie sandwich technique](https://portswigger.net/research/stealing-httponly-cookies-with-the-cookie-sandwich-technique) | Zakhar Fedotkin | 2025 | `XSS` `Account Takeover` |
| [Exploiting Client-Side Path Traversal to Perform Cross-Site Request Forgery - Introducing CSPT2CSRF](https://blog.doyensec.com/2024/07/02/cspt2csrf.html) | Maxence Schmitt | 2024 | `CSRF` `JavaScript` |
| [Exploring the DOMPurify library: Bypasses and Fixes (1/2)](https://mizu.re/post/exploring-the-dompurify-library-bypasses-and-fixes) | Mizu | 2024 | `XSS` `JavaScript` |
| [A Story of DOM XSS](https://medium.com/@mohameddhanish98/a-story-of-dom-xss-852b6ed3bb5f) | Mohamed Dhanish | 2022 | `XSS` `JavaScript` |
| [Microsoft Teams - Cross Site Scripting (XSS) Bypass CSP](https://medium.com/@numanturle/microsoft-teams-stored-xss-bypass-csp-8b4a7f5fccbf) | Numan Turle | 2022 | `XSS` `CSP` |
| [Stored XSS to Account Takeover : Going beyond document.cookie (Dumping IndexedDB)](https://infosecwriteups.com/stored-xss-to-account-takeover-going-beyond-document-cookie-970e42362f43) | SMHTahsin33 | 2022 | `XSS` `Account Takeover` `JavaScript` |
| [\[BugBounty\] XSS with Markdown - Exploit & Fix on OpenSource](https://lethanhphuc-pk.medium.com/bugbounty-xss-with-markdown-exploit-fix-on-opensource-1baecebe9645) | Lê Thành Phúc | 2021 | `XSS` |
| [Account Takeover via XSS in e-signature feature worth 2500$](https://medium.com/@gkhck496/xss-via-account-takeover-in-e-signature-feature-worth-2500-435f3f8325bf) | Gökhan Güzelkokar | 2021 | `XSS` `Account Takeover` |
| [How I Found Multiple XSS in Hidden Legacy Pages](https://marxchryz.medium.com/how-i-found-multiple-xss-in-hidden-legacy-pages-a57a25d8ff1f) | Marx Chryz Del Mundo | 2021 | `XSS` `Recon` |
| [How to Hack Apple ID](https://zemnmez.medium.com/how-to-hack-apple-id-f3cc9b483a41) | Zemnmez | 2021 | `postMessage` `Account Takeover` `Recon` |
| [How to win at CORS](https://jakearchibald.com/2021/cors/) | Jake Archibald | 2021 | `CORS` |
| [SVG based Stored XSS](https://prashantbhatkal2000.medium.com/svg-based-stored-xss-ee6e9b240dee) | Prashant Bhatkal | 2021 | `XSS` `File Upload` |
| [BugBounty \| A Dom Xss](https://jinone.github.io/bugbounty-a-dom-xss/) | Jinone | 2019 | `XSS` `JavaScript` |
| [Сookie-based XSS exploitation \| $2300 Bug Bounty story](https://medium.com/@ISecMax/%D1%81ookie-based-xss-exploitation-2300-bug-bounty-story-9bc532ffa564) | Max | 2019 | `XSS` `Account Takeover` |
| [How I was able to delete 13k+ Microsoft Translator projects](https://haiderm.com/how-i-was-able-to-delete-13k-microsoft-translator-projects/) | Haider Qureshi | 2018 | `CSRF` |
| [Uber Bug Bounty: Turning Self-XSS into Good-XSS](https://whitton.io/articles/uber-turning-self-xss-into-good-xss/) | fin1te | 2016 | `XSS` `OAuth` |
| [Angular + React: Vulnerability Cheatsheet](https://medium.com/shiftleft-blog/angular-react-vulnerability-cheatsheet-a3b36f22a0fd) | Vickie Li |  | `JavaScript` `XSS` `Methodology` |

### Authentication, OAuth and Account Takeover

| Write-up | Author | Year | Tags |
| :--- | :--- | :---: | :--- |
| [Common OAuth Vulnerabilities](https://blog.doyensec.com/2025/01/30/oauth-common-vulnerabilities.html) | Jose Catalan, Szymon Drosdzol | 2025 | `OAuth` |
| [SAML roulette: the hacker always wins](https://portswigger.net/research/saml-roulette-the-hacker-always-wins) | Gareth Heyes | 2025 | `SAML` `Auth Bypass` |
| [SCIM Hunting - Beyond SSO](https://blog.doyensec.com/2025/05/08/scim-hunting.html) | Francesco Lacerenza | 2025 | `Auth Bypass` `Account Takeover` |
| [The Fragile Lock: Novel Bypasses For SAML Authentication](https://portswigger.net/research/the-fragile-lock) | Zakhar Fedotkin | 2025 | `SAML` `Auth Bypass` |
| [Hijacking OAUTH flows via Cookie Tossing](https://labs.snyk.io/resources/hijacking-oauth-flows-via-cookie-tossing/) | Elliot Ward | 2024 | `OAuth` `Account Takeover` |
| [Zoom Session Takeover - Cookie Tossing Payloads, OAuth Dirty Dancing, Browser Permissions Hijacking, and WAF abuse](https://nokline.github.io/bugbounty/2024/06/07/Zoom-ATO.html) | Harel | 2024 | `OAuth` `Account Takeover` |
| [23000$ for Authentication Bypass & File Upload & Arbitrary File Overwrite](https://medium.com/@h4x0r_dz/23000-for-authentication-bypass-file-upload-arbitrary-file-overwrite-2578b730a5f8) | h4x0r_dz | 2022 | `Auth Bypass` `File Upload` |
| [403 Forbidden Bypass Leading to Admin Endpoint Access.](https://medium.com/@1drayc/403-forbidden-bypass-leading-to-admin-endpoint-access-b696a36665ed) | 0xUnkn0wn | 2022 | `Access Control` `Auth Bypass` |
| [Account hijacking using \"dirty dancing\" in sign-in OAuth-flows](https://labs.detectify.com/writeups/account-hijacking-using-dirty-dancing-in-sign-in-oauth-flows/) | Detectify Labs | 2022 | `OAuth` `Account Takeover` |
| [Multiple bugs chained to takeover Facebook Accounts which uses Gmail. (archived)](https://web.archive.org/web/20220523145001/https://ysamm.com/?p=763) | Youssef Sammouda | 2022 | `Account Takeover` `OAuth` `XSS` |
| [\[$5K\] Misconfigured Reset password that leads to Account Takeover (No user Interaction ATO)](https://medium.com/@noob.assassin/5k-misconfigured-reset-password-that-leads-to-account-takeover-no-user-interaction-ato-e6a36b8ef183) | Aditya Sharma | 2021 | `Account Takeover` `Auth Bypass` |
| [Account Takeover + A Bonus Vulnerability](https://medium.com/@kalvik/account-takeover-a-bonus-vulnerability-3c2dc4e607ea) | Vikash Maurya | 2021 | `Account Takeover` `Auth Bypass` |
| [Facebook email disclosure and account takeover](https://medium.com/pentesternepal/facebook-email-disclosure-and-account-takeover-ecdb44ee12e9) | Rikesh Baniya | 2021 | `Account Takeover` `Info Disclosure` |
| [Flickr Account Takeover](https://security.lauritz-holtmann.de/advisories/flickr-account-takeover/) | Lauritz Holtmann | 2021 | `Account Takeover` `OAuth` |
| [How I found the Authentication Bypass bug and Earn $$$$](https://infosecwriteups.com/bypass-authentication-1bfab09332fe) | thanhdat1011 | 2021 | `Auth Bypass` `OAuth` |
| [Creative usernames and Spotify account hijacking](https://engineering.atspotify.com/2013/06/creative-usernames) | Mikael Goldmann | 2013 | `Account Takeover` `Business Logic` |

### Access Control and IDOR

| Write-up | Author | Year | Tags |
| :--- | :--- | :---: | :--- |
| [Hacking Subaru: Tracking and Controlling Cars via the STARLINK Admin Panel](https://samcurry.net/hacking-subaru) | Sam Curry, Shubham Shah | 2025 | `Access Control` `Auth Bypass` |
| [Next.js and the corrupt middleware: the authorizing artifact](https://zhero-web-sec.github.io/research-and-things/nextjs-and-the-corrupt-middleware) | Rachid Allam | 2025 | `Auth Bypass` `Access Control` |
| [1 bug, $50,000+ in bounties, how Zendesk intentionally left a backdoor in hundreds of Fortune 500 companies](https://gist.github.com/hackermondev/68ec8ed145fcee49d2f5e2b9d2cf2e52) | hackermondev | 2024 | `Access Control` `Business Logic` |
| [Hacking Kia: Remotely Controlling Cars With Just a License Plate](https://samcurry.net/hacking-kia) | Sam Curry et al | 2024 | `Access Control` `API` |
| [Splitting the email atom: exploiting parsers to bypass access controls](https://portswigger.net/research/splitting-the-email-atom) | Gareth Heyes | 2024 | `Access Control` |
| [Tampering User Attributes In AWS Cognito User Pools](https://blog.doyensec.com/2023/01/24/tampering-unrestricted-user-attributes-aws-cognito.html) | Francesco Lacerenza, Mohamed Ouad | 2023 | `Access Control` `Cloud` |
| [A Developer’s Nightmare: Story of a simple IDOR and some poor fixes worth $1125](https://medium.com/@720922/a-developers-nightmare-story-of-a-simple-idor-and-some-poor-fixes-worth-1125-5ead70b0a1de) | Marcos IAF | 2022 | `IDOR` `Access Control` |
| [PII Disclosure of Apple Users ($10k)](https://ahmdhalabi.medium.com/pii-disclosure-of-apple-users-10k-d1e3d29bae36) | Ahmad Halabi | 2022 | `IDOR` `Info Disclosure` |
| [Why this SIMPLE mistake earned a $5000 bug bounty from Reddit](https://infosecwriteups.com/why-this-simple-mistake-earned-a-5000-bug-bounty-from-reddit-d906cb46c60e) | Roberto | 2022 | `Access Control` `IDOR` |
| [Fuzzing + IDOR = Admin TakeOver](https://medium.com/@gonzalocarrascosec/fuzzing-idor-admin-takeover-5343bb8f436e) | Gonzalo Carrasco | 2021 | `IDOR` `Recon` |
| [How I accessed the Sensitive document which I had already deleted](https://pawanchhabria.medium.com/how-i-accessed-the-sensitive-document-which-i-had-already-deleted-adbc1e6fbb25) | Pawan Chhabria | 2021 | `Access Control` `Info Disclosure` |
| [How I Get $1350 From IDOR Just Less 1 hours](https://psfauzi.medium.com/how-i-get-1350-from-idor-just-less-1-hours-7496bab1a914) | Fauzi Bariq Mahya | 2021 | `IDOR` |
| [How I Scored 2K Bounty via an IDOR](https://infosecwriteups.com/how-i-scored-2k-bounty-via-an-idor-32eb2fa8aa1e) | Sicksec | 2021 | `IDOR` |

### SSRF

| Write-up | Author | Year | Tags |
| :--- | :--- | :---: | :--- |
| [Avoiding the paradox: A native full-read SSRF and one-shot DoS in SvelteKit](https://zhero-web-sec.github.io/research-and-things/avoiding-the-paradox-a-native-full-read-ssrf-and-oneshot-dos-in-sveltekit) | Rachid Allam | 2025 | `SSRF` `DoS` |
| [Novel SSRF Technique Involving HTTP Redirect Loops](https://www.slcyber.io/research/novel-ssrf-technique-involving-http-redirect-loops) | Shubham Shah | 2025 | `SSRF` |
| [Introducing the URL validation bypass cheat sheet](https://portswigger.net/research/introducing-the-url-validation-bypass-cheat-sheet) | Zakhar Fedotkin | 2024 | `SSRF` |
| [SSRF Cross Protocol Redirect Bypass](https://blog.doyensec.com/2023/03/16/ssrf-remediation-bypass.html) | Szymon Drosdzol | 2023 | `SSRF` |
| [Hacking Google Drive Integrations](https://github.com/httpvoid/writeups/blob/main/Hacking-Google-Drive-Integrations.md) | httpvoid | 2022 | `SSRF` `OAuth` `Cloud` |
| [I have 1% chance to hack this company](https://infosecwriteups.com/i-have-1-chance-to-hack-this-company-1044879f41a9) | Alaa Abdulridha | 2022 | `SSRF` `Recon` |
| [Blind SSRF in URL Validator](https://yasshk.medium.com/blind-ssrf-in-url-validator-93cbe7521c68) | Yash Kandekar | 2021 | `SSRF` |
| [Cross Site Port Attack - A Stranger’s Call](https://shahjerry33.medium.com/cross-site-port-attack-a-strangers-call-c2467f93792f) | Jerry Shah (Jerry) | 2021 | `SSRF` `Recon` |
| [On SSRF (Server Side Request Forgery) or Simple Stuff Rodolfo Found - Part I](https://rodoassis.medium.com/on-ssrf-server-side-request-forgery-or-simple-stuff-rodolfo-found-part-i-4edf7ee75389) | Rodolfo Assis (Brute) | 2021 | `SSRF` |
| [SSRF External Service Interaction for Find Real IP CloudFlare and Leads to SQL Injection](https://caesarevan23.medium.com/ssrf-external-service-interaction-for-find-real-ip-cloudflare-and-leads-to-sql-injection-c22c02243299) | Caesar Evan Santoso | 2021 | `SSRF` `SQL Injection` `Recon` |
| [SSRF in PDF export with PhantomJs (archived)](https://web.archive.org/web/20220808111757/https://xhzeem.me/posts/SSRF-in-PDF-export-with-PhantomJs/read/) | xhzeem |  | `SSRF` `XSS` |

### Injection and RCE

| Write-up | Author | Year | Tags |
| :--- | :--- | :---: | :--- |
| [How I Found a $90,000 Remote Code Execution Vulnerability in Google](https://simonkoeck.com/writeups/google-devsite-flask-session-pickle-rce) | Simon Koeck | 2026 | `RCE` `Deserialization` |
| [Impossible XXE in PHP](https://ptswarm.com/blog/impossible-xxe-in-php/) | Aleksandr Zhurnakov | 2025 | `XXE` |
| [Novel SQL Injection in PDO Prepared Statements](https://www.slcyber.io/research/a-novel-technique-for-sql-injection-in-pdos-prepared-statements) | Adam Kues | 2025 | `SQL Injection` |
| [SOAPwn: Pwning .NET Framework Applications Through HTTP Client Proxies And WSDL](https://labs.watchtowr.com/soapwn-pwning-net-framework-applications-through-http-client-proxies-and-wsdl/) | Piotr Bazydlo | 2025 | `RCE` `Deserialization` |
| [Confusion Attacks: Exploiting Hidden Semantic Ambiguity in Apache HTTP Server!](https://blog.orange.tw/posts/2024-08-confusion-attacks-en/) | Orange Tsai | 2024 | `RCE` `Access Control` |
| [CVE-2024-4577 - Yet Another PHP RCE: Make PHP-CGI Argument Injection Great Again!](https://blog.orange.tw/posts/2024-06-cve-2024-4577-yet-another-php-rce/) | Orange Tsai | 2024 | `RCE` |
| [Iconv, set the charset to RCE: Exploiting the glibc to hack the PHP engine (part 3)](https://blog.lexfo.fr/iconv-cve-2024-2961-p3.html) | Charles Fol | 2024 | `RCE` `Path Traversal` |
| [World of SELECT-only PostgreSQL Injections](https://phrack.org/issues/71/world-of-select-only-postgresql-injections_md) | Maksym Vatsyk | 2024 | `SQL Injection` |
| [Server-side prototype pollution: Black-box detection without the DoS](https://portswigger.net/research/server-side-prototype-pollution) | Gareth Heyes | 2023 | `Prototype Pollution` |
| [Blind XXE Leads to Internal Port Scanning Through SSRF (archived)](https://web.archive.org/web/20220121175055/https://coffeejunkie.me/Blind-XXE-Port-Scanning/) | Sam Paredes (Caffeine) | 2021 | `XXE` `SSRF` |
| [Finding 0day to hack Apple](https://github.com/httpvoid/writeups/blob/main/Apple-RCE.md) | httpvoid | 2021 | `RCE` `File Upload` `Recon` |
| [How I Found Sql Injection on 8x8 , Cengage,Comodo,Automattic,20 company](https://ahmadaabdulla.medium.com/how-i-found-sql-injection-on-8x8-cengage-comodo-automattic-20-company-c296d1a09f63) | Ahmad A Abdulla | 2021 | `SQL Injection` `Recon` |
| [XXE in Public Transport Ticketing Mobile APP](https://infosecwriteups.com/xxe-in-public-transport-ticketing-mobile-app-81ae245c01a1) | Nikhil (niks) | 2021 | `XXE` `Mobile` |
| [Hacking Starbucks and Accessing Nearly 100 Million Customer Records](https://samcurry.net/hacking-starbucks) | Sam Curry | 2020 | `Path Traversal` `API` `Info Disclosure` |
| [From Path Traversal to Source Code in Asp.NET MVC Applications](https://blog.mindedsecurity.com/2018/10/from-path-traversal-to-source-code-in.html) | Minded Security | 2018 | `Path Traversal` `Info Disclosure` |

### Request Smuggling and Web Cache

| Write-up | Author | Year | Tags |
| :--- | :--- | :---: | :--- |
| [Funky chunks: abusing ambiguous chunk line terminators for request smuggling](https://w4ke.info/2025/06/18/funky-chunks.html) | Jeppe Bonde Weikop | 2025 | `Request Smuggling` |
| [HTTP/1.1 must die: the desync endgame](https://portswigger.net/research/http1-must-die) | James Kettle | 2025 | `Request Smuggling` |
| [Next.js, cache, and chains: the stale elixir](https://zhero-web-sec.github.io/research-and-things/nextjs-cache-and-chains-the-stale-elixir) | Rachid Allam | 2025 | `Cache Poisoning` `XSS` |
| [ChatGPT Account Takeover - Wildcard Web Cache Deception](https://nokline.github.io/bugbounty/2024/02/04/ChatGPT-ATO.html) | Harel | 2024 | `Account Takeover` `Cache Deception` |
| [Gotta cache 'em all: bending the rules of web cache exploitation](https://portswigger.net/research/gotta-cache-em-all) | Martin Doyhenard | 2024 | `Cache Poisoning` `Cache Deception` |
| [Next.js and cache poisoning: a quest for the black hole](https://zhero-web-sec.github.io/research-and-things/nextjs-and-cache-poisoning-a-quest-for-the-black-hole) | Rachid Allam | 2024 | `Cache Poisoning` |
| [Unveiling TE.0 HTTP Request Smuggling: Discovering a Critical Vulnerability in Thousands of Google Cloud Websites](https://www.bugcrowd.com/blog/unveiling-te-0-http-request-smuggling-discovering-a-critical-vulnerability-in-thousands-of-google-cloud-websites/) | Paolo Arnolfo, Guillermo Gregorio | 2024 | `Request Smuggling` |
| [How to turn security research into profit: a CL.0 case study](https://portswigger.net/research/how-to-turn-security-research-into-profit) | James Kettle | 2022 | `Request Smuggling` `Methodology` |
| [NahamCon - Trash the Cache Write-up (Web 1000)](https://buer.haus/2020/06/14/nahamcon-trash-the-cache-write-up-web-1000/) | ziot | 2020 | `Cache Poisoning` `Methodology` |

### Business Logic and Race Conditions

| Write-up | Author | Year | Tags |
| :--- | :--- | :---: | :--- |
| [Eclipse on Next.js: Conditioned exploitation of an intended race-condition](https://zhero-web-sec.github.io/research-and-things/eclipse-on-nextjs-conditioned-exploitation-of-an-intended-race-condition) | Rachid Allam | 2025 | `Race Condition` |
| [A Race to the Bottom - Database Transactions Undermining Your AppSec](https://blog.doyensec.com/2024/07/11/database-race-conditions.html) | Viktor Chuchurski | 2024 | `Race Condition` `Business Logic` |
| [Beyond the Limit: Expanding single-packet race condition with a first sequence sync for breaking the 65,535 byte limit](https://flatt.tech/research/posts/beyond-the-limit-expanding-single-packet-race-condition-with-first-sequence-sync/) | RyotaK | 2024 | `Race Condition` |
| [Smashing the state machine: the true potential of web race conditions](https://portswigger.net/research/smashing-the-state-machine) | James Kettle | 2023 | `Race Condition` |
| [The single-packet attack: making remote race-conditions 'local'](https://portswigger.net/research/the-single-packet-attack-making-remote-race-conditions-local) | James Kettle | 2023 | `Race Condition` |
| [Design Flaw - A Tale of Permanent DOS](https://akashhamal0x01.medium.com/design-flaw-a-tale-of-permanent-dos-a9ef05181083) | Akash Hamal | 2022 | `Business Logic` `DoS` |
| [If It’s a Feature!!! Let’s Abuse It for $750](https://medium.com/@shakti.gtp/if-its-a-feature-let-s-abuse-it-for-750-19cfb9848d4b) | shakti mohanty | 2022 | `Business Logic` |
| [Mail Server Misconfiguration leads to sending a fax from anyone's account on HelloFax (Dropbox BBP)](https://infosecwriteups.com/mail-server-misconfiguration-leads-to-sending-a-fax-from-anyones-account-on-hellofax-dropbox-bbp-aab3d97ab4e7) | Sayaan Alam | 2022 | `Business Logic` `Account Takeover` |
| [How I got your phone number through Facebook](https://medium.com/intigriti/how-i-got-your-phone-number-through-facebook-223b769cccf1) | Inti De Ceukelaire | 2017 | `Business Logic` `Info Disclosure` `Account Takeover` |

### Cloud and Infrastructure

| Write-up | Author | Year | Tags |
| :--- | :--- | :---: | :--- |
| [CVE-2025-1974: The IngressNightmare in Kubernetes](https://www.wiz.io/blog/ingress-nginx-kubernetes-vulnerabilities) | Nir Ohfeld et al | 2025 | `Cloud` `RCE` |
| [ArtiPACKED: Hacking Giants Through a Race Condition in GitHub Actions Artifacts](https://unit42.paloaltonetworks.com/github-repo-artifacts-leak-tokens/) | Yaron Avital | 2024 | `Cloud` `Race Condition` |
| [GitHub Actions exploitation: untrusted input](https://www.synacktiv.com/en/publications/github-actions-exploitation-untrusted-input) | Hugo Vincent | 2024 | `Cloud` `RCE` |
| [So I became a node: exploiting bootstrap tokens in Azure Kubernetes](https://www.synacktiv.com/en/publications/so-i-became-a-node-exploiting-bootstrap-tokens-in-azure-kubernetes-service) | Paul Barbé, Kévin Schouteeten | 2024 | `Cloud` |
| [AWS CodeBuild + S3 == Privilege Escalation](https://www.shielder.com/blog/2023/07/aws-codebuild--s3-privilege-escalation/) | Shielder | 2023 | `Cloud` |
| [BingBang: AAD misconfiguration led to Bing.com results manipulation and account takeover](https://www.wiz.io/blog/azure-active-directory-bing-misconfiguration) | Hillai Ben-Sasson | 2023 | `Cloud` `Account Takeover` |
| [Messing Around With AWS Batch For Privilege Escalations](https://blog.doyensec.com/2023/06/13/messing-around-with-aws-batch-for-privilege-escalations.html) | Francesco Lacerenza, Mohamed Ouad | 2023 | `Cloud` |
| [Exploiting S3 bucket with path folder to Access PII info of A BANK](https://notifybugme.medium.com/exploiting-s3-bucket-with-path-folder-to-access-pii-info-of-a-bank-91d8563cb45) | Santosh Kumar Sha (@killmongar1996) | 2021 | `Cloud` `Info Disclosure` `Recon` |

### Methodology and Career

| Write-up | Author | Year | Tags |
| :--- | :--- | :---: | :--- |
| [Bug bounty, feedback, strategy and alchemy](https://zhero-web-sec.github.io/thoughts/bugbounty-feedback-strategy-and-alchemy) | Rachid Allam | 2025 | `Methodology` `Career` |
| [The Art of PHP - My CTF Journey and Untold Stories!](https://blog.orange.tw/posts/2025-08-the-art-of-php-en/) | Orange Tsai | 2025 | `Methodology` `Career` |
| [How I choose a security research topic](https://portswigger.net/research/how-i-choose-a-security-research-topic) | James Kettle | 2023 | `Methodology` `Career` |
| [The 160 Hours Bug Bounty Hunting Challenge - Bug Hacking (archived)](https://web.archive.org/web/20220820/https://medium.com/@giedrius.saulenas/the-160-hours-bug-bounty-hunting-challenge-bug-hacking-48c2550461b7) | Giedrius Saulenas | 2022 | `Methodology` `Career` |

## Videos and Talks

Grouped by topic, newest first within each topic.

| Video | Speaker | Event | Year | Tags |
| :--- | :--- | :--- | :---: | :--- |
| [Listen to the Whispers: Web Timing Attacks that Actually Work](https://www.youtube.com/watch?v=LDy7-xBvsfo) | James Kettle | Black Hat USA 2024 | 2025 | `Recon` `Info Disclosure` |
| [How to Directory Brute Force Properly](https://www.youtube.com/watch?v=Eai_ZXXqafw) | NahamSec | NahamSec (channel) | 2023 | `Recon` |
| [How to Find More Subdomains (Using Permutations)!](https://www.youtube.com/watch?v=NuhiWBGo684) | NahamSec | NahamSec (channel) | 2023 | `Recon` |
| [Is Subdomain Bruteforcing Worth It?!](https://www.youtube.com/watch?v=4d8uSwODcRY) | NahamSec | NahamSec (channel) | 2023 | `Recon` |
| [What Should You Do After Recon?!](https://www.youtube.com/watch?v=A6zQV9e2S1M) | NahamSec | NahamSec (channel) | 2023 | `Methodology` `Recon` |
| [#NahamCon2022 - @codingo: Recon Fundamentals by Example](https://www.youtube.com/watch?v=WU1sg9aih5k) | codingo | NahamCon 2022 | 2022 | `Recon` |
| [#NahamCon2022 - Jason Haddix (@jhaddix): The Bug Hunter’s Methodology: Application Analysis v1](https://www.youtube.com/watch?v=HmDY7w8AbR4) | Jason Haddix | NahamCon 2022 | 2022 | `Methodology` `Recon` |
| [\[2\] OrwaGodFather Methodology Deep Recon & Shodan](https://www.youtube.com/watch?v=YoXM4m1VEM0) | orwa atyat | orwa atyat (channel) | 2022 | `Recon` |
| [\[3\] OrwaGodFather Methodology Deep Recon & GitHub](https://www.youtube.com/watch?v=L0-aa60CZuI) | orwa atyat | orwa atyat (channel) | 2022 | `Recon` `Info Disclosure` |
| [NahamCon2021 - Hacking IIS - @infosec_au](https://www.youtube.com/watch?v=cqM-MdPkaWo) | @infosec_au | NahamCon 2021 | 2021 | `Recon` `Info Disclosure` |
| [Ben Sadeghipour - It’s the Little Things - BSides Portland 2018](https://www.youtube.com/watch?v=YT5Zl2jW3wg) | Ben Sadeghipour | BSides Portland 2018 | 2019 | `Methodology` `Recon` |
| [Live Hacker Mentoring: Lets be a dork and read .js (javascript) files with zseano.](https://www.youtube.com/watch?v=0jM8dDVifaI) | zseano | zseano (channel) | 2019 | `JavaScript` `Recon` |
| [Cookie Chaos: Exploiting Parser Discrepancies - Zack](https://www.youtube.com/watch?v=wxu1axAdPhw) | Zack | SteelCon 2025 | 2025 | `Methodology` |
| [DEF CON 33 - AutoDetection & Exploitation of DOM Clobbering Vuln at Scale - Zhengyu Liu, Jianjia Yu](https://www.youtube.com/watch?v=JL2PT1Dac3g) | Zhengyu Liu, Jianjia Yu | DEF CON 33 | 2025 | `XSS` `JavaScript` |
| [DEF CON 33 - Escaping the Privacy Sandbox with Client Side Deanonymization Attacks - Eugene Lim](https://www.youtube.com/watch?v=cFFhHXPsilw) | Eugene Lim | DEF CON 33 | 2025 | `JavaScript` `Info Disclosure` |
| [Cookie Crumbles: Unveiling Web Session Integrity Vulnerabilities](https://www.youtube.com/watch?v=F_wAzF4a7Xg) | Marco Squarcina, Pedro Adão | Black Hat USA 2023 | 2024 | `CSRF` `Account Takeover` |
| [DOM Invader: Prototype Pollution](https://www.youtube.com/watch?v=GeqVMOUugqY) | PortSwigger | PortSwigger (channel) | 2022 | `Prototype Pollution` `XSS` `JavaScript` |
| [MetaMask - stealing ETH by exploiting clickjacking - $120,000 bug bounty](https://www.youtube.com/watch?v=HnI0w156rtw) | Bug Bounty Reports Explained | Bug Bounty Reports Explained | 2022 | `Clickjacking` |
| [Black Hat USA 2025 \| Abusing Entra OAuth for Fun and Access to Internal Microsoft Applications](https://www.youtube.com/watch?v=sWV_3k-_S7Y) | Vaisha Bernard | Black Hat USA 2025 | 2026 | `OAuth` `Cloud` |
| [DEF CON 33 - Passkeys Pwned:Turning WebAuthn Against Itself - S Pratap Singh, J Lin, D Seetoh](https://www.youtube.com/watch?v=GG4gAhbhPH8) | S Pratap Singh, J Lin, D Seetoh | DEF CON 33 | 2025 | `Auth Bypass` `Account Takeover` |
| [BingBang: Hacking Bing.com (and much more) with Azure Active Directory](https://www.youtube.com/watch?v=l4hA2eZuMF8) | Hillai Ben-Sasson | Black Hat USA 2023 | 2024 | `OAuth` `Auth Bypass` `Cloud` |
| [DEF CON 32 - OH MY DC Abusing OIDC all the way to your cloud - Aviad Hahami](https://www.youtube.com/watch?v=asd33hSRJKU) | Aviad Hahami | DEF CON 32 | 2024 | `OAuth` `Cloud` |
| [Three New Attacks Against JSON Web Tokens](https://www.youtube.com/watch?v=mJ6BQ5eFkG4) | Tom Tervoort | Black Hat USA 2023 | 2023 | `JWT` `Auth Bypass` |
| [DEF CON 33 - Examining Access Control Vulnerabilities in GraphQL: A Feeld Case Study - Bogdan Tiron](https://www.youtube.com/watch?v=mPo-an8BUXc) | Bogdan Tiron | DEF CON 33 | 2025 | `GraphQL` `Access Control` `IDOR` |
| [Splitting the Email Atom: Exploiting Parsers to Bypass Access Controls](https://www.youtube.com/watch?v=Uky45wwqsO4) | Gareth Heyes | Black Hat USA 2024 | 2025 | `Auth Bypass` `Access Control` |
| [DEF CON 32 - Hacking Millions of Modems and Investigating Who Hacked My Modem - Sam Curry](https://www.youtube.com/watch?v=MmpkfM8I33Q) | Sam Curry | DEF CON 32 | 2024 | `API` `Access Control` |
| [DEF CON 34 - Main - No Socket, No Privs, No Problem Weaponizing OCI Registries - D Rochester,N Gould](https://www.youtube.com/watch?v=SpXkSIknu6g) | David Rochester, N Gould | DEF CON 34 | 2026 | `SSRF` `Cloud` |
| [Reacting to myself finding an SSRF vulnerability in Google Cloud](https://www.youtube.com/watch?v=UyemBjyQ4qA) | David Schütz | David Schütz (channel) | 2021 | `SSRF` `Cloud` |
| [Black Hat USA 2025 \| Lost in Translation: Exploiting Unicode Normalization](https://www.youtube.com/watch?v=ETB2w-f3pM4) | Ryan Barnett, Isabella Barnett | Black Hat USA 2025 | 2026 | `XSS` `RCE` |
| [Confusion Attacks: Exploiting Hidden Semantic Ambiguity in Apache HTTP Server!](https://www.youtube.com/watch?v=euO9WbYHm0s) | Orange Tsai | Black Hat USA 2024 | 2025 | `RCE` `SSRF` `Path Traversal` |
| [OffensiveCon25 - Joernchen - Parser Differentials: When Interpretation Becomes a Vulnerability](https://www.youtube.com/watch?v=Dq_KVLXzxH8) | joernchen | OffensiveCon 2025 | 2025 | `Methodology` |
| [DEF CON 32 - Exploiting the Unexploitable Insights from the Kibana Bug Bounty - Mikhail Shcherbakov](https://www.youtube.com/watch?v=H-bhmSwnRdY) | Mikhail Shcherbakov | DEF CON 32 | 2024 | `Prototype Pollution` `RCE` |
| [DEF CON 32 - Iconv, set the charset to RCE exploiting glibc to hack the PHP engine - Charles Fox](https://www.youtube.com/watch?v=11Yv2Ru7gF8) | Charles Fol | DEF CON 32 | 2024 | `RCE` |
| [DEF CON 32 - SQL Injection Isn't Dead Smuggling Queries at the Protocol Level - Paul Gerste](https://www.youtube.com/watch?v=Tfg1B8u1yvE) | Paul Gerste | DEF CON 32 | 2024 | `SQL Injection` |
| [DEF CON 31 - Prototype Pollution Leads to Remote Code Execution in NodeJS - Shcherbakov, Balliu](https://www.youtube.com/watch?v=gCVTbfDecwI) | Mikhail Shcherbakov, Musard Balliu | DEF CON 31 | 2023 | `Prototype Pollution` `RCE` |
| [\[4\] OrwaGodFather Methodology SQL Injection & Tools & Tips](https://www.youtube.com/watch?v=_aST_z_qTYE) | orwa atyat | orwa atyat (channel) | 2022 | `SQL Injection` |
| [$4,000 Starbucks secondary context path traversal - Hackerone](https://www.youtube.com/watch?v=sjvW79tjWoM) | Bug Bounty Reports Explained | Bug Bounty Reports Explained | 2020 | `Path Traversal` |
| [Black Hat USA 2025 \| HTTP/1.1 Must Die! The Desync Endgame](https://www.youtube.com/watch?v=FJbuAyxTTWc) | James Kettle | Black Hat USA 2025 | 2026 | `Request Smuggling` |
| [DEF CON 34 - Main - CRLF Powered Desync Attacks Beheading HTTP streams - Thomas Stacey, Tobia Righi](https://www.youtube.com/watch?v=PVOmWVF2YFQ) | Thomas Stacey, Tobia Righi | DEF CON 34 | 2026 | `Request Smuggling` |
| [Gotta Cache Em All: Bending the Rules of Web Cache Exploitation](https://www.youtube.com/watch?v=9gvxEhugnVM) | Martin Doyhenard | Black Hat USA 2024 | 2025 | `Cache Deception` `Cache Poisoning` |
| [Client-side desync vulnerabilities - a breakthrough in request smuggling techniques](https://www.youtube.com/watch?v=KN8WF1q04no) | Bug Bounty Reports Explained | Bug Bounty Reports Explained | 2022 | `Request Smuggling` |
| [DEF CON 29 - James Kettle - HTTP2: The Sequel is Always Worse](https://www.youtube.com/watch?v=rHxVVeM9R-M) | James Kettle | DEF CON 29 | 2021 | `Request Smuggling` |
| [Practical Attacks Using HTTP Request Smuggling by @defparam #NahamCon2020](https://www.youtube.com/watch?v=3tpnuzFLU8g) | defparam | NahamCon 2020 | 2020 | `Request Smuggling` |
| [HTTP Desync Attacks: Smashing Into The Cell Next Door - James Kettle](https://www.youtube.com/watch?v=upEMlJeU_Ik) | James Kettle | OWASP Foundation (channel) | 2019 | `Request Smuggling` |
| [Smashing the State Machine: The True Potential of Web Race Conditions](https://www.youtube.com/watch?v=VzqG_-a8_Jo) | James Kettle | Black Hat USA 2023 | 2024 | `Race Condition` `Business Logic` |
| [The GCP Jenga Tower: Hacking Millions of Google's Servers With a Single Package (and more)](https://www.youtube.com/watch?v=nZWpDeY9p6g) | Liv Matan | Black Hat USA 2024 | 2025 | `Cloud` `RCE` |
| [DEF CON 32 - Grand Theft Actions Abusing Self Hosted GitHub Runners - Adnan Khan, John Stawinski](https://www.youtube.com/watch?v=5P7KatZBr_I) | Adnan Khan, John Stawinski | DEF CON 32 | 2024 | `Cloud` `RCE` |
| [#NahamCon2024: Modern WAF Bypass Techniques on Large Attack Surfaces](https://www.youtube.com/watch?v=0OMmWtU2Y_g) | NahamSec | NahamCon 2024 | 2024 | `Methodology` |
| [DEF CON 32 - The Darkest Side of Bug Bounty - Jason Haddix](https://www.youtube.com/watch?v=6SNy0u6pYOc) | Jason Haddix | DEF CON 32 | 2024 | `Career` `Methodology` |
| [White Box Formulas - Vulnerable Coding Patterns (Ep. 54)](https://www.youtube.com/watch?v=4A13Mwjf_Jg) | Critical Thinking - Bug Bounty Podcast | Critical Thinking - Bug Bounty Podcast | 2024 | `Methodology` |
| [How much money I made in my 1st year of bug bounty? Bounty vlog #4](https://www.youtube.com/watch?v=q9rX5ty3fWI) | Bug Bounty Reports Explained | Bug Bounty Reports Explained | 2022 | `Career` |
| [Keynote Day 2 \| Hunting Evasive Vulnerabilities: Finding Flaws That Others Miss by James Kettle](https://www.youtube.com/watch?v=skbKjO8ahCI) | James Kettle | Nullcon | 2022 | `Methodology` `Request Smuggling` |
| [DON'T BUY MY HOW TO GET STARTED IN BUG BOUNTY COURSE! - Do these 500+ FREE exercises](https://www.youtube.com/watch?v=SBCpfYFs610) | STÖK | STÖK (channel) | 2021 | `Career` |
| [NahamCon2021 - Better Report Writing for Faster Triage Times - @FarahHawa](https://www.youtube.com/watch?v=5e_TpP6FKvU) | Farah Hawa | NahamCon 2021 | 2021 | `Methodology` |
| [How to Crush Bug Bounties in the first 12 Months](https://www.youtube.com/watch?v=AbebbJ3cRLI) | Bugcrowd | Bugcrowd (channel) | 2020 | `Career` `Methodology` |
| [How to duplicate less with Bug Bounties](https://www.youtube.com/watch?v=UovnWjksp74) | codingo | codingo (channel) | 2020 | `Methodology` |
| [Eliminating False Assumptions in Bug Bounties - Frans Rosén @fransrosen](https://www.youtube.com/watch?v=ZV28JVK7afE) | Frans Rosén | OWASP Stockholm | 2018 | `Methodology` |
| [How to Differentiate Yourself as a Bug Bounty Hunter - Mathias Karlsson @avlidienbrunn](https://www.youtube.com/watch?v=WTH6f0R7uzo) | Mathias Karlsson | OWASP Stockholm | 2018 | `Career` `Methodology` |

## Practice Labs

| Name | Description |
| :--- | :--- |
| [DVWA](https://github.com/digininja/DVWA) | Damn Vulnerable Web Application for practicing common web attacks locally |
| [Hacker101 CTF](https://ctf.hacker101.com/) | Free HackerOne capture the flag levels built around real web bug classes |
| [HTB Academy](https://academy.hackthebox.com/) | Hack The Box guided courses with hands-on modules and practice targets |
| [OWASP Juice Shop](https://owasp.org/projects/juice-shop) | Deliberately insecure web app covering the OWASP Top 10 for practice |
| [OWASP WebGoat](https://owasp.org/projects/webgoat) | Deliberately insecure application that teaches web vulnerabilities through guided lessons |
| [PentesterLab](https://pentesterlab.com/) | Hands-on web hacking and code review exercises with guided learning paths |
| [TryHackMe](https://tryhackme.com/) | Browser-based guided rooms and learning paths for beginners through advanced hackers |
| [Web Security Academy](https://portswigger.net/web-security) | Free PortSwigger training with interactive labs for every major web vulnerability class |

## Blogs to Follow

### Research teams and companies

- [Detectify Labs](https://labs.detectify.com)
- [Doyensec](https://blog.doyensec.com)
- [Google Project Zero](https://projectzero.google)
- [Lexfo (Ambionics)](https://blog.lexfo.fr)
- [On Web-Security and -Insecurity (RUB research group)](https://web-in-security.blogspot.com)
- [ProjectDiscovery](https://projectdiscovery.io/blog)
- [PT SWARM (Positive Technologies)](https://ptswarm.com/blog)
- [Searchlight Cyber Research (Assetnote)](https://www.slcyber.io/research)
- [Shielder](https://www.shielder.com/blog)
- [Sonar (SonarSource) blog](https://www.sonarsource.com/blog)
- [Synacktiv](https://www.synacktiv.com/en/publications)
- [watchTowr Labs](https://labs.watchtowr.com)

### Platforms and publications

- [BugBountyHunting.com](https://www.bugbountyhunting.com)
- [Critical Thinking Bug Bounty Podcast (HackerNotes)](https://blog.criticalthinkingpodcast.io)
- [InfoSec Write-ups](https://infosecwriteups.com)
- [Intigriti Blog](https://blog.intigriti.com)
- [Keiko Bug Bounty Self-Hosted Program](https://github.com/keiko-research/Bug-Bounty-SelfHosted-Program) - Self-hosted programs with reward tables, each verified on its official page.
- [PortSwigger Research](https://portswigger.net/research)
- [YesWeHack Blog](https://www.yeswehack.com/blog)

### Independent researchers


- [0xacb](https://0xacb.com)
- [Adham Sayed (doosec101)](https://medium.com/@adhaamsayed3)
- [Ahmad A Abdulla](https://medium.com/@ahmadaabdulla)
- [Ahmad Halabi](https://medium.com/@ahmdhalabi)
- [Aidil Arief](https://medium.com/@aidilarf)
- [Alex Chapman](https://ajxchapman.github.io)
- [amnotacat](https://medium.com/@amnotacat)
- [Arif-ITSEC111](https://medium.com/@ariffadhlullah2310)
- [Armand Jasharaj](https://medium.com/@armandjasharaj)
- [Arne Swinnen](https://www.arneswinnen.net)
- [baluz](https://medium.com/@balook)
- [bombon](https://medium.com/@bxmbn)
- [brutecat](https://brutecat.com)
- [bugs.exposed](https://bugs.exposed)
- [Ch0pin (valsamaras)](https://medium.com/@valsamaras)
- [Clark Voss](https://medium.com/@clarkvoss)
- [dark-haxor](https://medium.com/@aakashadhikari786)
- [David Schutz (xdavidhu)](https://bugs.xdavidhu.me)
- [deesee](https://blog.deesee.xyz)
- [Dheeraj Madhukar](https://medium.com/@dheerajkmadhukar)
- [Embrace The Red (Johann Rehberger)](https://embracethered.com/blog)
- [h4x0r_dz](https://medium.com/@h4x0r_dz)
- [Hamzadzworm](https://medium.com/@hamzadzworm)
- [Harrmahar](https://medium.com/@harrmahar)
- [honoki](https://honoki.net)
- [Hossam Ahmed](https://medium.com/@iknowhatodo)
- [Huli](https://blog.huli.tw/en)
- [Imre Rad](https://medium.com/@irsl)
- [itm4n](https://itm4n.github.io)
- [James Kettle (PortSwigger Research)](https://jameskettle.com)
- [Jayateertha Guruprasad](https://medium.com/@jayateerthag)
- [Jonathan Bouman](https://medium.com/@jonathanbouman)
- [Jorian Woltjer](https://jorianwoltjer.com/blog)
- [Kamil Vavra (vavkamil)](https://vavkamil.cz)
- [Klikki](https://klikki.fi)
- [kntjrld](https://medium.com/@Kntjrld)
- [Lyubomir Tsirkov](https://medium.com/@ltsirkov)
- [Marx Chryz Del Mundo](https://medium.com/@marxchryz)
- [mizu](https://mizu.re/posts)
- [Mohsin khan](https://medium.com/@mokhansec)
- [Nassim Chami](https://medium.com/@nassimchami)
- [Naveen kumawat](https://medium.com/@nvk0x)
- [ndevtk](https://ndevtk.github.io/writeups)
- [Orange Tsai](https://blog.orange.tw)
- [Ozgur Alp](https://medium.com/@ozguralp)
- [ParagBagul](https://medium.com/@Parag_Bagul)
- [Ph.Hitachi](https://medium.com/@ph-hitachi)
- [Philippe Delteil](https://medium.com/@pdelteil)
- [Philippe Harewood](https://philippeharewood.com)
- [Pratik Dabhi](https://medium.com/@impratikdabhi)
- [regilero (RBleug)](https://regilero.github.io)
- [Ronak Patel](https://medium.com/@ronak-9889)
- [Ronnie Joseph](https://medium.com/@circleninja)
- [Sahil Mehra](https://medium.com/@nullr3x)
- [Sam Curry](https://samcurry.net)
- [samczsun](https://samczsun.com)
- [shesha sai_c](https://medium.com/@Sheshasai)
- [shubs](https://shubs.io)
- [Simon Koeck](https://simonkoeck.com)
- [SirLeeroyJenkins](https://medium.com/@sirleeroyjenkins)
- [Slonser](https://blog.slonser.info)
- [Spaceraccoon](https://spaceraccoon.dev)
- [Sushant Kamble](https://medium.com/@sushant-kamble)
- [Syd Ricafort (0cod3)](https://medium.com/@zerocode-ph)
- [th3.d1p4k](https://medium.com/@dewangpanchal98)
- [The XSS Rat](https://medium.com/@thexssrat)
- [the_unlucky_guy](https://medium.com/@vijetareigns)
- [V3D](https://medium.com/@v3d)
- [Veshraj Ghimire](https://medium.com/@veshraj)
- [Vikas Anand](https://medium.com/@kingcoolvikas)
- [Yaseen Zubair](https://medium.com/@yaseenzubair)
- [Youssef Sammouda (sam0)](https://ysamm.com)
- [ZephrSec (Andy Gill)](https://blog.zsec.uk)
- [zhero](https://zhero-web-sec.github.io)
- [ziot (buer.haus)](https://buer.haus)

## Newsletters

| Name | Description |
| :--- | :--- |
| [Disclosed](https://getdisclosed.com/) | Weekly curated bug bounty news and program updates |
| [Intigriti Bug Bytes](https://www.intigriti.com/researchers/blog/bug-bytes) | Monthly bug bounty roundup of write-ups, tools and tips |
| [tl;dr sec](https://tldrsec.com/) | Weekly security newsletter on AppSec, cloud and research links |

## Podcasts

| Name | Description |
| :--- | :--- |
| [Absolute AppSec](https://absoluteappsec.com/) | Application security podcast with practitioner interviews and news |
| [Critical Thinking - Bug Bounty Podcast](https://www.criticalthinkingpodcast.io/) | Weekly bug bounty show on hacker techniques and new research |
| [Darknet Diaries](https://darknetdiaries.com/) | Storytelling podcast about hackers, breaches and cybercrime |
| [The Application Security Podcast](https://appsecpodcast.com/) | Interviews on AppSec practice, tooling and secure development |

## Medium Tags to Follow

[api-security](https://medium.com/tag/api-security) · [application-security](https://medium.com/tag/application-security) · [bug-bounty](https://medium.com/tag/bug-bounty) · [bug-bounty-tips](https://medium.com/tag/bug-bounty-tips) · [bug-bounty-writeup](https://medium.com/tag/bug-bounty-writeup) · [bug-hunter](https://medium.com/tag/bug-hunter) · [ctf](https://medium.com/tag/ctf) · [cybersecurity](https://medium.com/tag/cybersecurity) · [ethical-hacking](https://medium.com/tag/ethical-hacking) · [hacking](https://medium.com/tag/hacking) · [hackthebox-writeup](https://medium.com/tag/hackthebox-writeup) · [info-sec-writeups](https://medium.com/tag/info-sec-writeups) · [infosec](https://medium.com/tag/infosec) · [penetration-testing](https://medium.com/tag/penetration-testing) · [rce](https://medium.com/tag/rce) · [recon](https://medium.com/tag/recon) · [sql-injection](https://medium.com/tag/sql-injection) · [ssrf](https://medium.com/tag/ssrf) · [tryhackme](https://medium.com/tag/tryhackme) · [vulnhub](https://medium.com/tag/vulnhub) · [writeup](https://medium.com/tag/writeup) · [xss](https://medium.com/tag/xss)

## People to Follow

### X (Twitter)

#### Researchers

| Account | Name |
| :--- | :--- |
| [@0dayCTF](https://x.com/0dayCTF) | Ryan M. Montgomery |
| [@0nlymohammed](https://x.com/0nlymohammed) | Mohammed Amer |
| [@0x0luke](https://x.com/0x0luke) | L |
| [@0xacb](https://x.com/0xacb) | André Baptista |
| [@0xd0m7](https://x.com/0xd0m7) | 0xd0m7 |
| [@0xDexter0us](https://x.com/0xDexter0us) | Dexter0us |
| [@0xInfection](https://x.com/0xInfection) | Pinaki |
| [@0xLupin](https://x.com/0xLupin) | Lupin |
| [@0xmahmoudJo0](https://x.com/0xmahmoudJo0) | Mahmoud Youssef |
| [@0xMstar](https://x.com/0xMstar) | MorningStar |
| [@0xpatrik](https://x.com/0xpatrik) | Patrik Hudak |
| [@0xteknogeek](https://x.com/0xteknogeek) | Joel Margolis (teknogeek) |
| [@11xuxx](https://x.com/11xuxx) | xxux11 ᯲ ̸ |
| [@1ndianl33t](https://x.com/1ndianl33t) | Shiv chouhan |
| [@_Base_64](https://x.com/_Base_64) | Rohan |
| [@_godiego__](https://x.com/_godiego__) | godiego |
| [@_jensec](https://x.com/_jensec) | Jenish Sojitra |
| [@_JohnHammond](https://x.com/_JohnHammond) | John Hammond |
| [@_ruby](https://x.com/_ruby) | ruby nealon |
| [@_SaxX_](https://x.com/_SaxX_) | SaxX ¯\_(ツ)_/¯ |
| [@_staaldraad](https://x.com/_staaldraad) | @staaldraad@infosec.exchange |
| [@Abdulahhusam](https://x.com/Abdulahhusam) | Abdullah Al-Sultani |
| [@ADITYASHENDE17](https://x.com/ADITYASHENDE17) | Aditya |
| [@adrianovalle](https://x.com/adrianovalle) | Adriano Valle |
| [@adrien_jeanneau](https://x.com/adrien_jeanneau) | Hisxo |
| [@AEMSecurity](https://x.com/AEMSecurity) | AEMSecurity |
| [@af4himi](https://x.com/af4himi) | A.fahimi |
| [@Agarri_FR](https://x.com/Agarri_FR) | Nicolas Grégoire |
| [@ajxchapman](https://x.com/ajxchapman) | Alex Chapman |
| [@AkashHamal0x01](https://x.com/AkashHamal0x01) | root@AkashHamal0x01:~/ # |
| [@akhilreni_hs](https://x.com/akhilreni_hs) | Akhil Renikunta |
| [@akita_zen](https://x.com/akita_zen) | Akita ZeN |
| [@Akshanshjaiswl](https://x.com/Akshanshjaiswl) | Akshansh Jaiswal |
| [@albinowax](https://x.com/albinowax) | James Kettle |
| [@alicanact60](https://x.com/alicanact60) | Ali Tütüncü |
| [@almroot](https://x.com/almroot) | Fredrik N. Almroth |
| [@alp0x01](https://x.com/alp0x01) | Alp |
| [@Alra3ees](https://x.com/Alra3ees) | Emad Shanab - أبو عبد الله |
| [@alxbrsn](https://x.com/alxbrsn) | Alex Birsan |
| [@amanmahendra_](https://x.com/amanmahendra_) | Aman Mahendra |
| [@ameenmaali](https://x.com/ameenmaali) | Ameen |
| [@andirrahmani1](https://x.com/andirrahmani1) | Andi |
| [@anshuman_bh](https://x.com/anshuman_bh) | Anshuman Bhartiya |
| [@ArbazKiraak](https://x.com/ArbazKiraak) | Arbaz Hussain |
| [@ArchAngelDDay](https://x.com/ArchAngelDDay) | Douglas Day |
| [@arneswinnen](https://x.com/arneswinnen) | Arne Swinnen |
| [@Assass1nmarcos](https://x.com/Assass1nmarcos) | Aditya sharma |
| [@atul_hax](https://x.com/atul_hax) | Atul |
| [@avlidienbrunn](https://x.com/avlidienbrunn) | Mathias Karlsson |
| [@B3nac](https://x.com/B3nac) | Dissociating |
| [@bbuerhaus](https://x.com/bbuerhaus) | Brett Buerhaus |
| [@bendtheory](https://x.com/bendtheory) | bend theory |
| [@bhavukjain1](https://x.com/bhavukjain1) | Bhavuk Jain |
| [@Black2Fan](https://x.com/Black2Fan) | Sergey Bobrov |
| [@bogdantcaciuc7](https://x.com/bogdantcaciuc7) | Bogdan Tcaciuc |
| [@BonJarber](https://x.com/BonJarber) | Jon Barber |
| [@BountyOverflow](https://x.com/BountyOverflow) | I¯\_(ツ)_/¯I \ (•◡•) / |
| [@brxxnh1](https://x.com/brxxnh1) | brxxn (security) |
| [@bsysop](https://x.com/bsysop) | bsysop |
| [@bug_dutch](https://x.com/bug_dutch) | Floerer |
| [@bxmbn](https://x.com/bxmbn) |  |
| [@chevonphillip](https://x.com/chevonphillip) | Chevy Phillip |
| [@codecancare](https://x.com/codecancare) | todayisnew |
| [@codingo_](https://x.com/codingo_) | Michael Skelton |
| [@Corb3nik](https://x.com/Corb3nik) | Ian Bouchard |
| [@d00xing](https://x.com/d00xing) | d0xing |
| [@d0nutptr](https://x.com/d0nutptr) | d0nut |
| [@damian_89_](https://x.com/damian_89_) | Damian Strobel |
| [@dee__see](https://x.com/dee__see) | Dominic |
| [@defparam](https://x.com/defparam) | d3fp4r4m |
| [@derisionsec](https://x.com/derisionsec) | Derision |
| [@dhakal__bibek](https://x.com/dhakal__bibek) | Dhakal Bibek |
| [@dhakal_ananda](https://x.com/dhakal_ananda) | Ananda Dhakal |
| [@dhauenstein](https://x.com/dhauenstein) | Daniel Hauenstein |
| [@Dinosn](https://x.com/Dinosn) | Nicolas Krassas |
| [@djurado9](https://x.com/djurado9) | djurado |
| [@eboda_](https://x.com/eboda_) | eboda |
| [@EdOverflow](https://x.com/EdOverflow) | Ed |
| [@ehrishiraj](https://x.com/ehrishiraj) | Rishiraj Sharma |
| [@emgeekboy](https://x.com/emgeekboy) | Geekboy |
| [@engi_arp](https://x.com/engi_arp) | ashish_r_padelkar |
| [@erbbysam](https://x.com/erbbysam) | erbbysam ㋬ |
| [@eur0pa_](https://x.com/eur0pa_) | Akshaykumar Kokitkar |
| [@filedescriptor](https://x.com/filedescriptor) | FD |
| [@foobar0x7](https://x.com/foobar0x7) | foobar7 |
| [@Fozisimi143](https://x.com/Fozisimi143) | Muhammad Fauzan |
| [@fransrosen](https://x.com/fransrosen) | Frans Rosén |
| [@garagosy](https://x.com/garagosy) | Yasser Ali |
| [@garethheyes](https://x.com/garethheyes) | Gareth Heyes \u2028 |
| [@gehaxelt](https://x.com/gehaxelt) | Sebastian Neef |
| [@gerben_javado](https://x.com/gerben_javado) | Gerben Javado |
| [@gregxsunday](https://x.com/gregxsunday) | Bug Bounty Reports Explained |
| [@Gromak123_Sec](https://x.com/Gromak123_Sec) | Gromak123 Security |
| [@gui_scombatti](https://x.com/gui_scombatti) | Guilherme |
| [@gwendallecoguic](https://x.com/gwendallecoguic) | Gwendal Le Coguic |
| [@h1_sp1d3r](https://x.com/h1_sp1d3r) | Eugene Yakovchuk |
| [@hacker_](https://x.com/hacker_) | Corben Leo |
| [@HackerOn2Wheels](https://x.com/HackerOn2Wheels) | HackerOnTwoWheels |
| [@hahwul](https://x.com/hahwul) | HAHWUL |
| [@hakluke](https://x.com/hakluke) | Luke Stephens (hakluke) |
| [@harris0ft](https://x.com/harris0ft) | harris0ft |
| [@hateshaped](https://x.com/hateshaped) | hateshape |
| [@HazanaSec](https://x.com/HazanaSec) | ʜᴀᴢᴀɴᴀ |
| [@hgreal1](https://x.com/hgreal1) | hg_real |
| [@hipotermia](https://x.com/hipotermia) | hipotermia |
| [@HivarekarPranav](https://x.com/HivarekarPranav) | Pranav Hivarekar |
| [@Hogarth45_](https://x.com/Hogarth45_) | Jess |
| [@HolyBugx](https://x.com/HolyBugx) | HolyBugx |
| [@Honoki](https://x.com/Honoki) | Honoki |
| [@hrithikbot](https://x.com/hrithikbot) | Hrithik Mishra |
| [@HusseiN98D](https://x.com/HusseiN98D) | Hussein Daher |
| [@Hxzeroone](https://x.com/Hxzeroone) | Hx01 |
| [@IAmMandatory](https://x.com/IAmMandatory) | mandatory.bsky.social |
| [@iamnoooob](https://x.com/iamnoooob) | Rahul Maini |
| [@iangcarroll](https://x.com/iangcarroll) | Ian Carroll |
| [@imranparray101](https://x.com/imranparray101) | Imran Parray |
| [@infosec_au](https://x.com/infosec_au) | shubs |
| [@inhibitor181](https://x.com/inhibitor181) | Cosmin |
| [@InsiderPhD](https://x.com/InsiderPhD) | Katie Paxton-Fear |
| [@intidc](https://x.com/intidc) | Inti De Ceukelaire |
| [@irsdl](https://x.com/irsdl) | Soroush Dalili |
| [@itscachemoney](https://x.com/itscachemoney) | Tanner |
| [@ITSecurityguard](https://x.com/ITSecurityguard) | Patrik Grobshäuser |
| [@Iustinbb](https://x.com/Iustinbb) | Iustin |
| [@jackhcable](https://x.com/jackhcable) | Jack Cable |
| [@Jhaddix](https://x.com/Jhaddix) | JS0N Haddix |
| [@jihk](https://x.com/jihk) | JK |
| [@jinonehk](https://x.com/jinonehk) | Jinone |
| [@joaxcar](https://x.com/joaxcar) | Johan Carlsson |
| [@jobertabma](https://x.com/jobertabma) | Jobert Abma |
| [@JohnH4X00R](https://x.com/JohnH4X00R) | John |
| [@jon_bottarini](https://x.com/jon_bottarini) | Jon Bottarini |
| [@JonathanBouman](https://x.com/JonathanBouman) | Jonathan Bouman |
| [@joohoi](https://x.com/joohoi) | Joona |
| [@JR0ch17](https://x.com/JR0ch17) | Jasmin Landry |
| [@jstnkndy](https://x.com/jstnkndy) | Justin Kennedy |
| [@kapytein](https://x.com/kapytein) | Nadir |
| [@kazan71p](https://x.com/kazan71p) | kazan71p |
| [@kevin_mizu](https://x.com/kevin_mizu) | Kévin GERVOT (Mizu) |
| [@Krevetk0Valeriy](https://x.com/Krevetk0Valeriy) | Valeriy |
| [@LamScun](https://x.com/LamScun) | LamScun |
| [@lean0x2f](https://x.com/lean0x2f) | Leandro Barragan |
| [@logicbomb_1](https://x.com/logicbomb_1) | Avinash Jain |
| [@lu3ky13](https://x.com/lu3ky13) | Lu3ky13 |
| [@lucacarettoni](https://x.com/lucacarettoni) | Luca Carettoni |
| [@m0chan98](https://x.com/m0chan98) | m0chan |
| [@Masonhck3571](https://x.com/Masonhck3571) | Masonhck357 |
| [@mcipekci](https://x.com/mcipekci) | Mustafa Can İPEKÇİ |
| [@mdisrail2468](https://x.com/mdisrail2468) | Ev1lclow3n |
| [@melardev](https://x.com/melardev) | shivraj patil |
| [@mhmdiaa](https://x.com/mhmdiaa) | Mohammed Diaa |
| [@Michael1026H1](https://x.com/Michael1026H1) | Michael Blake |
| [@michenriksen](https://x.com/michenriksen) | @michenriksen@chaos.social |
| [@Mik317_](https://x.com/Mik317_) | Michele Romano |
| [@mongobug](https://x.com/mongobug) | mongo |
| [@mpgn_x64](https://x.com/mpgn_x64) | mpgn |
| [@MrMustacheMan3](https://x.com/MrMustacheMan3) | MrMustacheMan |
| [@MrTuxracer](https://x.com/MrTuxracer) | Julien \| MrTuxracer |
| [@mskwsky](https://x.com/mskwsky) | Artem |
| [@n1m0_](https://x.com/n1m0_) | Nirmal Chandarana |
| [@nader_brandi](https://x.com/nader_brandi) | nader |
| [@naglinagli](https://x.com/naglinagli) | Nagli |
| [@NahamSec](https://x.com/NahamSec) | Ben Sadeghipour |
| [@nahoragg](https://x.com/nahoragg) | Rohan Aggarwal |
| [@NathOnSecurity](https://x.com/NathOnSecurity) | Nathan (check pinned tweet) |
| [@nbk_2000](https://x.com/nbk_2000) | ₦฿₭ - Paw / Pwn / Purr |
| [@ngalongc](https://x.com/ngalongc) | Ron Chan |
| [@ngkogkos](https://x.com/ngkogkos) | Nick \|\| hunt4p1zza |
| [@ngocdh](https://x.com/ngocdh) | Huy Ngoc |
| [@niemand_sec](https://x.com/niemand_sec) | Niemand |
| [@niksthehacker](https://x.com/niksthehacker) | nikhil(niks) |
| [@nnwakelam](https://x.com/nnwakelam) | Nate |
| [@nullenc0de](https://x.com/nullenc0de) | Paul Seekamp |
| [@orange_8361](https://x.com/orange_8361) | Orange Tsai |
| [@p4fg](https://x.com/p4fg) | Peter |
| [@Paresh_parmar1](https://x.com/Paresh_parmar1) | Paresh |
| [@Parth_Malhotra](https://x.com/Parth_Malhotra) | Parth Malhotra |
| [@PascalSec](https://x.com/PascalSec) | ΡΛSCΛLSΞC |
| [@PhilippeDelteil](https://x.com/PhilippeDelteil) | Philippe Delteil |
| [@plmaltais](https://x.com/plmaltais) | ramsexy |
| [@Prakashpanta268](https://x.com/Prakashpanta268) | Prakash Panta |
| [@prateek_0490](https://x.com/prateek_0490) | Prateek Tiwari |
| [@princechaddha](https://x.com/princechaddha) | pwnmachine |
| [@proabiral](https://x.com/proabiral) | Abiral |
| [@pspaul95](https://x.com/pspaul95) | pspaul |
| [@pudsec](https://x.com/pudsec) | Arjun |
| [@pxmme1337](https://x.com/pxmme1337) | Pomme |
| [@r0bre](https://x.com/r0bre) | r0bre \| Accretion.xyz |
| [@r0hack](https://x.com/r0hack) | Ramazan |
| [@r0x33d](https://x.com/r0x33d) | Matt |
| [@realhacking_](https://x.com/realhacking_) | Real Hacking |
| [@Regala_](https://x.com/Regala_) | Fisher |
| [@remonsec](https://x.com/remonsec) | reмо̷̷иѕec |
| [@rene_kroka](https://x.com/rene_kroka) | René Kroka |
| [@renniepak](https://x.com/renniepak) | renniepak |
| [@restr1ct3d](https://x.com/restr1ct3d) | Niv Levy |
| [@rez0__](https://x.com/rez0__) | Joseph Thacker |
| [@Rhynorater](https://x.com/Rhynorater) | Justin Gardner |
| [@rhyselsmore](https://x.com/rhyselsmore) | rhys |
| [@RockyBandana](https://x.com/RockyBandana) | Rocky Bandana |
| [@rohk_infosec](https://x.com/rohk_infosec) | rohk |
| [@rootxharsh](https://x.com/rootxharsh) | Harsh Jaiswal |
| [@rub003](https://x.com/rub003) | 003random |
| [@rwincey](https://x.com/rwincey) | b0yd |
| [@ryotkak](https://x.com/ryotkak) | RyotaK |
| [@Sachin_kumar174](https://x.com/Sachin_kumar174) | Sachin Kumar |
| [@Sambal0x](https://x.com/Sambal0x) | Richard Tan |
| [@samengmg](https://x.com/samengmg) | samuel eng |
| [@samm0uda](https://x.com/samm0uda) | Youssef Sammouda (sam0) |
| [@samwcyo](https://x.com/samwcyo) | Sam Curry |
| [@santi_lopezz99](https://x.com/santi_lopezz99) | Santiago Lopez |
| [@satishb3](https://x.com/satishb3) | Satish Bommisetty |
| [@seanmeals](https://x.com/seanmeals) | Sean Melia |
| [@seanyeoh](https://x.com/seanyeoh) | sean |
| [@SebMorin1](https://x.com/SebMorin1) | Sébastien Morin |
| [@securibee](https://x.com/securibee) | Bee |
| [@securinti](https://x.com/securinti) | Inti De Ceukelaire |
| [@securitybites](https://x.com/securitybites) | Jesse Kinser |
| [@SecurityMB](https://x.com/SecurityMB) | @securitymb@infosec.exchange |
| [@shailesh4594](https://x.com/shailesh4594) | Shailesh Suthar |
| [@sheikhrishad0](https://x.com/sheikhrishad0) | Sheikh Rishad |
| [@shmilylty](https://x.com/shmilylty) | Jing Ling |
| [@SinSinology](https://x.com/SinSinology) | SinSinology |
| [@Six2dez1](https://x.com/Six2dez1) | Six2dez |
| [@slonser_](https://x.com/slonser_) | slonser |
| [@smiegles](https://x.com/smiegles) | Olivier Beg |
| [@sml555_](https://x.com/sml555_) | Sajeeb Lohani (prodigysml / sml555) |
| [@snyff](https://x.com/snyff) | Louis Nyffenegger |
| [@soaj1664ashar](https://x.com/soaj1664ashar) | Ashar Javed |
| [@spaceraccoonsec](https://x.com/spaceraccoonsec) | spaceraccoon \| Eugene Lim |
| [@StanFaas](https://x.com/StanFaas) | Stan |
| [@steve_mcilwain](https://x.com/steve_mcilwain) | Steve Mcllwain |
| [@stokfredrik](https://x.com/stokfredrik) | STÖK |
| [@streaak](https://x.com/streaak) | streaak |
| [@sudhanshur705](https://x.com/sudhanshur705) | sudi |
| [@sunilyedla2](https://x.com/sunilyedla2) | Sunil Yedla |
| [@sushanttd19](https://x.com/sushanttd19) | sushant |
| [@sushiwushi2](https://x.com/sushiwushi2) | sushiwushi |
| [@sw33tLie](https://x.com/sw33tLie) | sw33tLie |
| [@tabaahi_](https://x.com/tabaahi_) | Mohsin Khan |
| [@TakSec](https://x.com/TakSec) | Mike Takahashi |
| [@Th3G3nt3lman](https://x.com/Th3G3nt3lman) | Th3g3nt3lman |
| [@theabrahack](https://x.com/theabrahack) | abrahack |
| [@thebinarybot](https://x.com/thebinarybot) | Nithin |
| [@thecybermentor](https://x.com/thecybermentor) | Heath Maverick Adams |
| [@thedawgyg](https://x.com/thedawgyg) | dawgyg |
| [@theflofly](https://x.com/theflofly) | Florian Courtial |
| [@theXSSrat](https://x.com/theXSSrat) | The XSS Rat - Proud XSS N00b :-) |
| [@TomNomNom](https://x.com/TomNomNom) | TomNomNom |
| [@twitt3raccnt](https://x.com/twitt3raccnt) | psaux |
| [@unlikeyou10](https://x.com/unlikeyou10) | Notsolikeme |
| [@uraniumhacker](https://x.com/uraniumhacker) | Uranium238 |
| [@v0sx9b](https://x.com/v0sx9b) | Bull |
| [@vortexau](https://x.com/vortexau) | vortex |
| [@vp440](https://x.com/vp440) | Felix Veillette-Potvin |
| [@Wh11teW0lf](https://x.com/Wh11teW0lf) | Wh11teW0lf |
| [@x1m_martijn](https://x.com/x1m_martijn) | Martijn B (x1m) |
| [@xEHLE_](https://x.com/xEHLE_) | xEHLE |
| [@xhzeem](https://x.com/xhzeem) | xhzeem |
| [@Yassineaboukir](https://x.com/Yassineaboukir) | Yassine Aboukir |
| [@yassinek3ch](https://x.com/yassinek3ch) | Yassine |
| [@yaworsk](https://x.com/yaworsk) | yaworsk |
| [@Yip404](https://x.com/Yip404) | Ash |
| [@z33_5h4n](https://x.com/z33_5h4n) | Zeeshan Khalid |
| [@zanezenzane](https://x.com/zanezenzane) | \|ๆ/u |
| [@zapstiko](https://x.com/zapstiko) | 𝐑𝐀𝐢𝐡𝐚𝐧 |
| [@Zigoo0](https://x.com/Zigoo0) | Ebrahem Hegazy |
| [@zonduu1](https://x.com/zonduu1) | zonduu |
| [@zseano](https://x.com/zseano) | zseano |

#### Organizations

| Account | Name |
| :--- | :--- |
| [@BugBountyHQ](https://x.com/BugBountyHQ) | BugBountyHQ |
| [@BugBountyHunt3r](https://x.com/BugBountyHunt3r) | BugBountyHunter.com |
| [@BurpSuiteTips](https://x.com/BurpSuiteTips) | Burp Suite Tips |
| [@ctbbpodcast](https://x.com/ctbbpodcast) | Critical Thinking - Bug Bounty Podcast |
| [@GoogleVRP](https://x.com/GoogleVRP) | Google VRP (Google Bug Hunters) |
| [@hackthebox_eu](https://x.com/hackthebox_eu) | Hack The Box |
| [@httpvoid0x2f](https://x.com/httpvoid0x2f) | HTTPVoid |
| [@intigriti](https://x.com/intigriti) | Intigriti |
| [@MasteringBurp](https://x.com/MasteringBurp) | Mastering Burp Suite Pro |
| [@pdiscoveryio](https://x.com/pdiscoveryio) | ProjectDiscovery |
| [@PentesterLand](https://x.com/PentesterLand) | Pentester Land |
| [@ReconOne_bk](https://x.com/ReconOne_bk) | ReconOne |
| [@ReconVillage](https://x.com/ReconVillage) | Recon Village |
| [@securitytrails](https://x.com/securitytrails) | SecurityTrails, A Recorded Future Company |
| [@TCMSecurity](https://x.com/TCMSecurity) | TCM Security |
| [@TheBugBot](https://x.com/TheBugBot) | The Bug Bot |
| [@tryhackme](https://x.com/tryhackme) | TryHackMe |
| [@WebSecAcademy](https://x.com/WebSecAcademy) | Web Security Academy |
| [@XssPayloads](https://x.com/XssPayloads) | XSS Payloads |

### GitHub

| Account | Name |
| :--- | :--- |
| [0d4rujd](https://github.com/0d4rujd) | djurado |
| [0nlymohammed](https://github.com/0nlymohammed) | Mohammed Amer |
| [0xDexter0us](https://github.com/0xDexter0us) | Dexter0us |
| [aboul3la](https://github.com/aboul3la) | Ahmed Aboul-Ela |
| [amanmahendra00](https://github.com/amanmahendra00) | amanmahendra00 |
| [assetnote](https://github.com/assetnote) | Assetnote |
| [caffix](https://github.com/caffix) | Jeff Foley |
| [codingo](https://github.com/codingo) | Michael Skelton |
| [defparam](https://github.com/defparam) | d3fp4r4m |
| [devanshbatham](https://github.com/devanshbatham) | Devansh Batham |
| [diego95root](https://github.com/diego95root) | Diego Bernal |
| [epi052](https://github.com/epi052) | epi |
| [ffuf](https://github.com/ffuf) | ffuf |
| [guelfoweb](https://github.com/guelfoweb) | Gianni Amato |
| [gwen001](https://github.com/gwen001) | Gwendal Le Coguic |
| [hackerrishad](https://github.com/hackerrishad) | Sheikh Rishad |
| [hipotermia](https://github.com/hipotermia) | hipotermia |
| [Ice3man543](https://github.com/Ice3man543) | Ice3man |
| [infosec-au](https://github.com/infosec-au) | Shubs |
| [jaiswalakshansh](https://github.com/jaiswalakshansh) | Akshansh Jaiswal |
| [jonathandata1](https://github.com/jonathandata1) | Dr. Jonathan Scott |
| [lc](https://github.com/lc) | Corben Leo |
| [lean0x2F](https://github.com/lean0x2F) | Leandro |
| [m0chan](https://github.com/m0chan) | m0chan |
| [maurosoria](https://github.com/maurosoria) | Mauro Soria |
| [melardev](https://github.com/melardev) | melardev |
| [michenriksen](https://github.com/michenriksen) | Michael Henriksen |
| [naglinagli](https://github.com/naglinagli) | naglinagli |
| [nahamsec](https://github.com/nahamsec) | Ben Sadeghipour |
| [niemand-sec](https://github.com/niemand-sec) | Joel Noguera |
| [nnez](https://github.com/nnez) | nnez |
| [OJ](https://github.com/OJ) | OJ Reeves |
| [PortSwigger](https://github.com/PortSwigger) | PortSwigger |
| [proabiral](https://github.com/proabiral) | proabiral |
| [projectdiscovery](https://github.com/projectdiscovery) | ProjectDiscovery |
| [Pxmme](https://github.com/Pxmme) | Pxmme |
| [Rhynorater](https://github.com/Rhynorater) | Justin Gardner |
| [s0md3v](https://github.com/s0md3v) | Somdev Sangwan |
| [Sh1Yo](https://github.com/Sh1Yo) | Alexander Mironov |
| [sushantdhopat](https://github.com/sushantdhopat) | sushant dhopat |
| [tomnomnom](https://github.com/tomnomnom) | TomNomNom |
| [xhzeem](https://github.com/xhzeem) | xhzeem |
| [zaproxy](https://github.com/zaproxy) | ZAP |

### YouTube

- [Black Hat](https://www.youtube.com/@BlackHatOfficialYT)
- [Brute Logic](https://www.youtube.com/@BruteLogic)
- [Bug Bounty Reports Explained](https://www.youtube.com/@BugBountyReportsExplained)
- [Bugcrowd](https://www.youtube.com/@Bugcrowd)
- [Cristi Vlad](https://www.youtube.com/@CristiVladZ)
- [Critical Thinking - Bug Bounty Podcast](https://www.youtube.com/@criticalthinkingpodcast)
- [David Schütz](https://www.youtube.com/@xdavidhu)
- [DEFCONConference](https://www.youtube.com/@DEFCONConference)
- [Ekoparty Security Conference](https://www.youtube.com/@EkopartyConference)
- [Farah Hawa](https://www.youtube.com/@FarahHawa)
- [Gökhan Güzelkokar](https://www.youtube.com/@gkhck)
- [Hack In The Box Security Conference](https://www.youtube.com/@hitbsecconf)
- [Hacking Simplified](https://www.youtube.com/@HackingSimplifiedAS)
- [hakluke](https://www.youtube.com/@hakluke)
- [InsiderPhD](https://www.youtube.com/@InsiderPhD)
- [Intigriti](https://www.youtube.com/@intigriti)
- [jhaddix](https://www.youtube.com/@jhaddix)
- [LiveOverflow](https://www.youtube.com/@LiveOverflow)
- [NahamSec](https://www.youtube.com/@NahamSec)
- [Nullcon](https://www.youtube.com/@nullcon)
- [OWASP Foundation](https://www.youtube.com/@OWASPGLOBAL)
- [PortSwigger](https://www.youtube.com/@PortSwiggerTV)
- [PwnFunction](https://www.youtube.com/@PwnFunction)
- [STÖK](https://www.youtube.com/@STOKfredrik)
- [The XSS Rat](https://www.youtube.com/@TheXSSRat)
- [TomNomNom](https://www.youtube.com/@TomNomNomDotCom)
- [zseano](https://www.youtube.com/@zseano)

## Communities

| Discord server | Invite |
| :--- | :--- |
| Bounty Hunters | https://discord.gg/bugbounty |
| Bugcrowd Community | https://discord.com/invite/TWr3Brs |
| Critical Thinking Podcast | https://discord.gg/75N7KgpC2r |
| DEFCON | https://discord.gg/defcon |
| Hacker101 | https://discord.gg/WrCTm8h |
| HackTheBox | https://discord.gg/hackthebox |
| InfoSec Community | https://discord.gg/tRNUXNPMSV |
| Intigriti | https://discord.gg/cTCEq7eGXg |
| Nahamsec | https://discord.gg/8UNzjTRGCc |
| PentesterLab | https://discord.gg/ymd3HkhbfE |
| PortSwigger | https://discord.gg/tDtgSMjqsc |
