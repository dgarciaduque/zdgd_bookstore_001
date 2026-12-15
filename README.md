# Overview

This repository contains several RAP (RESTful Application Programming Model) Business Objects (BOs) that model, for training and demonstration purposes, the processes and business logic of a bookstore inventory management application. I use this made-up scenario to achieve the following goals:
1. Help other colleagues interested in learning how to design and implement BOs using RAP's framework, and expose these BOs via Fiori Element OData V4 applications and APIs.
2. Receive feedback, especially regarding points to improve or new features to try out, to help me become better at my job.
3. Try out some of the standard and advanced RAP features in the BTP ABAP Environment (Steampunk), for training purposes.
4. Use GitHub Copilot in combination with my experience as a senior ABAP and RAP developer, to produce more and better, trying out things that I will later use productively at my job.

## Business Objects

- **BookMasterData**: Root entity that represents the shared catalog of books that we can have in our bookstore inventory. Here, we define the title, author, language, etc. Only books that exist here can be added to bookstores.
- **Bookstore**: Root entity containing our bookstores.
  - **Book**: Bookstore's child entity, representing an inventory entry within a bookstore.

## Technical Overview
The following concepts are covered:
- Table Entities instead of classic DB tables and Entity Views.
- Simple Types instead of Data Elements and Domains.
- Managed Behavior Implementation: Transactional buffer handled by the RAP framework.
- BDEF Strict mode: Strict(2) behavior is a prerequisite for Clean Core Readiness, ensuring consistency and robustness.
- Draft handling: Work in progress is saved in dedicated table entities.
- Optimistic concurrency control: Exclusive lock happens at the time of saving, checking that the BO wasn't changed by a different user since we last read it. This prevents long-lived locks, thus eliminating one of the classic bottlenecks in SAP transactions.
- Instance and global authorization control.
- CRUD operations.
- Field control: Validations, managed and early numbering, static feature control.
- Validations on save and field changes.
- Nonstandard operations:
  - Static and instance actions, with flat and deep parameters. Use of Precheck to validate the input before reaching the transactional buffer.
  - Default Value Functions, to provide default values in the action parameter.
- UI Side Effects
- ABAP Unit Tests for all methods.
- SOLID principles.
- ABAP Design Patterns:
  - Architectural: MVC (Obligatory when using RAP).
  - Creational: Factory, Singleton.
  - Structural: Façade (Dedicated class for BO validation, used in multiple places).
- Coming soon:
  - Access Control
  - bgPF
  - RAP Local Events
  - Collaborative Draft
  - AMDP
  - Expose BOs as APIs, following the OpenAPI standards and publishing them in an API portal.
  - Native file upload


## Installation

**Prerequisites:** An SAP BTP Trial Account, a subscription to SAP BTP ABAP Environment (Steampunk) and an ADT ABAP Cloud Project connected to that environment.

1. In ADT, create a new ABAP package `ZDGD_BOOKSTORE_001`. **If the package already exists, abort the installation.**
2. Clone this repository with abapGit. When prompted, select the package you just created.
3. Activate all imported objects. If mass activation fails, activate the required dependencies individually, then retry mass activation.
4. Run class `ZDGD_POPULATE_BOOK_MASTER_DATA` to load the sample catalog.
5. Run class `ZDGD_POPULATE_BOOKSTORE` to load the sample stores and their inventory.
6. In ADT, open service binding `ZDGD_BOOKMASTERDATA_UI` and choose **Publish**. Repeat for `ZDGD_BOOKSTORE_UI`.
7. In each service binding, select the leading entity and choose **Preview**:

   | Application | Service Binding | Leading Entity |
   | --- | --- | --- |
   | Book Master Data | `ZDGD_BOOKMASTERDATA_UI` | `Books` |
   | Bookstore and Inventory Management | `ZDGD_BOOKSTORE_UI` | `Bookstores` |
