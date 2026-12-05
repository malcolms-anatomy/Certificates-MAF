
# Malcolms Anatomy Foundation – Certificate Verification System

![MAF](https://img.shields.io/badge/Organisation-Malcolms%20Anatomy%20Foundation-1B4332)
![Status](https://img.shields.io/badge/System-Development-orange)
![Data](https://img.shields.io/badge/Data-JSON-blue)

## About the Project

The Malcolms Anatomy Foundation (MAF) Certificate Verification System is designed to enable independent verification of certificates issued by the Foundation.

The system maintains a central digital register of certificates. Each certificate is assigned a unique certificate number, which serves as its verification identifier.

Members of the public, employers, institutions and other interested parties can verify certificates through the official MAF website.

**Verification page:**  
https://malcolmsanatomy.com.ng/verify/

## Repository Structure

```text
MAF_Certificate_Verification/
│
├── certificates.json
│
└── README.md
```

### File Descriptions

| File | Description |
|---|---|
| `certificates.json` | Central register containing certificate records issued by MAF. |
| `README.md` | Repository documentation and instructions for maintaining certificate records. |

## Certificate Numbering Convention

MAF uses the following certificate numbering structure:

`MAF/TYPE/YEAR/SERIAL`

| Component | Description |
|---|---|
| `MAF` | Malcolms Anatomy Foundation |
| `TYPE` | Certificate category |
| `YEAR` | Year of issuance |
| `SERIAL` | Sequential certificate number |

### Certificate Categories

| Code | Certificate Type |
|---|---|
| `CE` | Certificate of Appreciation |
| `CP` | Certificate of Participation |

### Examples

- `MAF/CE/2026/001` – Certificate of Appreciation
- `MAF/CP/2026/001` – Certificate of Participation

Each certificate category maintains its own sequential numbering.

## Certificate Data Structure

All certificate records are maintained in `certificates.json`.

Each record contains the following fields:

| Field | Description |
|---|---|
| `certificate_number` | Unique certificate number assigned by HR. |
| `recipient_name` | Full name of the certificate recipient. |
| `designation` | Recipient's official role or designation within MAF. |
| `certificate_type` | Type of certificate issued. |
| `issue_date` | Official date the certificate was issued. |
| `year` | Year of issuance. |
| `status` | Current certificate verification status. |
| `issuing_organisation` | Organisation responsible for issuing the certificate. |

## Certificate Status

The following statuses are supported:

- `valid` – Certificate has been officially issued and is valid.
- `revoked` – Certificate has been withdrawn by the Foundation.
- `replaced` – Certificate has been superseded by a replacement certificate.

## Adding a New Certificate

When a new certificate is approved for issuance:

1. The HR Department confirms the recipient's full name, designation, certificate type and certificate number.
2. HR forwards the certificate details to the Technology Department.
3. Technology adds a new record to `certificates.json`.
4. Technology checks that the certificate number is unique and that the record is correctly formatted.
5. Technology publishes the updated JSON file to GitHub.
6. Technology generates and tests the corresponding verification link.
7. HR inserts the verification link into the certificate design before final issuance.

**Important:** Existing certificate records must be preserved when new records are added. New records should be added to the existing `certificates` array rather than replacing the entire dataset.

## Verification Process

The MAF website will use a dedicated Certificate Verification page.

The verification process will:

1. Receive a certificate number through a verification URL or manual input.
2. Retrieve the certificate register from this repository.
3. Search for the matching certificate number.
4. Display the recipient's details and certificate information if a matching record exists.
5. Display the appropriate status if the certificate is valid, revoked or replaced.
6. Display an unrecognised certificate message if no matching record exists.

Each certificate will have its own verification link, while all links will use the same verification page.

## Data Management and Responsibilities

### Human Resources Department

- Assigns certificate numbers.
- Confirms recipient names and designations.
- Confirms the appropriate certificate category.
- Submits approved certificate details to Technology.
- Ensures the certificate information matches the final Canva certificate.

### Technology Department

- Maintains this repository.
- Updates `certificates.json`.
- Checks certificate number uniqueness.
- Maintains the website verification functionality.
- Generates and tests verification links.
- Updates certificate records when authorised changes are required.

## Data Integrity and Security

- Certificate numbers must never be duplicated or reused.
- Only authorised personnel should modify the certificate register.
- Existing records must not be deleted or overwritten when adding new certificates.
- Revoked and replaced certificates should remain in the register with their updated statuses.
- Only information approved for public verification should be included in the JSON file.
- No confidential personal information should be stored in this public repository.

## Initial Record

The first registered certificate recipient in this repository is:

**Recipient:** Esther Friday  
**Designation:** Prosthetics and Orthotics Technical Lead

| Certificate Type | Certificate Number |
|---|---|
| Certificate of Appreciation | `MAF/CE/2026/001` |
| Certificate of Participation | `MAF/CP/2026/001` |

## Organisation

**Malcolms Anatomy Foundation**

*Restore Mobility. Restore Dignity.*

Website: https://malcolmsanatomy.com.ng/

---

*This repository serves as the official digital certificate verification register of Malcolms Anatomy Foundation.*
