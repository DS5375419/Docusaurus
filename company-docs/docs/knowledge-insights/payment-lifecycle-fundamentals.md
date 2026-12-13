---
title: Payment Lifecycle Fundamentals
description: A conceptual introduction to the stages of a digital payment.
sidebar_position: 1
tags: [fintech-fundamentals, payments, learning]
---

# Payment Lifecycle Fundamentals

## Introduction

A digital payment involves more than moving money from one account to another. It is a sequence of requests, validations, processing events, status updates and settlement activities.

The exact lifecycle depends on the payment method, provider, market and participating financial institutions.

## Key stages

### 1. Initiation

A payer chooses a payment method and confirms the payment instruction. The merchant or originating application creates a payment request.

### 2. Authentication

The payer may be required to prove their identity or approve the transaction. The method depends on the payment instrument and applicable rules.

### 3. Authorization

The relevant provider or financial institution evaluates whether the payment can proceed. Authorization does not always mean that funds have been finally settled.

### 4. Processing

The transaction is routed through the relevant payment participants. The platform records responses and updates the transaction status.

### 5. Clearing

Transaction information is exchanged and reconciled between participating institutions or schemes, according to the applicable payment arrangement.

### 6. Settlement

Funds are transferred between the relevant financial institutions. Settlement timing and finality vary by payment rail and market.

### 7. Reconciliation

Operational or finance teams compare internal transaction records with provider, bank or settlement records to identify differences.

## Important terms

| Term | Meaning |
|---|---|
| Authorization | Approval to proceed with a payment, subject to the payment method. |
| Capture | Confirmation to collect an authorized amount in payment methods that support separate capture. |
| Clearing | Exchange and processing of transaction information between participants. |
| Settlement | Transfer of funds between relevant parties. |
| Reconciliation | Comparison of records to identify matched and unmatched items. |
| Reversal | A process that negates or reverses a previous transaction outcome. |
| Refund | Return of funds to the payer after a payment has been completed, subject to the payment method. |

## Why statuses matter

A payment can be accepted by one system while still awaiting a response from another. For this reason, operational teams should distinguish between initiated, pending, authorized, completed, settled, failed and reversed states.

## Example

A customer pays for an online purchase. The merchant receives an initial confirmation, but the settlement file is not available until later. The payment may be visible as successful in the transaction system while finance reconciliation remains pending.

## Knowledge check

1. Does authorization always mean settlement has occurred?
2. Why should a pending transaction not be resubmitted without investigation?
3. What is the purpose of reconciliation?

## Related resources

- [Digital Payments Platform](../products-solutions/digital-payments-platform.md)
- [Payment Processing User Guide](../documentation-support/payment-processing-user-guide.md)
