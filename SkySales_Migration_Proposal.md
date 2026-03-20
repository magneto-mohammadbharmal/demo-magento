# Migration Proposal

## Adobe Commerce Cloud (Enterprise Edition) → Magento Open Source

**Detailed Migration, Infrastructure & Engineering Execution Plan**

---

| | |
|---|---|
| **Prepared by** | Magneto IT Solutions |
| **Prepared for** | Skysales Platform |
| **Document Type** | Technical & Commercial Proposal |
| **Version** | 1.0 |
| **Date** | March 2026 |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Scope & Objectives](#2-scope--objectives)
3. [Migration Complexity Overview](#3-migration-complexity-overview)
4. [Data Migration Plan](#4-data-migration-plan)
5. [Custom Module Migration Plan](#5-custom-module-migration-plan)
6. [Third-Party Extension Migration Plan](#6-third-party-extension-migration-plan)
7. [Adobe Cloud Feature Replacement Strategy](#7-adobe-cloud-feature-replacement-strategy)
8. [SEO Migration Strategy](#8-seo-migration-strategy)
9. [Execution Phases & Timeline](#9-execution-phases--timeline)
10. [Hosting Architecture](#10-hosting-architecture)
11. [Commercial Model](#11-commercial-model)
12. [Terms & Assumptions](#12-terms--assumptions)

---

## 1. Executive Summary

The Skysales platform currently operates on **Adobe Commerce Cloud (Enterprise Edition)**. While enterprise-grade, this environment introduces high recurring licensing costs, SaaS dependency (Live Search, cloud stack), limited infrastructure flexibility, and over-provisioned architecture for current business scale.

**Magneto IT Solutions** proposes a controlled transition to **Magento Open Source** that will:

- Eliminate Adobe Commerce licensing costs
- Retain all critical business workflows and transactional history
- Preserve SEO ranking and organic traffic
- Implement cost-efficient, scalable cloud infrastructure on GCP

> **Important:** This initiative is a **platform downgrade + architecture rebuild + data transformation** exercise — not a simple migration.

---

## 2. Scope & Objectives

### In Scope

| Area | Description |
|---|---|
| Platform Migration | Adobe Commerce Cloud → Magento Open Source |
| Data Migration | Customers, Orders, Products, Attributes, CMS |
| Custom Module Migration | 30+ custom modules — audit, refactor, port |
| Third-Party Extensions | Compatibility audit, re-licensing, replacement |
| Search Replacement | Adobe Live Search → Self-hosted Meilisearch |
| RMA Replacement | Enterprise RMA → Custom CE RMA module |
| SEO Migration | URL redirects, metadata, structured data |
| Infrastructure Setup | GCP-based hosting with HA, CDN, DR |
| Integration Testing | Microsoft 365, Omniful (fulfillment & logistics) |

### Key Objectives

1. **Zero data loss** — complete migration of all business-critical records
2. **Business continuity** — all checkout, payment, and fulfillment workflows operational
3. **SEO preservation** — maintain organic traffic and search rankings
4. **Cost optimization** — significant reduction in total platform operating cost

---

## 3. Migration Complexity Overview

This migration spans multiple high-risk engineering domains:

| Domain | Complexity | Key Risks |
|---|---|---|
| Platform Downgrade | High | Schema restructuring, EE module removal, feature dependency chains |
| Database Transformation | High | Structural downgrade, referential integrity, iterative validation |
| Custom Modules (30+) | High | EE API dependencies, data model coupling, workflow redesign |
| Third-Party Extensions | Medium–High | Compatibility gaps, re-licensing, configuration redesign |
| Search Architecture | Medium | Index redesign, relevance tuning, performance benchmarking |
| SEO Migration | Medium | URL structure changes, large catalog, ranking dependency |
| Integrations (M365, Omniful) | Medium | Endpoint validation, API contract verification, data sync |

---

## 4. Data Migration Plan

### 4.1 Data Scope

| Entity | Records | Key Considerations |
|---|---|---|
| Customers | 88,552 | Profiles, addresses, custom attributes, consent data |
| Customer Attributes | 18 | Schema compatibility validation |
| Orders | 3,042 | Status lifecycle, payment, shipment, credit memos |
| Products | 7,007 | Categories, inventory, SEO metadata, media |
| Product Attributes | 132 | EE-only attribute removal, CE reconfiguration |
| Product Attribute Sets | 10 | Frontend dependency validation |

### 4.2 Migration Methodology

| Phase | Activities |
|---|---|
| **Schema Mapping** | Identify EE vs CE schema differences; create transformation rules |
| **Trial Migration** | Execute on staging dataset; identify data inconsistencies |
| **Iterative Refinement** | Adjust scripts; re-validate data integrity |
| **Final Execution** | Production migration with full validation checks |

### 4.3 Validation Strategy

- Record count validation per entity
- Random sampling verification
- Functional testing (checkout, login, catalog browsing)
- Integration testing (Omniful, M365)
- Reporting continuity validation

### 4.4 Risk Mitigation

Risks include enterprise schema dependencies, custom attribute conflicts, integration data mismatch, and order lifecycle mapping issues. These are mitigated through **iterative migration rehearsals**, **validation checkpoints**, and a **controlled go-live process**.

---

## 5. Custom Module Migration Plan

### 5.1 Migration Strategy Classification

| Strategy | Description |
|---|---|
| **Direct Migration** | Module migrates with minimal changes |
| **Refactor** | Module references Enterprise functionality — requires code changes |
| **Validation** | Business requirement confirmation needed before migration |
| **Decommission** | Module not required in new architecture |

### 5.2 Module Migration Summary

#### Core Business & Integrations

| Module | Strategy | Notes |
|---|---|---|
| Magneto_BrandSalesReport | Refactor | Email reporting logic revalidation |
| Magneto_CodeAuditSecurity | Direct | Minimal platform dependency |
| Magneto_NationalShortAddress | Direct | Required for Omniful integration |
| Magneto_SaudiNewCurrency | Direct | Localization compliance |
| Skysales_MSDIntegration | Refactor | ERP integration revalidation with CE data model |
| Skysales_Omniful | Refactor | Credit memo & refund flow dependency |
| Skysales_Sales | Refactor | Integration event validation |

#### Checkout & Payment

| Module | Strategy | Notes |
|---|---|---|
| Skysales_CashOnDeliveryControl | Direct | Independent of EE |
| Skysales_Payment | Direct | Grid display logic |
| Skysales_CheckoutCom | Decommission | Not currently used |
| Skysales_CartAttributes | Direct | Custom attribute persistence |
| Skysales_SocialLogin | Direct | UI reposition logic |

#### Catalog, Localization & SEO

| Module | Strategy | Notes |
|---|---|---|
| Skysales_AddSortOptions | Direct | PLP customization |
| Skysales_Brands | Direct | Catalog filtering |
| Skysales_CategoryAttribute | Direct | Attribute extension |
| Skysales_DiscountsCategoryAssignment | Refactor | Cron discount logic validation |
| Skysales_CityDistrict | Direct | Address model extension |
| Skysales_TelephoneCountryCode | Direct | Address data persistence |
| Skysales_Theme | Direct | RTL/LTR handling |
| Skysales_SeoTags | Refactor | Canonical tag logic revalidation |
| Skysales_StructuredData | Refactor | Schema markup validation |
| Skysales_GoogleTagManager | Direct | Integration layer |

#### Reporting, Security & CMS

| Module | Strategy | Notes |
|---|---|---|
| Skysales_Reports | Direct | Export logic |
| Skysales_XtentoCustom | Refactor | Product feed & surcharge dependency |
| Skysales_SecuritiConsentApi | Refactor | Consent workflow validation |
| Sqli_Csp | Direct | CSP whitelist management |
| Sqli_PageBuilder | Refactor | PageBuilder compatibility |
| Sqli_PageBuilderAccordion | Refactor | UI component migration |
| Redbox_Install | Direct | CMS content patch |

#### Requires Business Validation

| Module | Strategy | Notes |
|---|---|---|
| Skysales_OrderMigration | Validation | Historical purpose unclear |
| Skysales_ScanAndBuy | Validation | Business requirement confirmation needed |

#### Decommission

| Module | Action |
|---|---|
| Skysales_MoEngageIntegration | Decommission |

---

## 6. Third-Party Extension Migration Plan

### 6.1 Extension Migration Summary

#### Core Commerce (Amasty Stack)

| Extension | Strategy | License Required |
|---|---|---|
| Amasty_Label | Direct | Yes |
| Amasty_Payrestriction | Direct | Yes |
| Amasty_Promo | Direct | Yes |
| Amasty_RulesPro | Direct | Yes |
| Amasty_ShopByBrand | Direct | Yes |
| Amasty_SocialLoginLite | Direct | Yes |

#### Hyvä Ecosystem

| Extension | Strategy | License Required |
|---|---|---|
| Hyva_Theme, Email, GraphqlTokens, GraphqlViewModel, ThemeFallback, LumaCheckout, SnowdogMenu, CmsTailwindJit, CompatModuleFallback | Direct | Yes |
| Hyva_Rma | Replace (EE RMA) | Yes |
| Hyva_MagentoLiveSearch, LiveSearchMetrics, DataServices | **Remove** | N/A (SaaS) |

#### Payment Extensions

| Extension | Strategy | License |
|---|---|---|
| Hyperpay_Extension | Direct | No |
| Tabby_Checkout | Direct | No |
| Fooman_Surcharge | Direct | Yes |
| Mollie_Payment | Decommission | — |
| CheckoutCom_Magento2 | Decommission | — |

#### Export, Analytics & UX

| Extension | Strategy | License |
|---|---|---|
| Xtento_PdfCustomizer, ProductExport, OrderExport | Direct | Yes |
| Omniful_Integration | Direct | No |
| Yireo_GoogleTagManager2, CspUtilities | Direct | No |
| Snowdog_Menu | Direct | No |
| Meetanshi_ImportExportNewsletter | Direct | Yes |

### 6.2 Estimated License Costs (Client-Procured)

| Vendor | Modules | Est. Cost (USD) |
|---|---|---|
| Amasty | 6 modules | ~1,364 |
| Fooman | 1 module | 129 |
| Xtento | 3 modules | ~517 |
| Meetanshi | 1 module | 19 |
| Hyvä | Theme ecosystem | Vendor quote required |
| **Total** | | **~2,000 – 3,500** (excl. Hyvä) |

> **Note:** Third-party extension licensing cost is **not included** in migration cost and must be procured by the client.

---

## 7. Adobe Cloud Feature Replacement Strategy

### 7.1 RMA (Return Merchandise Authorization)

| Aspect | Detail |
|---|---|
| **Current State** | Adobe Commerce Enterprise RMA module (enterprise schema, custom workflow states, cloud dependency) |
| **Challenge** | Magento Open Source has no native RMA functionality |
| **Proposed Solution** | Custom RMA extension developed for CE — schema aligned to existing Adobe RMA tables, migration scripts for historical data, workflow state replication, Omniful integration |
| **Complexity** | **High** — reverse engineering EE schema, data relationship preservation, UI recreation |

### 7.2 Live Search → Meilisearch

| Aspect | Detail |
|---|---|
| **Current State** | Adobe Live Search (SaaS) — external indexing, AI-driven relevance, cloud-managed |
| **Challenge** | Not supported on Magento Open Source |
| **Proposed Solution** | **Meilisearch** — self-hosted, deployed within GCC region infrastructure, Magento integration via connector layer |
| **Benefits** | No SaaS licensing, data residency compliance, performance tuning flexibility, infrastructure ownership |
| **Complexity** | **Medium** — attribute indexing redesign, relevance tuning, performance benchmarking |

> A **search requirement workshop** will be conducted to align the implementation with business expectations before finalizing.

---

## 8. SEO Migration Strategy

SEO risk is significant due to potential URL structure changes, large catalog size, and organic ranking dependency.

| Activity | Description |
|---|---|
| **Redirect Mapping** | Bulk 301 redirect mapping for all existing URLs |
| **Metadata Preservation** | Title, description, and keyword migration per page/product |
| **Structured Data Validation** | Schema.org markup verification post-migration |
| **Sitemap Regeneration** | Fresh XML sitemap generation and submission |
| **Re-indexing Monitoring** | Google Search Console monitoring for crawl and index health |

---

## 9. Execution Phases & Timeline

### Phase Breakdown

| Phase | Activities | Deliverables |
|---|---|---|
| **Phase 1** — Analysis | Enterprise module inventory, dependency mapping, replacement strategy, SEO audit, integration review | Module compatibility matrix, migration blueprint |
| **Phase 2** — Environment Build | Fresh CE setup, Composer restructuring, extension installation, custom module porting, theme validation | Functional CE baseline environment |
| **Phase 3** — Data Migration | Schema mapping, trial migration, iterative refinement, final production migration | Complete business data continuity |
| **Phase 4** — Code Refactoring | Custom extension audit & migration, third-party compatibility validation, functional stabilization | Stabilized codebase on CE |
| **Phase 5** — SEO Migration | Redirect implementation, metadata migration, schema validation, sitemap generation | SEO continuity assurance |
| **Phase 6** — Testing & Go-Live | Functional testing, integration testing, performance validation, cutover execution, post-go-live monitoring | Production launch |

### Estimated Timeline

| Metric | Value |
|---|---|
| **Duration** | 5 – 7 Weeks |
| **Total Effort** | 56 Man-Days (448 Engineering Hours) |

---

## 10. Hosting Architecture

The proposed GCP-based infrastructure includes:

| Component | Description |
|---|---|
| **Application Nodes** | Scalable compute instances |
| **Database** | Managed MySQL with High Availability |
| **Caching** | Redis caching layer |
| **Search** | Dedicated Meilisearch node |
| **CDN** | Content delivery acceleration |
| **Media Storage** | GCS object storage |
| **Disaster Recovery** | Cross-region DR replica |
| **Backup** | Automated backup storage |

> Detailed infrastructure specification is available in the supplementary document: *SkySales_MigrationProposal_GCP.docx*

---

## 11. Commercial Model

### 11.1 One-Time Costs

| Cost Component | Calculation | Amount (USD) |
|---|---|---|
| Development & Migration | 448 hrs × $28/hr | **12,544** |
| Infrastructure Setup (GCP) | One-time | **600** |
| Extension Procurement (Client) | Estimated | **~3,000** |
| **Total One-Time Cost** | | **~16,144** |

### 11.2 Recurring Monthly Costs

| Cost Component | Amount (USD/Month) |
|---|---|
| Magneto Managed Infrastructure Support | **500** |
| GCP Infrastructure (billed by Google) | **600 – 800** |
| **Total Monthly Cost** | **1,100 – 1,300** |

> GCP cost includes: Compute, DB HA, Redis, Search node, CDN, Backup storage, DR replica.

### 11.3 Cost Comparison Summary

| | Adobe Commerce Cloud (Current) | Magento Open Source (Proposed) |
|---|---|---|
| Platform Licensing | High recurring cost | **$0** |
| Infrastructure | Adobe-managed (limited control) | GCP self-managed (~$600–800/mo) |
| Managed Support | Included in license | $500/mo |
| **Monthly Operating Cost** | Significantly higher | **~$1,100 – $1,300/mo** |

---

## 12. Terms & Assumptions

### Assumptions

1. Client will provide access to Adobe Commerce Cloud environment for data extraction
2. Third-party extension licenses will be procured by the client separately
3. Hyvä theme license pricing to be confirmed with vendor
4. Business validation for flagged modules will be completed during Phase 1
5. Search requirement workshop will be scheduled during Phase 2
6. Final GCP cost depends on actual resource utilization post-optimization

### Exclusions

- Third-party extension license procurement costs
- Any new feature development not related to migration
- Ongoing post-migration feature enhancements
- Content creation or copywriting

### Acceptance

This proposal is valid for **30 days** from the date of issue. Engagement commencement is subject to mutual agreement on scope, timeline, and commercial terms.

---

**Magneto IT Solutions**
*Enabling Scalable Commerce*

---
