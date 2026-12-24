---
title: Transaction Error Reference
audience: support agents
access: support
effective: 2026-05-15
version: 1.0
---

# Transaction Error Reference

This reference explains common transaction failures and
recommended first-level support actions.

**NX-P4101 — Issuer Authorization Failed.**

The issuing bank declined the payment authorization.

Action: Recommend another payment method.

**NX-P4108 — Payment Gateway Timeout.**

The payment service did not respond within the expected interval.

Action: Ask the customer to retry after checking the transaction status.

**NX-P4112 — Expired Payment Card.**

The submitted card is no longer valid.

Action: Request updated card information.

**NX-P4125 — Authentication Verification Timeout.**

The payment authentication process was not completed.

Action: Recommend one retry, followed by an alternative payment method.

**NX-P4140 — Duplicate Transaction Prevention.**

A repeated transaction request was rejected.

Action: Verify the payment history before advising the customer.

**NX-P4152 — UPI Authorization Expired.**

The payment request was not approved before expiration.

Action: Ask the customer to initiate a new transaction.

**NX-P4161 — Invalid UPI Identifier.**

The supplied UPI address could not be validated.

Action: Request verification of the entered identifier.

**NX-P4170 — Cash Payment Threshold Exceeded.**

The purchase exceeds the permitted cash-on-delivery amount.

Action: Recommend a prepaid payment option.

**NX-P4182 — Insufficient Wallet Balance.**

The wallet balance cannot cover the complete purchase.

Action: Suggest an alternative payment method.

**NX-P4195 — Payment Captured Without Order Confirmation.**

The payment was successful, but order creation was unsuccessful.

Action: Initiate transaction verification and follow the refund workflow.
