# Overview

This repository contains several RAP (RESTful Application Programming Model) Business Objects (BOs) that model, for training and demonstration purposes, the processes and business logic of a bookstore inventory management application. I use this made-up use case to showcase some of RAP's new and standard features, together with best practices. By doing this, I aim to achieve the following goals:
1. Help other colleagues interested in learning how to design and implement BOs using RAP's framework, and expose these BOs via Fiori Element OData V4 applications and APIs.
2. Receive feedback, especially regarding points to improve or new features to try out.
3. For people that don't know me, they can get an idea of the things I am able to do and how.

## Business objects

- **BookMasterData**: Root entity that represents the shared catalog of books that we can have in our bookstore inventory. Here, we define the title, author, language, etc. Only books that exist here can be added to bookstores.
- **Bookstore**: Root entity containing our bookstores.
- **Book**: Bookstore's child entity, representing an inventory entry within a bookstore.

## BO Behavior and technical overview



## Installation

**Prerequisites:** An SAP BTP trial account, a subscription to SAP BTP, ABAP environment, and an ADT connection to that environment.

1. In ADT, create a new ABAP package, for example `ZDGD_BOOKSTORE_001`. **If the target package already exists, stop. Do not import into it.**
2. Clone `https://github.com/dgarciaduque/zdgd_bookstore_001` with abapGit. When prompted, select the package you just created.
3. Activate all imported objects. If mass activation fails, activate the required dependencies individually, then retry mass activation.
4. Run class `ZDGD_POPULATE_BOOK_MASTER_DATA` to load the sample catalog.
5. Run class `ZDGD_POPULATE_BOOKSTORE` to load the sample stores and their inventory.
6. In ADT, open service binding `ZDGD_BOOKMASTERDATA_UI` and choose **Publish**. Repeat for `ZDGD_BOOKSTORE_UI`.
7. In each service binding, select the entity set below and choose **Preview**:

   | Application | Service binding | Entity set |
   | --- | --- | --- |
   | Book Master Data | `ZDGD_BOOKMASTERDATA_UI` | `Books` |
   | Bookstore | `ZDGD_BOOKSTORE_UI` | `Bookstores` |
