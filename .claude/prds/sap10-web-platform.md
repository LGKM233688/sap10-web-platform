---
name: sap10-web-platform
description: Production-grade SAP10 web application for energy assessments with multi-scenario analysis and compliance reporting
status: backlog
created: 2025-09-07T17:23:19Z
---

# PRD: SAP10 Web Platform

## Executive Summary

A production-grade web application for SAP10.2 energy assessments that accelerates report generation from 4-8 hours to under 60 seconds. The platform supports multiple input methods, scenario comparison, compliance checking, and professional report generation while maintaining full audit trails and organizational management capabilities. This tool generates planning/strategy drafts and technical support documents; certification lodgement still relies on third-party outputs (Elmhurst/Stroma/NHER) with XML/CSV import support.

## Problem Statement

### Current Challenges
- Manual report creation takes 4-8 hours per assessment (data integration → validation → calculation → documentation)
- Inconsistent formatting and calculations across different assessors
- Difficulty comparing multiple design scenarios (A/B/C) and their cost impacts
- Manual policy compliance checking against local planning requirements
- Limited traceability and audit trails for regulatory submissions
- No centralized organizational knowledge management

### Why Now
- Increasing regulatory requirements for energy assessments in planning applications
- Growing demand for rapid turnaround on multiple scenario comparisons
- Need for consistent, professional reporting across organizations
- Requirements for GDPR compliance and data governance
- Market demand for integrated workflow automation

## User Stories

### Primary Personas

#### Energy Assessor/Consultant
**Needs:** Efficient data entry, automatic validation, quick calculations, professional reports
**Journey:**
1. Upload building specifications (Excel/PDF/Word)
2. System auto-parses and validates data
3. Review and correct any flagged issues
4. Generate multiple scenarios for comparison
5. Export professional report with compliance check

**Pain Points Addressed:**
- Manual data transcription errors
- Time-consuming calculations
- Inconsistent report formatting
- Difficulty tracking evidence sources

#### Project Manager/Architect/Developer
**Needs:** Quick assessment reviews, scenario comparisons, exportable reports
**Journey:**
1. Upload project materials
2. View draft assessments
3. Compare design options
4. Export client-ready reports

**Pain Points Addressed:**
- Waiting for assessment turnaround
- Difficulty understanding technical results
- Limited visibility into compliance status

#### Organization Administrator
**Needs:** Team management, template control, audit compliance
**Journey:**
1. Manage team permissions
2. Configure organizational templates
3. Monitor project progress
4. Ensure compliance and audit readiness

**Pain Points Addressed:**
- Inconsistent team outputs
- Lack of centralized control
- Compliance tracking difficulties

## Requirements

### Functional Requirements

#### Data Input & Parsing
- **File Upload Support:** Excel/CSV/JSON/PDF/Word with batch processing
- **Hybrid Parsing:** Rule-based extraction with AI fallback for unstructured data
- **External Import:** Elmhurst/Stroma/NHER XML/CSV results integration
- **Manual Forms:** Complete SAP10 field set with Elmhurst-style tabbed interface
- **Unit Recognition:** Automatic unit conversion and alias mapping

#### Validation & Quality
- **Field Validation:** Required fields, range checks, unit compatibility
- **Contextual Rules:** Conditional requirements (e.g., MVHR requires heat recovery efficiency)
- **Default Strategies:** Part L limits and conservative fallback values
- **Evidence Management:** Source tracking with confidence levels

#### Calculation Engine
- **Simplified Engine:** Configurable coefficients with calibration support
- **Metrics:** DER/TER, DFEE/TFEE, Primary Energy, CO₂, kWh breakdown
- **Scenario Support:** A/B/C parameter sets with comparison visualization
- **Import Recognition:** Third-party XML/CSV results as authoritative values

#### Policy & Compliance (RAG)
- **Policy Database:** Local authority requirements by postcode
- **Vector Search:** Automatic policy retrieval and summarization
- **Compliance Checking:** Target vs actual comparison with improvement suggestions

#### Report Generation
- **Template System:** Branded templates with public/technical versions
- **Chapter Structure:** Executive Summary, Policy Context, Lean/Clean/Green analysis
- **Visualizations:** Energy/carbon charts, scenario comparisons, renewable contributions
- **Export Formats:** DOCX and PDF with watermarks and version tracking
- **AI Content:** Section-specific generation based on data (no fabricated numbers)

#### Organization & Permissions
- **Multi-tenancy:** Isolated organizations with data segregation
- **Role-Based Access:** Org Admin, Consultant, Viewer roles
- **Resource Permissions:** Project/report/file level ACLs
- **Audit Logging:** Complete action tracking with user/IP/timestamp

### Non-Functional Requirements

#### Performance
- Report generation in <60 seconds for standard projects
- 100-page PDF parsing without system failure
- Concurrent user support (100+ assessors)
- Real-time validation feedback (<200ms)

#### Security
- File whitelist and MIME validation
- Antivirus scanning hooks
- One-time download tokens
- Encrypted data at rest and in transit

#### Scalability
- Horizontal scaling for worker processes
- Queue-based async processing
- Object storage for file management
- Database connection pooling

#### Compliance
- GDPR data export/deletion capabilities
- 24-72 hour automatic file cleanup
- Audit trail preservation (7 years)
- Privacy field masking in logs

## Success Criteria

### Primary Metrics
- **Time Reduction:** 90% decrease in report generation time (4-8 hours → <1 hour)
- **Accuracy:** 99.5% calculation accuracy vs certified tools
- **Adoption:** 80% assessor adoption within 3 months
- **Satisfaction:** >4.5/5 user satisfaction score

### Secondary Metrics
- **Data Quality:** <5% manual correction rate after parsing
- **System Uptime:** 99.9% availability
- **Queue Performance:** <5 minute p95 processing time
- **Storage Efficiency:** Automatic cleanup achieving 80% storage reduction

## Constraints & Assumptions

### Technical Constraints
- Must integrate with existing Elmhurst/Stroma/NHER outputs
- Limited to SAP10.2 methodology (not SAP11 ready)
- Dependent on third-party AI APIs for extraction
- Browser compatibility: Chrome/Edge/Firefox latest 2 versions

### Resource Constraints
- Development team: 2-3 developers
- Timeline: 8-10 weeks to production
- Budget: Infrastructure costs <£500/month initially

### Assumptions
- Users have basic SAP10 knowledge
- Input documents follow industry standards
- Third-party certification tools remain available
- AI models maintain current accuracy levels

## Out of Scope

### Explicitly Not Building
- Certification lodgement system (remains with Elmhurst/Stroma/NHER)
- SAP11 calculations (future enhancement)
- Mobile native applications
- Direct PCDB database integration (Phase 2)
- BIM model import
- Real-time collaboration features
- Custom calculation methodologies
- Automated planning application submission

## Dependencies

### External Dependencies
- **AI Services:** OpenAI/Claude API availability
- **Storage:** S3/MinIO object storage
- **Certification Tools:** Elmhurst/Stroma/NHER XML schemas
- **Policy Sources:** Local authority planning portals

### Internal Dependencies
- **Database:** PostgreSQL setup and maintenance
- **Queue System:** Redis/Celery infrastructure
- **Document Generation:** LibreOffice/Pandoc for PDF conversion
- **Vector Database:** FAISS/PGVector for RAG

## Technical Architecture

### Core Stack
- **Backend:** Flask/FastAPI + Celery + SQLAlchemy
- **Frontend:** Next.js + Tailwind + shadcn/ui
- **Storage:** PostgreSQL + S3/MinIO
- **Cache/Queue:** Redis
- **AI/RAG:** OpenAI/Claude + FAISS/PGVector

### Service Architecture
- API layer for authentication and REST endpoints
- Worker processes for async parsing/calculation/generation
- Core domain services for business logic
- Infrastructure layer for storage/messaging/security

## Implementation Phases

### Phase 1: Foundation (Weeks 1-3)
- Backend scaffold and database models
- Basic parsing rules and form schema
- Simple calculation engine
- Basic DOCX generation
- Single tenant support

### Phase 2: Intelligence (Weeks 4-6)
- AI-assisted parsing
- RAG policy retrieval
- Scenario comparison engine
- Multi-tenancy and permissions
- Async report generation

### Phase 3: Production (Weeks 7-8)
- Performance optimization
- Security hardening
- Monitoring and alerting
- Cleanup automation
- External pilot testing

### Phase 4: Enhancement (Ongoing)
- XML import refinement
- Appendix K grid support
- PCDB integration
- Advanced analytics

## Risk Mitigation

### Technical Risks
- **AI Accuracy:** Implement confidence thresholds and manual review flags
- **Performance Bottlenecks:** Design for horizontal scaling from start
- **Data Loss:** Implement backup strategies and versioning

### Business Risks
- **User Adoption:** Provide training materials and migration support
- **Regulatory Changes:** Design flexible calculation engine for updates
- **Third-party Dependencies:** Implement fallback strategies for external services

## Appendices

### A. Data Model Schema
- organizations, users, projects, uploads, runs, policies, reports, templates

### B. API Endpoints
- Authentication, Upload, Parse, Calculate, Report, Policy, Admin endpoints

### C. Validation Rules
- Complete SAP10 field validation matrix

### D. Development Task Queue
- Detailed implementation tasks for development team