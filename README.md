# SEO / GEO / AEO SOPs

Standard operating procedures (SOPs) and supporting resources for the agency's SEO, GEO and AEO processes.

## Folder Structure

```
phase-1/
├── SOP-001-project-onboarding.md                       ← main SOP
└── resources/
    ├── SOP-001.1-onboarding-email-templates.md         ← linked from SOP-001
    └── SOP-001.2-website-and-sow-overview-checklist.md ← linked from SOP-001
phase-2/
└── ...
```

## Naming Convention

- **Main SOP:** `SOP-XXX-short-name.md`, placed in its phase folder (e.g. `phase-1/`).
- **Supporting resource:** `SOP-XXX.N-short-name.md`, placed in that phase's `resources/` folder. `XXX` is the parent SOP's number and `N` counts up from 1 for each resource (SOP-001.1, SOP-001.2, …).
- Every resource is linked from its parent SOP, and links back to it.
- All files end in `.md` so GitHub renders the headings and tables.

## SOP Index

### Phase 1

| SOP ID | SOP | Resources |
|---|---|---|
| SOP-001 | [Client Project Onboarding](phase-1/SOP-001-project-onboarding.md) | [SOP-001.1 Onboarding Email Templates](phase-1/resources/SOP-001.1-onboarding-email-templates.md)<br>[SOP-001.2 Website and SOW Overview Checklist](phase-1/resources/SOP-001.2-website-and-sow-overview-checklist.md) |

## Security

Never store passwords, API keys, access tokens or other client credentials in this repository.
