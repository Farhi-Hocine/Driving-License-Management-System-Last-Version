
# DVLD – Advanced Driving License Services

### Extending the Driving & Vehicle License Management System
LinkedIn Post : [Link](https://lnkd.in/p/d63KUEKv)
## Overview

This repository contains the advanced service operations of the Driving & Vehicle License Department (DVLD).

It extends the core license management functionality by implementing additional services related to existing driving licenses, including renewal, replacement, detention, release, and international license issuance.

The implementation focuses on handling service-specific business rules, validating license states, preserving historical records, and maintaining consistency across related application operations.

## Technologies

- **Language:** C#
- **Framework:** .NET Framework
- **User Interface:** Windows Forms (WinForms)
- **Database:** Microsoft SQL Server
- **Architecture:** Multi-Tier Architecture

## Architecture & Structure

The application follows a Multi-Tier Architecture:

- **Presentation Layer:** Handles user interaction and service workflows.
- **Business Layer:** Implements business rules, validation, and service operations.
- **Data Access Layer:** Manages database queries, updates, and persistence.

The separation of responsibilities helps keep service logic organized and reduces dependencies between the user interface and database operations.

## Main Features

### 1. Driving License Renewal
- Renew existing driving licenses.
- Validate the license and its eligibility for renewal.
- Require a vision test before completing the renewal process.
- Handle the required service and examination fees.
- Record the new license validity period.

### 2. Lost License Replacement
- Issue a replacement for a lost driving license.
- Verify that the original license is not detained.
- Validate the original license before processing the request.
- Preserve the relationship between the previous and replacement licenses.

### 3. Damaged License Replacement
- Issue a replacement for a damaged driving license.
- Require the damaged license to be surrendered.
- Record the replacement issue date.
- Maintain the relevant license history.

### 4. License Detention
- Detain an existing driving license.
- Record the detention date.
- Store the applicable fine amount and detention reason.
- Associate the detention operation with the corresponding license.

### 5. License Detention Release
- Release previously detained driving licenses.
- Validate the detention status.
- Handle the required fine payment.
- Record the release date.
- Update the license detention status.

### 6. International Driving License
- Issue international driving licenses.
- Restrict issuance to holders of an eligible Class 3 local driving license.
- Verify that the local license is neither expired nor detained.
- Prevent multiple active international licenses.
- Cancel the previous active international license when issuing a replacement.
- Preserve previously issued international license records.
- Support configurable validity periods.

## Engineering Approach

The implementation emphasizes correctness, maintainability, and controlled business workflows.

- **Business Rule Enforcement:** Each service has its own eligibility conditions and validation requirements.
- **Separation of Concerns:** Keep presentation, business logic, and data access responsibilities independent.
- **Clean Code:** Use focused methods and clear naming to make service operations understandable.
- **Divide and Conquer:** Break complex operations into smaller, reusable steps.
- **Data Consistency:** Maintain correct relationships between applications, people, drivers, and licenses.
- **Historical Records:** Preserve previous license information instead of treating every operation as an isolated update.
- **State Management:** Validate the current license status before allowing operations such as replacement, detention, and release.
- **Maintainability:** Keep service-specific logic organized so that future changes can be introduced without unnecessarily affecting other operations.

## Key Outcomes

- Implemented additional driving license services beyond the core issuance workflow.
- Added license renewal with eligibility validation.
- Developed lost and damaged license replacement operations.
- Implemented license detention and release workflows.
- Added international driving license issuance and its associated restrictions.
- Preserved historical license records and relationships.
- Applied business rules to prevent invalid service operations.

## What This Is Not

- Not a standalone collection of CRUD operations.
- Not a collection of forms containing all application logic.
- Not a system that blindly updates license records without checking their current states.
- Not an implementation that ignores historical records and relationships.

The focus is on implementing interconnected business services while maintaining clear architecture, reliable validation, and readable, maintainable code.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/92bd511d-347e-4bcc-b5d8-2da78c4ea3b1" />
<img width="1920" height="1018" alt="image" src="https://github.com/user-attachments/assets/871c38d8-bec4-45b5-89a8-cede6f841eed" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ba1c2179-42f1-401a-ac49-740a7c484bf3" />


