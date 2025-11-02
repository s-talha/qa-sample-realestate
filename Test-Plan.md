# Test Plan – Real Estate Web Application

## 1. Objective
Ensure core features of the real estate web app (listings, transactions, contacts, filters, reports, and settings) function as expected, are stable under regression testing, and meet usability and data integrity standards.

## 2. Scope
### In-Scope
- Property Listings (Create, Edit, Delete, View)
- Filters and Search
- Transactions (Add, Edit, Export)
- Contacts Management
- Tasks & Notifications
- Reports
- Settings (User Preferences, Profile, Roles)

### Out of Scope
- Mobile testing (desktop browsers only)
- Third-party integrations not currently accessible

## 3. Test Environment
| Item | Description |
|------|--------------|
| OS | Windows 11, macOS Sonoma |
| Browsers | Chrome (main), Firefox, Edge |
| Test Data | Dummy property listings, sample users |
| Tools | GitHub (for issues), Google Docs/Markdown (for documentation) |

## 4. Testing Types
- **Exploratory Testing** – To understand app behavior and discover edge cases.
- **Functional Testing** – Verifying all features meet acceptance criteria.
- **Regression Testing** – After each bug fix or feature update.
- **UI/UX Testing** – Checking alignment, responsiveness, and navigation flow.

## 5. Test Approach
1. Explore the app without documentation to map user flow.
2. Document questions and unclear areas for clarification.
3. Prepare test cases around high-impact modules (Listings, Transactions, Filters).
4. Log defects in GitHub with:
   - Title  
   - Steps to Reproduce  
   - Expected Result  
   - Actual Result  
   - Screenshot or screen recording link  

## 6. Deliverables
- Week 1: Comprehensive Test Plan (this document)
- Ongoing: GitHub Bug Reports with Screenshots
- End: Regression Summary Report + Test Coverage Overview

## 7. Risk & Mitigation
| Risk | Mitigation |
|------|-------------|
| Limited documentation | Conduct exploratory sessions early |
| Tight deadlines | Prioritize high-impact test cases first |
| Frequent updates | Maintain regression checklist and version tags |

## 8. Reporting
Daily or alternate-day updates summarizing:
- Number of tests executed
- Bugs logged and fixed
- Outstanding issues or blockers
