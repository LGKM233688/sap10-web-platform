---
name: sap10-web-platform
status: backlog
created: 2025-09-07T17:26:37Z
progress: 0%
prd: .claude/prds/sap10-web-platform.md
github: https://github.com/LGKM233688/sap10-web-platform/issues/1
---

# Epic: SAP10 Web Platform

## Overview
Implement a production-grade SAP10.2 energy assessment platform using a pragmatic monolithic architecture with async processing. Focus on rapid MVP delivery by leveraging existing libraries and services rather than building custom solutions. Prioritize core functionality (parsing, calculation, reporting) with simplified multi-tenancy.

## Architecture Decisions

### Simplification Strategy
- **Monolithic First:** Single Flask application with Celery workers instead of microservices
- **Leverage Existing Tools:** Use pandas for Excel parsing, python-docx for reports, existing SAP calculation libraries
- **Progressive Enhancement:** Start with file uploads, add AI parsing later
- **Template-Based Forms:** Use Jinja2 + HTMX for rapid form development instead of React initially

### Technology Choices
- **Backend:** Flask + SQLAlchemy (simpler than FastAPI for team familiarity)
- **Frontend:** Jinja2 + HTMX + Alpine.js (faster initial development than Next.js)
- **Storage:** PostgreSQL + local filesystem (defer S3 to production)
- **Queue:** Redis + Celery (proven async processing)
- **Parsing:** pandas + openpyxl (Excel), pdfplumber (PDF), python-docx (Word)
- **RAG:** Defer to Phase 2 - start with simple keyword search

### Design Patterns
- **Repository Pattern:** Abstract database operations
- **Service Layer:** Business logic separation
- **Factory Pattern:** Parser selection based on file type
- **Strategy Pattern:** Calculation engine variants

## Technical Approach

### Frontend Components
- **Form Wizard:** Multi-step tabbed form using HTMX partial updates
- **File Upload:** Dropzone.js with progress indicators
- **Data Tables:** DataTables.js for project/report listings
- **Charts:** Chart.js for energy/carbon visualizations
- **Template Engine:** Jinja2 with component macros

### Backend Services
- **Core Services:**
  - `ParserService`: Unified interface for all file types
  - `ValidationService`: SAP10 field validation rules
  - `CalculationService`: Simplified SAP10 calculations
  - `ReportService`: DOCX generation with python-docx
  
- **API Endpoints:**
  - `/api/upload` - File upload and queuing
  - `/api/parse/{task_id}` - Parse status/results
  - `/api/calculate` - Run calculations
  - `/api/scenarios` - Manage A/B/C comparisons
  - `/api/reports/generate` - Queue report generation

### Infrastructure
- **Deployment:** Docker Compose for development, single VPS for MVP
- **Scaling:** Vertical scaling initially, horizontal worker scaling later
- **Monitoring:** Sentry for errors, simple Prometheus metrics
- **File Storage:** Local filesystem with cleanup cron job

## Implementation Strategy

### Development Phases
1. **Core Engine (Week 1-2):** Parser framework, validation rules, calculation engine
2. **Data Pipeline (Week 2-3):** File upload, Excel/CSV parsing, form wizard
3. **Report Generation (Week 3-4):** DOCX templates, chart generation, export
4. **Scenarios & UI (Week 4-5):** A/B/C comparison, results dashboard
5. **Auth & Multi-tenancy (Week 5-6):** User management, organization isolation
6. **Polish & Testing (Week 6-7):** Error handling, performance, documentation

### Risk Mitigation
- **Complexity:** Start with Excel/CSV only, add PDF/Word later
- **Calculation Accuracy:** Use existing SAP calculation library if available
- **Report Generation:** Pre-built DOCX templates with simple variable substitution
- **Performance:** Implement caching for calculations and parsed data

### Testing Approach
- Unit tests for parsers and calculations
- Integration tests for file upload pipeline
- Snapshot testing for report generation
- Manual testing for form validation

## Task Breakdown Preview

High-level task categories (limited to essential functionality):

- [ ] **Task 1: Database & Auth Setup** - PostgreSQL schema, Flask-Login, basic user/org models
- [ ] **Task 2: File Upload Pipeline** - Upload endpoint, file validation, storage service
- [ ] **Task 3: Excel/CSV Parser** - pandas-based parsing with column mapping and unit conversion
- [ ] **Task 4: Validation Engine** - SAP10 field rules, range checks, dependency validation
- [ ] **Task 5: Calculation Service** - Core SAP10 calculations (DER/TER, DFEE/TFEE, carbon)
- [ ] **Task 6: Form Wizard** - Multi-tab form with HTMX, field validation, draft saving
- [ ] **Task 7: Scenario Management** - A/B/C parameter sets, comparison logic
- [ ] **Task 8: Report Generator** - DOCX template engine, chart embedding, PDF export
- [ ] **Task 9: Results Dashboard** - Project listing, scenario comparison view, export controls
- [ ] **Task 10: Production Readiness** - Error handling, logging, basic monitoring, deployment

## Dependencies

### External Service Dependencies
- PostgreSQL database
- Redis for queue/cache
- LibreOffice for PDF conversion (headless mode)

### Library Dependencies
- Flask ecosystem (Flask-Login, Flask-SQLAlchemy, Flask-WTF)
- pandas, openpyxl for data processing
- python-docx for report generation
- Celery for async processing
- Chart.js or matplotlib for visualizations

### Prerequisite Work
- Development environment setup
- Database provisioning
- Redis installation
- Docker configuration

## Success Criteria (Technical)

### Performance Benchmarks
- Excel parsing: <5 seconds for 100-row file
- Calculation: <2 seconds for single scenario
- Report generation: <30 seconds for standard report
- Form validation: <200ms response time

### Quality Gates
- 80% test coverage for core services
- All user inputs validated and sanitized
- Error messages user-friendly and actionable
- Audit log for all data modifications

### Acceptance Criteria
- Successfully parse 95% of standard Excel templates
- Calculate results within 0.1% of reference implementation
- Generate reports matching brand templates
- Support 10 concurrent users without degradation

## Estimated Effort

### Overall Timeline
- **Total Duration:** 7 weeks (simplified from 8-10)
- **Team Size:** 2 developers
- **MVP Delivery:** Week 5 (basic functionality)
- **Production Ready:** Week 7

### Resource Requirements
- 2 full-stack developers
- 1 part-time DevOps support (deployment)
- Access to SAP10 calculation reference

### Critical Path Items
1. Excel parser and validation (Week 1-2)
2. Calculation engine (Week 2-3)
3. Report generation (Week 3-4)
4. Form wizard completion (Week 4-5)

## Tasks Created
- [ ] #2 - Database & Auth Setup (parallel: true)
- [ ] #3 - File Upload Pipeline (parallel: false)
- [ ] #4 - Excel/CSV Parser (parallel: false)  
- [ ] #5 - Validation Engine (parallel: false)
- [ ] #6 - Calculation Service (parallel: false)
- [ ] #7 - Form Wizard (parallel: false)
- [ ] #8 - Scenario Management (parallel: false)
- [ ] #9 - Report Generator (parallel: false)
- [ ] #10 - Results Dashboard (parallel: false)
- [ ] #11 - Production Readiness (parallel: true)

Total tasks: 10
Parallel tasks: 2
Sequential tasks: 8
Estimated total effort: 200-260 hours
