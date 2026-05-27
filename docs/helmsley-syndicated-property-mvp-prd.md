# Helmsley Group Syndicated Property Platform - MVP PRD

## 1. Purpose

Build an internal web application for Helmsley Group to manage syndicated property investments from property setup through investor holdings, compliance documentation, distributions, and ongoing asset management.

The MVP should help the team replace spreadsheets, shared folders, and ad hoc communications with a controlled operational system. The first release is internal-admin focused. An investor-facing portal is a later phase.

## 2. Product Context

Helmsley Group offers syndicated commercial property investment opportunities, including property-specific returns, fractional participation, tenant and lease information, and asset management oversight. Public materials indicate that opportunities are aimed at qualifying investors and include explicit risk and eligibility messaging.

The application should therefore be designed as an investment operations platform with strong auditability, document control, investor classification records, and role-based permissions.

## 3. MVP Goals

- Maintain a single source of truth for syndicated properties, syndicates, investors, holdings, documents, and distributions.
- Give the Helmsley team a clear dashboard of active properties, committed capital, pending compliance tasks, and upcoming distribution work.
- Track investor eligibility/classification and key onboarding documents.
- Manage cap tables and ownership percentages per syndicated property.
- Record and review tenant, lease, valuation, yield, and asset-management details.
- Support periodic distribution calculations and payment status tracking.
- Preserve a basic audit trail for important changes.

## 4. Non-Goals For MVP

- Public marketing website.
- Full investor self-service portal.
- Automated bank payments.
- Automated accounting reconciliation.
- FCA compliance decisioning or legal advice.
- Open-ended CRM replacement.
- Property acquisition underwriting engine.
- Native mobile app.

## 5. Primary Users

### Investment Operations Admin
Responsible for maintaining investor records, documents, holdings, distribution runs, and task follow-up.

### Investment Manager
Responsible for reviewing property performance, syndicate status, investor commitments, lease data, and investment reporting.

### Director / Senior Reviewer
Needs executive-level visibility across assets under management, risk items, capital raised, and pending approvals.

### Compliance / Document Reviewer
Checks investor classification, signed documents, risk acknowledgements, and missing evidence.

## 6. Core MVP Workflows

### 6.1 Create A Property Opportunity
1. Admin creates a property record.
2. Admin adds address, sector, status, target raise, forecast yield, purchase price, and key dates.
3. Admin uploads core documents.
4. Investment manager adds tenant and lease information.
5. Property becomes available for syndicate allocation.

### 6.2 Onboard An Investor
1. Admin creates an investor profile.
2. Admin records investor type, contact details, and classification status.
3. Admin uploads or records required onboarding documents.
4. Reviewer marks classification and documents as approved, pending, expired, or rejected.
5. Investor becomes eligible for allocation to a syndicate.

### 6.3 Record A Holding
1. Admin opens a property syndicate.
2. Admin adds an investor commitment or subscription.
3. System calculates ownership percentage from amount committed against total syndicated capital.
4. Admin records subscription documents and payment status.
5. Holding appears in the property cap table and investor profile.

### 6.4 Manage Distributions
1. Admin creates a distribution run for a property and period.
2. System displays eligible holdings and calculated amounts.
3. Admin can adjust amounts with reason codes.
4. Reviewer approves the run.
5. Admin marks payments as scheduled, paid, failed, or held.
6. Distribution records appear against property and investor histories.

### 6.5 Monitor Compliance Tasks
1. Dashboard highlights missing documents, expired classifications, unsigned acknowledgements, and incomplete holdings.
2. Admin opens the compliance queue.
3. Admin updates statuses, assigns owners, and records follow-up notes.
4. All status changes are written to the audit log.

## 7. MVP Functional Requirements

### Dashboard
- Show active syndicated properties.
- Show total committed capital.
- Show number of investors.
- Show pending compliance items.
- Show upcoming distribution runs.
- Show recent activity.

### Properties
- Create, edit, archive property records.
- Track property name, address, sector, lifecycle status, acquisition date, purchase price, target raise, committed capital, forecast yield, and current valuation.
- Display tenant and lease summaries.
- Display syndicate cap table.
- Display documents attached to the property.
- Display distribution history.
- Display asset-management notes.

### Investors
- Create, edit, archive investor records.
- Track investor name, entity type, contact details, address, classification type, classification status, review date, and next review date.
- Display holdings across all properties.
- Display documents and communications.
- Flag missing, expired, or rejected documentation.

### Syndicates And Holdings
- Create a syndicate per property.
- Add investor commitments and confirmed holdings.
- Track amount committed, amount received, ownership percentage, subscription date, payment status, and document status.
- Show cap table totals and warnings for over-allocation or missing data.

### Documents
- Attach documents to properties, investors, holdings, and distribution runs.
- Track document type, owner, status, upload date, expiry date, and version.
- Support statuses: draft, pending review, approved, rejected, expired.
- Require a rejection or adjustment reason where relevant.

### Distributions
- Create distribution runs by property and period.
- Calculate draft distribution amounts from ownership percentages.
- Allow manual adjustment with reason.
- Track approval and payment status.
- Export a payment summary as CSV in a later iteration; for MVP wireframe, show the action.

### Tasks And Activity
- Create manual tasks linked to properties, investors, or documents.
- Assign task owner, due date, priority, and status.
- Show recent activity feed with important changes.

### Roles And Permissions
- Admin: manage all records.
- Manager: manage properties, syndicates, distributions, and reports.
- Reviewer: approve compliance documents and distribution runs.
- Read-only: view dashboards and records.

### Audit Log
- Record create, update, approve, reject, archive, and delete-like actions.
- Include actor, timestamp, entity, previous status, new status, and reason where applicable.

## 8. Suggested Data Model

### Investor
- id
- displayName
- legalName
- entityType
- primaryContact
- email
- phone
- address
- classificationType
- classificationStatus
- classificationReviewedAt
- classificationExpiresAt
- onboardingStatus
- notes

### Property
- id
- name
- address
- city
- sector
- lifecycleStatus
- acquisitionDate
- purchasePrice
- targetRaise
- committedCapital
- forecastYield
- currentValuation
- assetManager
- notes

### Syndicate
- id
- propertyId
- status
- targetCapital
- committedCapital
- openedAt
- closedAt

### Holding
- id
- investorId
- syndicateId
- committedAmount
- receivedAmount
- ownershipPercentage
- subscriptionDate
- paymentStatus
- documentStatus

### Tenant
- id
- propertyId
- name
- leaseStart
- leaseEnd
- passingRent
- breakDate
- covenantNotes

### Document
- id
- ownerType
- ownerId
- documentType
- title
- version
- status
- uploadedAt
- expiresAt
- reviewedBy
- reviewedAt
- rejectionReason

### DistributionRun
- id
- propertyId
- periodStart
- periodEnd
- grossAmount
- netAmount
- status
- approvedBy
- approvedAt
- paidAt

### DistributionLine
- id
- distributionRunId
- holdingId
- investorId
- calculatedAmount
- adjustedAmount
- adjustmentReason
- paymentStatus

### Task
- id
- linkedEntityType
- linkedEntityId
- title
- owner
- dueDate
- priority
- status

### AuditLog
- id
- actorId
- action
- entityType
- entityId
- beforeSummary
- afterSummary
- reason
- createdAt

## 9. MVP Screens

- Dashboard
- Properties list
- Property detail
- Investor list
- Investor detail
- Compliance queue
- Distribution run
- Document library
- Audit log

## 10. Reporting Requirements

- Active properties report.
- Investor holdings report.
- Property cap table.
- Pending compliance report.
- Distribution payment report.
- Document expiry report.

## 11. Compliance And Risk Considerations

- Investor-facing features should not be launched until reviewed by legal/compliance advisers.
- The system should distinguish between operational records and regulated suitability decisions.
- Every investor classification and risk acknowledgement should be timestamped and versioned.
- Sensitive documents should use restricted access, encryption at rest, and signed download URLs.
- The product should support GDPR subject access, retention, and deletion workflows in a later phase.

## 12. Success Metrics

- 100% of active syndicated properties represented in the platform.
- 100% of active investors linked to at least one classification status.
- Reduction in manual spreadsheet-based cap table work.
- Distribution run preparation time reduced by at least 50%.
- No active holding without required document status visibility.
- Clear audit trail for all approvals and status changes.

## 13. Recommended Technical Direction

- Frontend: Next.js or React.
- Backend: Node.js/NestJS, Django, or Rails depending on team preference.
- Database: PostgreSQL.
- Auth: Role-based access control with SSO-ready architecture.
- Files: Object storage with private buckets and signed URLs.
- Audit: Append-only audit table.
- Deployment: UK/EU-friendly hosting with appropriate data processing agreements.

## 14. Suggested Delivery Plan

### Phase 1 - Discovery And Design
- Confirm workflows with Helmsley stakeholders.
- Validate compliance requirements.
- Review current spreadsheets and document templates.
- Approve MVP information architecture and wireframes.

### Phase 2 - Internal MVP
- Build authentication and roles.
- Build properties, investors, syndicates, holdings, documents, and dashboard.
- Add compliance queue and audit logging.
- Add manual distribution runs.

### Phase 3 - Reporting And Operational Hardening
- Add CSV exports.
- Add document expiry reminders.
- Add improved activity feeds and task workflows.
- Add permission refinements and data retention controls.

### Phase 4 - Investor Portal Candidate
- Investor login.
- Holding summaries.
- Document access.
- Distribution statements.
- Secure messages.
- Compliance-reviewed onboarding flows.

