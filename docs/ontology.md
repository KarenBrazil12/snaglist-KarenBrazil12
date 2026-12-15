# SnagList — Application Ontology

<!-- GENERATED FROM ontology.ttl. Edit that file, not this one. -->

> **AI instructions:** Read this file in full before starting any task that touches domain
> concepts. To change it, edit `ontology.ttl` and run `node scripts/build-ontology.mjs`. This
> file must never lag behind the code. See the Ontology protocol section in this repository's
> agent-instruction file.

Every domain concept is named here exactly once, as a backticked PascalCase term. Code, specs,
plans and prose use those names; `ontology.ttl` is the source, this file and they are the
consumers. A term that appears in Markdown but not here fails the deterministic check in
`scripts/check-ontology-terms.mjs`.

**Delete the sections that do not apply to this repository from `ontology.ttl`**, and remove the
matching names from `sections` in `ontology.config.json`. An empty section is worse than an
absent one — the optional semantic reviewer treats an empty required section as a configuration
error.
---

## Entities

| Name | Properties | Description |
| --- | --- | --- |
| `Snag` |  | A building issue that staff can report. The brief leaves the categories of issues open. |
| `Report` | `description`, `submittedAt`, `closureReason` | A StaffMember's account of one Snag. It carries a Location, Urgency and ReportStatus and receives a ReportNumber when submission succeeds. |
| `Location` | `listedRoom`, `areaDescription` | Where a Snag was observed, recorded as a Site and either a listed room or a free-text description of the area. |
| `MaintenanceEngineer` |  | A member of maintenance staff who reviews, triages, updates and closes Reports across all Sites. |
| `StaffMember` |  | A person working at a Site who can submit a Report from a phone and follow their own Reports. |
| `Site` |  | A work site where staff can report Snags. A Site may have a list of known rooms. |
| `ReportNote` |  | A note a MaintenanceEngineer adds to a Report for its submitting StaffMember to read. |
| `ReportEditLock` |  | Temporary exclusive permission for one MaintenanceEngineer editing session to change a Report. |
| `StatusNotification` |  | An in-app message for the submitting StaffMember identifying a Report and its new ReportStatus. |

---

## Value Objects

| Name | Properties | Description |
| --- | --- | --- |
| `ReportNumber` |  | The stable issue number shown when a Report is successfully submitted. |
| `ReportPhoto` |  | A photo successfully attached to a Report that can show the Snag, its Location or other distinguishing details. Only successfully attached photos count as ReportPhotos. |

---

## Enums

| Name | Values | Description |
| --- | --- | --- |
| `ReportStatus` | `Submitted`, `Triaged`, `InProgress`, `Resolved`, `Rejected` | The progress of a Report from submission through triage to resolution or rejection. |
| `Urgency` | `Low`, `Normal`, `High`, `Unsure` | The priority indicated for a Report. Unsure records that the submitting StaffMember could not assess it. |

---

## Relationships

| From | Relationship | To | Cardinality |
| --- | --- | --- | --- |
| `Report` | describes | `Snag` | 1 |
| `Report` | was submitted by | `StaffMember` | 1 |
| `Report` | records | `Location` | 1 |
| `Location` | is within | `Site` | 1 |
| `Report` | contains | `ReportPhoto` | 0..3 |
| `Report` | has | `ReportNote` | 0..many |
| `Report` | was rejected as a duplicate of | `Report` | 0..1 |
| `ReportEditLock` | reserves | `Report` | 1 |
| `ReportEditLock` | is held by | `MaintenanceEngineer` | 1 |
| `StatusNotification` | concerns | `Report` | 1 |

---

## Business Rules & Invariants

- **`Report`** — A submitted Report has a non-blank description, one to three ReportPhotos, or both. A Report never has more than three ReportPhotos.
- **`Report`** — A failed photo attachment leaves the other Report details and all existing ReportPhotos intact.
- **`Report`** — A Report starts in Submitted. Triaged, InProgress, Resolved and Rejected follow the allowed ReportStatus transitions.
- **`Report`** — A closed Report includes an explanation visible to the submitting StaffMember. The MaintenanceEngineer supplies the explanation for Resolved and for Rejected closures other than duplicates.
- **`Report`** — A Report rejected as a duplicate references a different, earlier Report. The duplicate reason supplies the standard closure explanation without requiring free text. Both Reports and their submitted evidence are retained. The reference is visible only to MaintenanceEngineer users.
- **`Report`** — An edited submission can proceed only after SnagList confirms that the interrupted original attempt did not create a Report. If the original attempt created a Report, recovery returns its original ReportNumber and preserves its submitted details.
- **`Report`** — A refused ReportStatus transition leaves the saved Report and its associated information unchanged.
- **`Report`** — The submitting StaffMember can see their own Report. A MaintenanceEngineer can see Reports across all Sites.
- **`MaintenanceEngineer`** — The desktop maintenance application and its protected functions require the MaintenanceEngineer role. A StaffMember role alone grants access only to staff functions.
- **`StaffMember`** — Access to any protected SnagList function requires an authenticated identity with the StaffMember or MaintenanceEngineer role.
- **`ReportNote`** — A ReportNote becomes visible to the submitting StaffMember only after the MaintenanceEngineer successfully saves it. A cancellation or refused save leaves it unpublished.
- **`ReportEditLock`** — A Report has at most one active ReportEditLock, even when competing editing sessions belong to the same MaintenanceEngineer. Only the session holding that lock can save maintenance changes or publish a ReportNote. Authorised readers can still view the last saved Report.
- **`ReportEditLock`** — A ReportEditLock ends on successful save, explicit cancellation or five minutes of editing inactivity. Changing an edit field or choosing to continue before expiry restarts the inactivity period.
- **`ReportEditLock`** — An expired editing session cannot save, even if no subsequent session has opened or changed the Report. Saving again requires a fresh, active ReportEditLock.
- **`StatusNotification`** — Each successful ReportStatus change after submission creates one StatusNotification for the StaffMember who submitted the Report.
- **`ReportNumber`** — Different Reports have different ReportNumbers, and a Report keeps its original ReportNumber.
- **`ReportStatus`** — Submitted can become Triaged or Rejected. Triaged can become InProgress, Resolved or Rejected. InProgress can become Resolved or Rejected. Resolved and Rejected are terminal.
- **`Urgency`** — Before submission, the StaffMember explicitly chooses Low, Normal, High or Unsure. A draft Report starts with no Urgency selected.
- **`Urgency`** — A Report must have Low, Normal or High Urgency before it can become Triaged.
