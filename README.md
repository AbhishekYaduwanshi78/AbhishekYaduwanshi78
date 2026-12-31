# Hi, I'm Abhishek 👋

**B.Tech CSE student · Full-stack developer · Cybersecurity enthusiast**

I enjoy building practical web applications and improving software quality through reproducible testing, secure coding and documentation.

[Featured projects](#featured-projects) · [Open-source work](#open-source-work) · [Tech stack](#tech-stack)

---

## Featured projects

### 🛒 [AapniDukan](https://github.com/AbhishekYaduwanshi78/AapniDukan)
A full-stack e-commerce **demo** using Next.js, TypeScript, Node.js, PostgreSQL, Prisma and Docker.

- Frontend shopping experience, REST API and database integration
- Local build and regression-testing workflow
- Open-source code with setup documentation

### 🧪 [API Content-Type Validation Case Study](https://github.com/AbhishekYaduwanshi78/API-Content-Type-Validation-Case-Study)
A local API quality-assurance case study covering input validation, remediation and **26 passing regression checks**.

### ⚙️ [Next.js Title Template Reproduction](https://github.com/AbhishekYaduwanshi78/nextjs-title-template-reproduction)
A minimal reproduction of a functional metadata-rendering issue, verified against Next.js 16.5.3 and 16.6.0-canary.38.

---

## Open-source work

| Project | Public issue | Focus |
| --- | --- | --- |
| Shopify Remote DOM | [#752](https://github.com/Shopify/remote-dom/issues/752) | Web IDL compatibility; linked fix [PR #753](https://github.com/Shopify/remote-dom/pull/753) |
| Kubernetes | [#145458](https://github.com/kubernetes/kubernetes/issues/145458) | CLI argument validation |

These are functional issue reports, not claims of security vulnerabilities or bounty awards.

## Tech stack

| Area | Technologies |
| --- | --- |
| Frontend | React · Next.js · TypeScript · JavaScript |
| Backend | Node.js · REST APIs · Express |
| Data | PostgreSQL · Prisma |
| Development | Git · GitHub · Docker · VS Code |
| Quality & security | Regression testing · Secure coding · Defensive security · Responsible disclosure |

## What I'm working toward

- Building reliable, maintainable full-stack applications
- Growing my open-source and software-testing experience
- Exploring secure software engineering and cybersecurity

**Interested in software engineering and cybersecurity opportunities.**


---

## Independent functional QA case study: Git commit message formatting

**Component:** [Tinder / Commit-Message-Validation-Hook](https://github.com/Tinder/Commit-Message-Validation-Hook), a public standalone developer utility.

**Revision tested:** [60f86db](https://github.com/Tinder/Commit-Message-Validation-Hook/commit/60f86db6f6ec4b7744067580cbb2a4cdbe7589cb) · December 29, 2026 · AI-assisted local QA

**Observation:** An issue-prefixed commit subject can be treated as empty by the hook, even though stock Git accepts it. The utility filters lines beginning with the comment marker; this may be an intentional limitation of its formatting convention.

| Local test | Result |
| --- | --- |
| Upstream test suite | 7/7 passed |
| Standard Git commit with an issue-prefixed subject | Accepted |
| Same subject with the hook enabled | Rejected as empty |
| Issue-prefixed subject with a body | Rejected as empty |
| Ordinary and bracketed-prefix control commits | Accepted |

**Impact:** A valid local commit can be blocked under this formatting convention. This is a compatibility observation, not a demonstrated security vulnerability.

**Status:** Reproduced in isolated local Git repositories. No Tinder user accounts, services or production APIs tested. Not submitted to upstream; maintainer acceptance and bounty eligibility are not claimed.


---

## Independent functional QA case study: Docusaurus code block line numbering

**Project:** [Meta Docusaurus](https://github.com/meta/docusaurus) · **Date:** December 31, 2026 · AI-assisted local QA

**Finding:** A code block title containing the word `showLineNumbers` can unintentionally enable line numbering or override an explicitly requested starting number. A quoted title is descriptive text, not a line-numbering directive.

**Minimal Markdown reproduction:**

````markdown
```js title="Using showLineNumbers in Markdown"
const x = 1;
const y = 2;
```
````

- **Expected:** The title renders without line numbering.
- **Actual:** Line numbering starts at 1. A separate `showLineNumbers=7` directive after the same title also incorrectly starts at 1.

| Verification | Result |
| --- | --- |
| Stable v3.10.2 | 7 matched, 5 mismatched / 12 metadata cases |
| Main ([bcf8972](https://github.com/meta/docusaurus/commit/bcf897286ce6c5a834f8735464f89c20532af552)) | 7 matched, 5 mismatched / 12 metadata cases |
| Fresh v3.10.2 production build | Build succeeded; generated HTML confirmed numbering for the affected title and the wrong counter start |

**Evidence:** [Affected source](https://github.com/meta/docusaurus/blob/bcf897286ce6c5a834f8735464f89c20532af552/packages/docusaurus-theme-common/src/utils/codeBlockUtils.tsx#L158) · [Official documentation](https://docusaurus.io/docs/markdown-features/code-blocks). Node.js 24.24.0 on Debian Linux; the full upstream test suite was not run.

**Status:** Locally reproduced functional bug. GitHub upstream issue creation is restricted to prior contributors, so no upstream issue was submitted. Maintainer acceptance, security impact and bounty eligibility are not claimed.


## Additional open-source functional reports

| Project | Public issue | Verified functional finding |
| --- | --- | --- |
| Google YAPF | [#1371](https://github.com/google/yapf/issues/1371) | Formatting directives ignored within consecutive comments; reproduced on release 0.43.0 and main (8 mismatches in 32 cases). |
| Google Guava | [#9093](https://github.com/google/guava/issues/9093) | ImmutableRangeMap factory accepts empty ranges inconsistent with its documented map view; reproduced on 33.8.0-jre (6 mismatches in 12 cases). |

AI-assisted local functional QA; both reports were submitted under my GitHub account and await maintainer review. These are not confirmed security vulnerabilities or bounty awards.
