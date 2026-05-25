# Privacy Policies

A repository that centrally manages the privacy policy applied to all apps and services provided by an individual developer.

Published at: <https://shinprompt.github.io/privacy-policies/>

## Structure

```
docs/
├── index.md              Top page
├── _config.yml           Jekyll configuration
└── common/
    └── en.md             Privacy Policy (English, authoritative)
```

The repository operates as a single privacy policy that applies to all apps. App-specific data flows (storage items, destinations, etc.) are described as sections within the same file.

## When a New App Is Added

Add an entry for the relevant app to the following sections in [docs/common/en.md](docs/common/en.md), as applicable.

- §1.2 Third-Party Services (if applicable)
- §3 List of service providers (if applicable)

If the policy text becomes substantially larger as more apps are added, splitting into per-app files may be reconsidered.

## Revision History

- **2026-05-25** — Repository initial creation. Single-file structure consolidating Recordify AI's policy into the common policy.

## License

The documents in this repository are published as legal documents and are not intended for reproduction, modification, or redistribution by third parties.

## Contact

shin.prompt@gmail.com
