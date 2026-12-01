# APC Integration Documentation with ASC

## 1. Introduction

This document outlines the API integration between the APC and ASC systems, including the data exchange requirements, API endpoints, request payloads, and validation rules.

Communication between the two systems will be secured using public-key cryptography. The public and private keys will be exchanged and configured between the participating systems to ensure secure communication, data integrity, and authenticity.

## 2. NEMC Mazingira Portal (NMP) APIs

The NEMC Mazingira Portal (NMP) will expose the following APIs to allow the ASC system to submit application information and issued certificates.

### 2.1 ASC Application Submission API

This endpoint allows ASC to submit application details to NMP. The submitted application information will be used to establish a record of the ASC application within the NEMC system.

**Endpoint:**

`POST https://nmp.nemc.or.tz/api/v1/asc-application`

**Request Payload (JSON)**

```json
{
  "customerId": "CUST-001",
  "ascApplicationNumber": "ASC-2026-000123",
  "goodsLines": [
    {
      "hsCode": "8471.30.00",
      "description": "Portable automatic data processing machines",
      "quantity": 10,
      "gazetteLine": "Line 25",
      "rate": 5.0,
      "levyUsd": 1250.00
    },
    {
      "hsCode": "8517.62.00",
      "description": "Network communication equipment",
      "quantity": 5,
      "gazetteLine": "Line 31",
      "rate": 10.0,
      "levyUsd": 750.00
    }
  ],
  "total": 2000.00
}
```

**Field Descriptions**

| Field | Data Type | Description |
|---|---|---|
| customerId | String | Unique customer identifier in the ASC system. |
| ascApplicationNumber | String | Unique ASC application reference number. |
| goodsLines | Array | List of goods associated with the application. |
| hsCode | String | Harmonized System (HS) code identifying the goods. |
| description | String | Description of the goods. |
| quantity | Number | Quantity of the goods. |
| gazetteLine | String | Applicable gazette line reference. |
| rate | Number | Applicable levy rate. |
| levyUsd | Decimal | Levy amount for the respective goods line, in USD. |
| total | Decimal | Total levy amount for all goods lines, in USD. |

**Validation Requirements**

- The customer ID must be provided.
- The ASC application number must be provided and uniquely identify the application.
- At least one goods line must be provided.
- Required goods line fields must contain valid values.
- The total amount should correspond to the sum of the levy amounts for all goods lines.

### 2.2 Certificate Submission API

This endpoint allows ASC to submit an issued certificate to NMP. The certificate will consist of a PDF document and its associated metadata in JSON format.

**Endpoint:**

`POST https://nmp.nemc.or.tz/api/v1/certificates`

**Submission Requirements**

The certificate submission must include:

1. The certificate PDF document.
2. Certificate metadata in JSON format.

**Metadata Payload (JSON)**

```json
{
  "certificateNumber": "CERT-2026-000123",
  "issueDate": "2026-11-30",
  "customerId": "CUST-001",
  "ascApplicationNumber": "ASC-2026-000123",
  "controlNumber": "991234567890",
  "goodsLines": [
    {
      "hsCode": "8471.30.00",
      "description": "Portable automatic data processing machines",
      "quantity": 10,
      "gazetteLine": "Line 25",
      "rate": 5.0,
      "levyUsd": 1250.00
    }
  ],
  "verifyLink": "https://example.go.tz/certificates/verify/CERT-2026-000123"
}
```

**Field Descriptions**

| Field | Data Type | Description |
|---|---|---|
| certificateNumber | String | Unique certificate reference number issued by ASC. |
| issueDate | Date | Date on which the certificate was issued (YYYY-MM-DD). |
| customerId | String | Customer identifier associated with the certificate. |
| ascApplicationNumber | String | ASC application number associated with the certificate. |
| controlNumber | String | Payment control number associated with the application. |
| goodsLines | Array | List of goods covered by the issued certificate. |
| hsCode | String | Harmonized System code of the goods. |
| description | String | Description of the goods. |
| quantity | Number | Quantity of the goods. |
| gazetteLine | String | Applicable gazette line reference. |
| rate | Number | Applicable levy rate. |
| levyUsd | Decimal | Levy amount for the respective goods line, in USD. |
| verifyLink | String | URL used to independently verify the authenticity and validity of the certificate. |

**Certificate PDF**

The certificate PDF must be submitted together with the metadata in the same API request.

**Validation Requirements**

NMP will perform the following validations before accepting the certificate:

1. **Customer Validation:** The submitted customer ID must match an existing customer record in NMP. If the customer does not exist or the ID does not match, the submission will be rejected.

2. **Application Validation:** The submitted ASC application number must match an existing application record in NMP and must belong to the specified customer.

3. **Certificate Number Uniqueness:** The certificate number must be unique within NMP. If a certificate with the same number already exists, the submission will be rejected.

4. **Metadata Validation:** All required certificate metadata fields must be provided and contain valid values.

5. **PDF Validation:** The uploaded certificate must be a valid PDF document.

6. **Application Consistency:** The certificate goods lines should correspond to the goods lines submitted under the associated ASC application.

If all validations pass, NMP will accept the certificate, store the PDF document, and associate it with the corresponding customer and ASC application.

## 3. General Integration Considerations

- All API requests must use HTTPS.
- Requests must be authenticated using the agreed public/private key security mechanism.
- Request and response payloads will use JSON, except for certificate submissions, which will use multipart form data to accommodate both the PDF document and JSON metadata.
- NMP will validate incoming data before processing or storing it.
- Failed submissions will return appropriate HTTP error status codes and descriptive error messages.
- Successful submissions will return a confirmation response.

## 4. Integration Summary

| No. | API | HTTP Method | Purpose |
|---|---|---|---|
| 1 | `/api/v1/asc-application` | POST | Receive ASC application details and associated goods lines. |
| 2 | `/api/v1/certificates` | POST | Receive issued certificate PDF and its metadata. |

## 5. NMP APIs for Sending Data to ASC

The NEMC Mazingira Portal (NMP) will also expose APIs for sending relevant application, billing, payment, and customer information to the ASC system.

The following information will be shared with ASC:

- Customer information
- Billing information
- Payment information

These APIs will be used to keep ASC updated on the billing and payment status of applications submitted through the integration.

### 5.1 Customer Information

NMP will provide customer information associated with an ASC application.

**Customer Data Payload**

```json
{
  "customerId": "CUST-001",
  "clientName": "ABC Company Limited",
  "tin": 123456789,
  "contactPerson": "John Doe",
  "email": "john.doe@example.com",
  "phone": "+255712345678",
  "address": "Dar es Salaam, Tanzania",
  "customerType": "CORPORATE"
}
```

### Customer Data Fields

| Field | Data Type | Description |
|---|---|---|
| `customerId` | String | Unique customer identifier in NMP. |
| `clientName` | String | Registered name of the customer/client. |
| `tin` | Long | Taxpayer Identification Number (TIN) of the customer. |
| `contactPerson` | String | Name of the customer's contact person. |
| `email` | String | Customer's email address. |
| `phone` | String | Customer's contact telephone number. |
| `address` | String | Customer's registered or contact address. |
| `customerType` | CustomerType | Type/category of the customer. |

### 5.2 Billing Information

NMP will send billing information to ASC when a bill is generated for an ASC application.

**Billing Data Payload**

```json
{
  "ascApplicationNumber": "ASC-2026-000123",
  "controlNumber": "991234567890",
  "currency": "USD",
  "amount": 2000.00,
  "exchangeRate": "2500.00",
  "billExpire": "2026-12-15"
}
```

### Billing Data Fields

| Field | Data Type | Description |
|---|---|---|
| `ascApplicationNumber` | String | ASC application number associated with the bill. |
| `controlNumber` | String | Unique payment control number generated for the bill. |
| `currency` | String | Currency in which the bill amount is denominated. |
| `amount` | BigDecimal | Total amount of the bill. |
| `exchangeRate` | String | Applicable exchange rate used for the bill. |
| `billExpire` | Date | Date on which the bill expires. |

### 5.3 Payment Information

NMP will send payment information to ASC when payment is made against an ASC application bill.

**Payment Data Payload**

```json
{
  "ascApplicationNumber": "ASC-2026-000123",
  "controlNumber": "991234567890",
  "paidAmount": "2000.00",
  "currency": "USD",
  "paymentDate": "2026-12-05",
  "channel": "BANK",
  "trxRef": "TRX-20261205-00123",
  "fullPaid": true
}
```

### Payment Data Fields

| Field | Data Type | Description |
|---|---|---|
| `ascApplicationNumber` | String | ASC application number associated with the payment. |
| `controlNumber` | String | Control number against which the payment was made. |
| `paidAmount` | String | Amount paid by the customer. |
| `currency` | String | Currency in which the payment was made. |
| `paymentDate` | Date | Date on which the payment was received. |
| `channel` | String | Payment channel used by the customer. |
| `trxRef` | String | Unique transaction reference for the payment. |
| `fullPaid` | Boolean | Indicates whether the bill has been fully paid. `true` means the full amount has been paid. |

## 6. Data Exchange Summary

The integration will support data exchange in both directions between NMP and ASC.

### ASC → NMP

ASC will send:

1. **ASC Application Information**
    - Customer ID
    - ASC application number
    - Goods lines
    - HS codes
    - Goods descriptions
    - Quantities
    - Gazette lines
    - Rates
    - Levy amounts
    - Total amount

2. **Certificate Information**
    - Certificate PDF
    - Certificate number
    - Issue date
    - Customer ID
    - ASC application number
    - Control number
    - Goods lines
    - Certificate verification link

### NMP → ASC

NMP will send:

1. **Customer Information**
    - Customer ID
    - Client name
    - TIN
    - Contact person
    - Email
    - Phone
    - Address
    - Customer type

2. **Billing Information**
    - ASC application number
    - Control number
    - Currency
    - Bill amount
    - Exchange rate
    - Bill expiry date

3. **Payment Information**
    - ASC application number
    - Control number
    - Paid amount
    - Currency
    - Payment date
    - Payment channel
    - Transaction reference
    - Full payment status

## 7. Integration Flow

The overall data exchange will follow the following flow:

```text
                    ASC
                     │
                     │  1. Application
                     │  ──────────────────────►
                     │
                     │                        NMP
                     │                         │
                     │                         │
                     │                         │ 2. Bill
                     │                         │
                     │  ◄──────────────────────
                     │
                     │  3. Customer / Bill / Payment
                     │  ◄──────────────────────
                     │
                     │
                     │  4. Certificate
                     │  ──────────────────────►
                     │
                    ASC
```

All data exchanged between NMP and ASC will be transmitted through secured HTTPS endpoints and authenticated using the agreed public/private key security mechanism.

NMP will validate incoming data before accepting and processing it, while ASC should validate the data received from NMP before updating its records.
