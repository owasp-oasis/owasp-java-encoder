# AppSecAI to OASIS workflow

This document describes how a security finding becomes a candidate-fix pull
request for the OASIS community to review.

## Workflow illustration

```mermaid
flowchart TD
    A[AppSecAI GitHub App has access to the fork] --> B[Maintainer opens GitHub Actions]
    B --> C[Run AppSecAI Security Analysis]
    C --> D[Checkout Java repository]
    D --> E[Download OpenGrep]
    E --> F[Scan repository]
    F --> G[Write opengrep-results.sarif]
    G --> H[AppSecAI action submits findings]
    H --> I[Find: parse scanner results]
    I --> J[Triage: classify true and false positives]
    J --> K[Remediate: generate candidate fixes]
    K --> L[Validate: security, behavior, and quality checks]
    L --> M[Keep results in AppSecAI for inspection]
    M --> N[Human reviews findings and proposed fixes in AppSecAI UX]
    N --> O[Human manually approves PR creation in AppSecAI UX]
    O --> P[Open candidate-fix PR in the OASIS fork]
    P --> Q[OASIS sync discovers the PR]
    Q --> R[Community reviews and votes]
    R --> S[Maintainer decides what proceeds upstream]
```

## Steps and evidence

| Step | What happens | Evidence of completion |
| --- | --- | --- |
| 1. AppSecAI access | The AppSecAI GitHub App is installed for the `owasp-oasis` organization and can access this repository. | AppSecAI installation includes `owasp-oasis/owasp-java-encoder`. |
| 2. Manual dispatch | A maintainer selects **Actions → AppSecAI Security Analysis → Run workflow**. | A GitHub Actions run exists for the selected commit. |
| 3. Repository checkout | The workflow checks out the fork with read-only checkout credentials. | Checkout step succeeds. |
| 4. SAST scan | OpenGrep analyzes the Java source using its automatic ruleset. | `opengrep-results.sarif` is non-empty. |
| 5. AppSecAI submission | The AppSecAI action binds the report to this repository and branch. | Run ID, status, and dashboard URL appear in the job summary. |
| 6. Triage | AppSecAI determines which findings are credible vulnerabilities. | Findings have triage outcomes in AppSecAI. |
| 7. Remediation | AppSecAI generates candidate code changes for eligible findings. | Remediation outcomes are visible in AppSecAI. |
| 8. Validation | Generated fixes are checked for security, functionality, and quality. | Fixes have validation outcomes. |
| 9. Findings review | A human inspects the AppSecAI findings, triage, proposed fix, and validation evidence. | A documented decision is made in the AppSecAI UX. |
| 10. Candidate PR | A human manually approves PR creation in the AppSecAI UX. | A remediation PR appears in the OASIS fork. |
| 11. OASIS review | OASIS sync imports the PR and exposes it in the Workspace. | The PR appears as a candidate fix with AppSecAI attribution. |
| 12. Community decision | Validators review the finding and patch and record a decision. | OASIS vote and consensus state are recorded. |
| 13. Upstream path | The repository maintainer decides whether and how to submit upstream. | Maintainer decision and upstream state are tracked separately. |

## First-run controls

The workflow is intentionally manual. It does not run on every push or pull
request. It always submits findings with automatic PR creation disabled. A
human inspects the AppSecAI findings, triage outcomes, proposed fixes, and
validation results in the AppSecAI UX. If the work is appropriate for OASIS,
the human manually approves PR creation there. No second GitHub Actions run is
needed.

The workflow uses OpenGrep to create SARIF. AppSecAI is the triage, remediation,
and validation layer; it does not replace the SAST scanner.

## Relationship to Loop

The workflow follows the existing AppSecAI pattern used by the internal Loop
work and the AppSecAI Tomcat benchmark. Loop remains the evaluation and feedback
system. This repository is the concrete open-source target whose generated fixes
will be presented to OASIS validators.
