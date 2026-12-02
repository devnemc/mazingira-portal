# APC Integration Documentation with ASC

## 1. Introduction

This document outlines the API integration between the APC (NEMC Mazingira Portal - MP) and ASC systems, including the data exchange requirements, API endpoints, request payloads, and validation rules.

Communication between the two systems will be secured using public-key cryptography. The public and private keys will be exchanged and configured between the participating systems to ensure secure communication, data integrity, and authenticity.

On every request please add `X-Signature` and attach signature on that header.

Also for each request we send to ASC please send acknowledgement as explained
on [ASC Acknowledgment Response Specification](#asc-acknowledgment-response-specification) Section.

---

## 2. Integration Workflow & API Specifications

The end-to-end integration follows a sequential five-step lifecycle:

1. **Customer Information** (MP → ASC)
2. **Receive Application and Assessment Report** (ASC → MP)
3. **Share Bill Information** (MP → ASC)
4. **Payment Information** (MP → ASC)
5. **Receive Certificate** (ASC → MP)

---

### 2.1 Step 1: Customer Information (MP → ASC)

MP will provide customer information to ASC to register or synchronize customer records prior to or alongside an application. Each payload will include a status tag indicating the action required (e.g., if tagged as NEW, ASC must save it as a new record if tag is UPDATE ASC will update the existing record). For data synchronization and reconciliation, MP will expose a GET API for ASC to query customer records, while ASC will be required to expose a POST endpoint for MP to push customer updates directly to the ASC system.

**MP Endpoint**
Use this end point to get data from our system and make sure you sign the payload as shown on the example.
`POST http://102.223.9.203:8080/api/v1/customers`
```json
{
  "tag": "NEW"
}
```
**Customer Data Payload (JSON)**

```json
{
  "customerId": "CUST-001",
  "clientName": "ABC Company Limited",
  "tin": 123456789,
  "contactPerson": "John Doe",
  "email": "john.doe@example.com",
  "phone": "+255712345678",
  "address": "Dar es Salaam, Tanzania",
  "customerType": "CORPORATE",
  "tag": "NEW"
}

```

**Field Descriptions**

| Field | Data Type | Description                                           |
| --- |-----------|-------------------------------------------------------|
| `customerId` | String    | Unique customer identifier in MP.                     |
| `clientName` | String    | Registered name of the customer/client.               |
| `tin` | Long      | Taxpayer Identification Number (TIN) of the customer. |
| `contactPerson` | String    | Name of the customer's contact person.                |
| `email` | String    | Customer's email address.                             |
| `phone` | String    | Customer's contact telephone number.                  |
| `address` | String    | Customer's registered or contact address.             |
| `customerType` | String    | Type/category of the customer.                        |
| `tag` | String    | NEW/UPDATE.                                           |

---

### 2.2 Step 2: Receive Application (ASC → MP)

This endpoint allows ASC to submit application details to MP. The submitted application information establishes a record of the ASC application within the NEMC system. the application will be accepted if and only if the customer with given ID exist.

**Endpoint**

`POST http://102.223.9.203:8080/api/v1/asc-application`

**Request Payload (JSON)**

```json
{
  "customerId": "CUST-001",
  "ascApplicationNumber": "ASC-2026-000123",
  "exporter": {
    "Name": "Shenzhen Bright Electronics Co. Ltd",
    "Phone": "+8675500000000",
    "Email": "export@bright-electronics.example",
    "Address": "Nanshan District, Shenzhen, China"
  },
  "goodsLines": [
    {
      "hsCode": "8373052",
      "description": "Portable automatic data processing machines",
      "quantity": 10,
      "gazetteLine": "Line 25",
      "rate": 5.0,
      "currency": "USD",
      "fee": 1250.00
    },
    {
      "hsCode": "8373652",
      "description": "Network communication equipment",
      "quantity": 5,
      "gazetteLine": "Line 31",
      "rate": 10.0,
      "currency": "USD",
      "fee": 750.00
    }
  ],
  "total": 2000.00
}

```

**Field Descriptions**

| Field                  | Data Type | Description                                        |
|------------------------|-----------|----------------------------------------------------|
| `customerId`           | String    | Unique customer identifier in the ASC system.      |
| `ascApplicationNumber` | String    | Unique ASC application reference number.           |
| `goodsLines`           | Array     | List of goods associated with the application.     |
| `exporter`             | Object    | Object of export Detain.                           |
| `hsCode`               | String    | Harmonized System (HS) code identifying the goods. |
| `description`          | String    | Description of the goods.                          |
| `quantity`             | Number    | Quantity of the goods.                             |
| `gazetteLine`          | String    | Applicable gazette line reference.                 |
| `rate`                 | Number    | Applicable levy rate.                              |
| `fee`                  | Decimal   | Levy amount for the respective goods line, in USD. |
| `Currency`             | String    | Current now ASC Will send USD                      |
| `total`                | Decimal   | Total levy amount for all goods lines, in USD.     |

**Validation Requirements**

* The customer ID must be provided.
* The ASC application number must be provided and uniquely identify the application.
* At least one goods line must be provided.
* Required goods line fields must contain valid values.
* The total amount should correspond to the sum of the levy amounts for all goods lines.

---

### 2.3 Step 3: Share Bill Information (MP → ASC)

MP sends billing information to ASC when a bill and payment control number are generated for an ASC application.
ASC Will share the information they need for bill acknowledgement status but initially we have these fields
**Billing Data Payload (JSON)**

```json
{
  "ascApplicationNumber": "ASC-2026-000123",
  "controlNumber": "991234567890",
  "currency": "USD",
  "amount": 2000.00,
  "exchangeRate": "2500.00",
  "Status": "wait for payment",
  "billExpire": "2026-12-15"
}

```

**Field Descriptions**

| Field | Data Type | Description |
| --- | --- | --- |
| `ascApplicationNumber` | String | ASC application number associated with the bill. |
| `controlNumber` | String | Unique payment control number generated for the bill. |
| `currency` | String | Currency in which the bill amount is denominated. |
| `amount` | BigDecimal | Total amount of the bill. |
| `exchangeRate` | String | Applicable exchange rate used for the bill. |
| `billExpire` | Date | Date on which the bill expires. |

---

### 2.4 Step 4: Payment Information (MP → ASC)

MP sends payment information to ASC when payment is made against an ASC application bill to keep ASC updated on the payment status.
Also on payment we will send these information to notify you that payment settle to MP so you can process with certification process;
**Payment Data Payload (JSON)**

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

**Field Descriptions**

| Field                  | Data Type | Description                                                                                  |
|------------------------|-----------|----------------------------------------------------------------------------------------------|
| `ascApplicationNumber` | String    | ASC application number associated with the payment.                                          |
| `controlNumber`        | String    | Control number against which the payment was made.                                           |
| `paidAmount`           | String    | Amount paid by the customer.                                                                 |
| `currency`             | String    | Currency in which the payment was made.                                                      |
| `paymentDate`          | Date      | Date on which the payment was received.                                                      |
| `channel`              | String    | Payment channel used by the customer.                                                        |
| `trxRef`               | String    | Unique transaction reference for the payment.                                                |
| `fullPaid`             | Boolean   | Indicates whether the bill has been fully paid (`true` means the full amount has been paid). |

---

### 2.5 Step 5: Receive Certificate (ASC → MP)

This endpoint allows ASC to submit an issued certificate metadata to MP once payment is confirmed. The certificate submission consists of a metadata in JSON format in a single request.
On Certificate Also we will need to get more information as you can provide to us.
**Endpoint**

`POST http://102.223.9.203:8080/api/v1/certificates`

**Metadata Payload (JSON)**

```json
{
  "ascApplicationNumber": "ASC-2026-000123",
  "status": "pass",
  "remark": "The certificate issued successfully",
  "certificate": {
    "certificateNumber": "CERT-2026-000123",
    "issueDate": "2026-11-30",
    "customerId": "CUST-001"
  }
}

```

**Field Descriptions**

| Field                  | Data Type | Description                                                    |
|------------------------|-----------|----------------------------------------------------------------|
| `certificateNumber`    | String    | Unique certificate reference number issued by ASC.             |
| `certificate`          | Object    | Is un Object contain certificateNumber, issueDate, customerId. |
| `issueDate`            | Date      | Date on which the certificate was issued (`YYYY-MM-DD`).       |
| `customerId`           | String    | Customer identifier associated with the certificate.           |
| `ascApplicationNumber` | String    | ASC application number associated with the certificate.        |
| `status`               | String    | ASC Should state whether the Inpection `SUCCESS/FAIL`          |
| `fee`                  | Decimal   | Levy amount for the respective goods line, in USD.             |

**Validation Requirements**

MP will perform the following validations before accepting the certificate:

1. **Customer Validation:** The submitted customer ID must match an existing customer record in MP. If the customer does not exist or the ID does not match, the submission will be rejected.
2. **Application Validation:** The submitted ASC application number must match an existing application record in MP and must belong to the specified customer.
3. **Certificate Number Uniqueness:** The certificate number must be unique within MP. If a certificate with the same number already exists, the submission will be rejected.
4. **Metadata Validation:** All required certificate metadata fields must be provided and contain valid values.
5. **PDF Validation:** The uploaded certificate must be a valid PDF document.
6. **Application Consistency:** The certificate goods lines should correspond to the goods lines submitted under the associated ASC application.

If all validations pass, MP will accept the certificate, store the PDF document, and associate it with the corresponding customer and ASC application.

---

## 3. General Integration Considerations

* All API requests must use HTTPS.
* Requests must be authenticated using the agreed public/private key security mechanism.
* Request and response payloads will use JSON.
* MP will validate incoming data before processing or storing it.
* Failed submissions will return appropriate HTTP error status codes and descriptive error messages.
* Successful submissions will return a confirmation response.

---

## 4. Integration & Data Exchange Summary

### 4.1 Workflow Overview

| Step | Stage                  | Direction | Endpoint / Action              | Purpose                                                     |
| --- |------------------------| --- |--------------------------------|-------------------------------------------------------------|
| 1 | Customer Information   | MP → ASC | Push Customer Data             | Share registered customer profile and TIN details.          |
| 2 | Receive Application    | ASC → MP | `POST /api/v1/asc-application` | Receive ASC application details and associated goods lines. |
| 3 | Share Bill Information | MP → ASC | Push Bill Data                 | Share generated payment control number and bill amount.     |
| 4 | Payment Information    | MP → ASC | Push Payment Data              | Share payment confirmation and transaction reference.       |
| 5 | Receive Certificate    | ASC → MP | `POST /api/v1/certificates`    | Receive issued certificate PDF and its metadata.            |

### 4.2 Data Fields by Direction

#### MP → ASC

1. **Customer Information:** Customer ID, Client name, TIN, Contact person, Email, Phone, Address, Customer type, Tag.
2. **Billing Information:** ASC application number, Control number, Currency, Bill amount, Exchange rate, Bill expiry date.
3. **Payment Information:** ASC application number, Control number, Paid amount, Currency, Payment date, Payment channel, Transaction reference, Full payment status.

#### ASC → MP

1. **ASC Application Information:** Customer ID, ASC application number, Goods lines (HS codes, descriptions, quantities, gazette lines, rates, fee, currency), Total amount.
2. **Certificate Information:** Certificate PDF, Certificate number, Issue date, Customer ID, ASC application number, Control number, Goods lines, Certificate verification link.

## ASC Acknowledgment Response Specification

This specification defines the standard acknowledgment payload (`AscAckResponseDto`) and supporting enums (`ActEventType` and `Status`) used when exchanging integration events between **MP (Mazingira Portal)** and **ASC**.

---
### Endpoint
`POST http://102.223.9.203:8080/api/v1/asc-acknowledgments`

## 1. Payload Structure (`AscAckResponseDto`)

Used to confirm receipt, validation, or processing outcome for outbound MP-to-ASC events (or asynchronous status callbacks).

```json
{
  "eventType": "PAYMENT_INFO",
  "status": "SUCCESS",
  "message": "Payment information processed successfully",
  "referenceNumber": "ASC-2026-000123",
  "timestamp": "2026-12-01T15:25:00+03:00"
}

```

### Fields

| Field               | Type | Required | Description                                                                                              |
|---------------------| --- | --- |----------------------------------------------------------------------------------------------------------|
| `eventType`         | `ActEventType` | Yes | Identifies the domain event being acknowledged (`PAYMENT_INFO`, `BILLING_INFO`, `CUSTOMER_INFO`).        |
| `status`            | `Status` | Yes | Outcome or current processing state of the event. SUCCESS,FAILED,EXCEPTION                               |
| `message`           | `String` | Yes | Human-readable detail explaining the result, validation error, or processing note.                       |
| `referenceNumber`   | `String` | Yes | Business/correlation reference (e.g., `ascApplicationNumber`, `customerId`, or `trxRef`).                |
| `timestamp`         | `String` | Yes | ISO-8601 timestamp indicating when the acknowledgment was generated (e.g., `2026-12-01T15:25:00+03:00`). |

---
