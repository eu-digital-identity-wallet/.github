# European Digital Identity Wallet Vulnerability Disclosure Policy (VDP)

The European Commission treats the security of its Communication and Information Systems as a top priority. Vulnerabilities can never be completely eliminated, and where they exist they can harm the confidentiality, integrity or availability of the systems that rely on this software and of the information processed within them.

To identify and remediate vulnerabilities as early as possible, we value the input of external researchers acting in good faith and we encourage coordinated vulnerability research and disclosure. This policy sets out what we mean by good faith, how to reach us and what you can expect from us in return.

## Scope

This policy covers:

- The Architecture and Reference Framework (ARF).
- Source code in the public repositories of the [eu-digital-identity-wallet](https://github.com/eu-digital-identity-wallet) GitHub organisation, including the Reference Implementation and the libraries.

This policy does not cover:

- Wallet instances, wallet solutions and services operated by Member States or by private providers, even where they are built on this codebase. These are operated under national responsibility, so please report to the operator concerned or to the relevant national CSIRT.

If you are unsure whether a finding is in scope, report it to us anyway.

## Supported versions

We fix vulnerabilities in the latest released version of each component. Reports against older versions are welcome when the issue also affects the latest release.

## How to report a vulnerability

Open the affected repository, select the **Security and quality** tab, then **Advisories** in the left menu, and click **Report a vulnerability**.

Your report is private from the moment you submit it and is visible only to the maintainers handling it. The whole exchange, from your first report to the published advisory, happens in one private thread with the people who will fix the issue.

If this is not available to you for any reason, e-mail [EC-VULNERABILITY-DISCLOSURE@ec.europa.eu](mailto:EC-VULNERABILITY-DISCLOSURE@ec.europa.eu), encrypted with the [European Commission's PGP key](https://ec.europa.eu/assets/digit/pgpkey/ec-vulnerability-disclosure-pgp.txt). Reports sent this way reach us indirectly, so expect a slower exchange.

## What to include

- Enough information to reproduce the problem: the affected repository, version or commit, the component and a description of the vulnerability. Complex findings may need further technical explanation or proof-of-concept code.
- Your assessment of the impact, if you have one.
- Whether you consent to being publicly credited as the discoverer, and under which name or pseudonym.

Reports in English are preferred, but any official language of the European Union is accepted.

## Good faith research

We consider your research to be conducted in good faith when you:

- Limit yourself to what is necessary to demonstrate the vulnerability. Do not access, download, modify or delete more data than that, and do not access data belonging to other people.
- Do not share data obtained during your research with anyone else.
- Do not disclose the vulnerability publicly before the agreed disclosure date.
- Do not test against production wallet instances, live services or systems operated by Member States. Test against your own deployment of the code.
- Do not use denial-of-service techniques, social engineering (phishing, vishing, spam and similar) or attacks against physical security.
- Do not place malware or any other unauthorised code in a system, alter access rights, or use access you have obtained to reach further systems.

Testing on your own instance of this software, including automated scanning, fuzzing and static analysis of the source code, is welcome and needs no prior permission. The restrictions above apply to systems you do not own.

The European Commission will not pursue legal action related to your activities as long as you follow the guidelines in this policy.

## What you can expect from us

- **Acknowledgement.** We confirm we have received your report, whether or not we have questions at that point.
- **Initial assessment.** We share our severity rating and an indication of the expected timeline.
- **Coordinated disclosure.** We inform you of the disclosure date, taking into account the complexity of the fix and any other parties that need to be involved.
- **Published advisory.** When the fix is released, we publish a GitHub Security Advisory and request a CVE identifier through GitHub's CNA, so that everyone depending on the affected component is alerted.
- **Credit, if you want it.** We name you or your pseudonym in the advisory if you have consented. You are equally free to remain anonymous.
- **Confidentiality.** Only the people needed to assess and fix the issue see your report. For Critical issues, we also inform the relevant European Commission security functions.
- **Care with your personal data.** We process the personal data you provide, such as your name and e-mail address, in accordance with Regulation (EU) 2018/1725, only to handle your report and to credit you where you have consented. We do not pass your details to third parties without your permission.

## What this policy is not

This is not a bug bounty programme. We do not offer monetary rewards for reports.

## Questions

If something about this policy is unclear, or if you think it could be improved, open an issue in the [.github repository](https://github.com/eu-digital-identity-wallet/.github). Please do not use issues to report vulnerabilities.
