# M-Pesa STK Push API

Complete integration documentation for initiating M-Pesa STK Push payments and checking transaction status.

> **For testing and educational purposes only.** This API is not intended for production use. Do not process real customer payments against this endpoint without your own production-grade M-Pesa Daraja integration, proper credential management, and security review.

## Table of Contents

- [Overview](#overview)
- [1. Initiate Payment](#1-initiate-payment)
- [2. Query Transaction Status](#2-query-transaction-status)
- [3. Integration Example (Vanilla JS)](#3-integration-example-vanilla-js)
- [4. React / Next.js Component](#4-react--nextjs-component)
- [5. Summary](#5-summary)
- [License](#license)

## Overview

This API wraps Safaricom's M-Pesa STK Push flow into two simple endpoints:

```
1. Initiate Payment
       ↓
2. Get CheckoutRequestID
       ↓
3. Customer receives M-Pesa prompt on phone
       ↓
4. Customer enters PIN
       ↓
5. Query Status (pending → success/failure)
       ↓
6. Display result to user
```

---

## 1. Initiate Payment

### Endpoint

| | |
|---|---|
| **URL** | `https://tuk.onenetwork-system.com/mpesa/v1/stkpush.php` |
| **Method** | `POST` |
| **Content-Type** | `application/json` |

### Request Body

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|--------------|
| `name` | `string` | Yes | — | Customer's full name |
| `phone` | `string` | Yes | — | Customer's phone number (see supported formats below) |
| `amount` | `integer` | No | `1` | Amount in KES (minimum 1) |
| `paymentType` | `string` | Yes | — | `"paybill"` or `"till"` |
| `partyB` | `string` | Yes | — | Receiving shortcode (passed by the caller) |
| `accountReference` | `string` | Conditional | — | Required for Paybill, optional for Till |

> **Note:** the merchant shortcode is fixed as `1111111` (primary `BusinessShortCode`) and is not passed in the request. `partyB` is the *receiving* shortcode you pass — for Paybill this is typically the same fixed shortcode; for Till (BuyGoods) it's the till number.

### Supported Phone Formats

| Format | Example |
|--------|---------|
| `07XXXXXXXX` | `0712345678` |
| `01XXXXXXXX` | `0112345678` |
| `254XXXXXXXX` | `254712345678` |
| `+254XXXXXXXX` | `+254712345678` |

### Example Requests

**Paybill Payment (cURL)**
```bash
curl -X POST https://tuk.onenetwork-system.com/mpesa/v1/stkpush.php \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Brian Otieno",
    "phone": "0712345678",
    "amount": 100,
    "paymentType": "paybill",
    "partyB": "1111111",
    "accountReference": "INV-2024-001"
  }'
```

**Till Payment / BusinessBuyGoods (cURL)**
```bash
curl -X POST https://tuk.onenetwork-system.com/mpesa/v1/stkpush.php \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Brian Otieno",
    "phone": "0712345678",
    "amount": 100,
    "paymentType": "till",
    "partyB": "123456"
  }'
```

**JavaScript (fetch) — Paybill**
```javascript
fetch('https://tuk.onenetwork-system.com/mpesa/v1/stkpush.php', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    name: 'Brian Otieno',
    phone: '0712345678',
    amount: 100,
    paymentType: 'paybill',
    partyB: '1111111',
    accountReference: 'INV-2024-001',
  }),
})
  .then((response) => response.json())
  .then((data) => console.log(data));
```

**JavaScript (fetch) — Till**
```javascript
fetch('https://tuk.onenetwork-system.com/mpesa/v1/stkpush.php', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    name: 'Brian Otieno',
    phone: '0712345678',
    amount: 100,
    paymentType: 'till',
    partyB: '123456',
  }),
})
  .then((response) => response.json())
  .then((data) => console.log(data));
```

### Responses

**Success — payment initiated**
```json
{
  "status": "success",
  "message": "Success. Request accepted for processing",
  "data": {
    "MerchantRequestID": "11281-263779-1",
    "CheckoutRequestID": "ws_CO_11042025123456789",
    "ResponseCode": "0",
    "ResponseDescription": "Success. Request accepted for processing",
    "CustomerMessage": "Success. Request accepted for processing"
  }
}
```

**Error — invalid phone**
```json
{
  "status": "error",
  "message": "failed: Invalid phone number format. Must be 07XXXXXXXX, 01XXXXXXXX, or 254XXXXXXXX"
}
```

**Error — invalid amount**
```json
{
  "status": "error",
  "message": "failed: Amount must be a positive number greater than 0"
}
```

---

## 2. Query Transaction Status

### Endpoint

| | |
|---|---|
| **URL** | `https://tuk.onenetwork-system.com/mpesa/v1/statuscheck.php` |
| **Method** | `POST` |
| **Content-Type** | `application/json` |

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|--------------|
| `CheckoutRequestID` | `string` | Yes | The `CheckoutRequestID` returned from the initiation step |

### Example Requests

**cURL**
```bash
curl -X POST https://tuk.onenetwork-system.com/mpesa/v1/statuscheck.php \
  -H "Content-Type: application/json" \
  -d '{
    "CheckoutRequestID": "ws_CO_11042025123456789"
  }'
```

**JavaScript (fetch)**
```javascript
fetch('https://tuk.onenetwork-system.com/mpesa/v1/statuscheck.php', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    CheckoutRequestID: 'ws_CO_11042025123456789',
  }),
})
  .then((response) => response.json())
  .then((data) => console.log(data));
```

**Python (requests)**
```python
import requests

url = "https://tuk.onenetwork-system.com/mpesa/v1/statuscheck.php"
payload = {"CheckoutRequestID": "ws_CO_11042025123456789"}

response = requests.post(url, json=payload)
print(response.json())
```

### Responses

**Pending — no action taken yet**
```json
{
  "status": "pending",
  "message": "Transaction is pending. No action has been taken yet.",
  "data": {
    "CheckoutRequestID": "ws_CO_11042025123456789",
    "ResponseCode": "Pending",
    "ResultDesc": "User hasn't initiated payment yet"
  }
}
```

**Success — payment completed**
```json
{
  "status": "success",
  "message": "Transaction successful",
  "data": {
    "CheckoutRequestID": "ws_CO_11042025123456789",
    "ResponseCode": "0",
    "ResultDesc": "Transaction successful"
  }
}
```

**Failure — payment failed**
```json
{
  "status": "failure",
  "message": "Transaction failed or pending",
  "data": {
    "CheckoutRequestID": "ws_CO_11042025123456789",
    "ResponseCode": "1037",
    "ResultDesc": "Insufficient funds"
  }
}
```

**Error — missing field**
```json
{
  "status": "error",
  "message": "failed: CheckoutRequestID is required"
}
```

---

## 3. Integration Example (Vanilla JS)

A reusable class that initiates a payment and polls for the result.

```javascript
class MpesaPayment {
  constructor(baseUrl) {
    this.baseUrl = baseUrl;
    this.checkoutRequestId = null;
  }

  // Step 1: Initiate payment
  async initiatePayment(name, phone, amount = 1, paymentType = 'paybill', partyB = '1111111', accountReference = '') {
    try {
      const body = { name, phone, amount, paymentType, partyB };
      if (accountReference) body.accountReference = accountReference;

      const response = await fetch(`${this.baseUrl}/stkpush.php`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(body),
      });

      const data = await response.json();

      if (data.status === 'success') {
        this.checkoutRequestId = data.data.CheckoutRequestID;
        return {
          success: true,
          checkoutRequestId: this.checkoutRequestId,
          message: data.message,
        };
      }

      return { success: false, error: data.message };
    } catch (error) {
      return { success: false, error: error.message };
    }
  }

  // Step 2: Check payment status once
  async checkStatus() {
    if (!this.checkoutRequestId) {
      return { success: false, error: 'No CheckoutRequestID available. Initiate payment first.' };
    }

    try {
      const response = await fetch(`${this.baseUrl}/statuscheck.php`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ CheckoutRequestID: this.checkoutRequestId }),
      });

      const data = await response.json();

      const statusMap = {
        pending: { status: 'pending', message: 'Waiting for user to complete payment...', action: 'check_again' },
        success: { status: 'completed', message: 'Payment completed successfully!', action: 'done' },
        failure: { status: 'failed', message: `Payment failed: ${data.message}`, action: 'retry' },
      };

      const result = statusMap[data.status] || {
        status: 'unknown',
        message: data.message || 'Unknown status',
        action: 'retry',
      };

      return { success: data.status === 'success', ...result, data: data.data };
    } catch (error) {
      return { success: false, error: error.message };
    }
  }

  // Step 3: Poll until completed, failed, or timed out
  async pollStatus(interval = 2000, maxAttempts = 30) {
    let attempts = 0;

    return new Promise((resolve) => {
      const check = async () => {
        attempts++;
        const result = await this.checkStatus();

        if (result.status === 'completed' || result.status === 'failed') {
          resolve(result);
          return;
        }

        if (attempts >= maxAttempts) {
          resolve({
            success: false,
            status: 'timeout',
            message: 'Payment status check timed out',
            action: 'check_manually',
          });
          return;
        }

        console.log(`Checking status... Attempt ${attempts}/${maxAttempts}`);
        setTimeout(check, interval);
      };

      check();
    });
  }
}

// Usage
async function processPayment() {
  const payment = new MpesaPayment('https://tuk.onenetwork-system.com/mpesa/v1');

  const initiationResult = await payment.initiatePayment(
    'Brian Otieno',
    '0712345678',
    100,
    'paybill',
    '1111111',
    'INV-2024-001'
  );

  if (!initiationResult.success) {
    console.error('Initiation failed:', initiationResult.error);
    return;
  }

  console.log('Payment initiated:', initiationResult);
  console.log('Please check your phone for the M-Pesa prompt');

  const statusResult = await payment.pollStatus(3000, 20);

  if (statusResult.success) {
    console.log('Payment successful!', statusResult.data);
  } else if (statusResult.status === 'timeout') {
    console.log('Payment still pending — check manually.');
  } else {
    console.log('Payment failed:', statusResult.message);
  }
}

processPayment();
```

---

## 4. React / Next.js Component

```tsx
import React, { useState } from 'react';
import { toast } from 'sonner';

interface PaymentData {
  status: 'success' | 'error' | 'pending' | 'failure';
  message: string;
  data?: {
    CheckoutRequestID?: string;
    MerchantRequestID?: string;
    ResponseCode?: string;
    ResultDesc?: string;
    [key: string]: any;
  };
}

export function MpesaPaymentComponent() {
  const [name, setName] = useState('');
  const [phone, setPhone] = useState('');
  const [amount, setAmount] = useState(100);
  const [paymentType, setPaymentType] = useState<'paybill' | 'till'>('paybill');
  const [partyB, setPartyB] = useState('1111111');
  const [accountReference, setAccountReference] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const [status, setStatus] = useState<'idle' | 'pending' | 'success' | 'failed'>('idle');
  const [checkoutId, setCheckoutId] = useState('');

  const initiatePayment = async (e: React.FormEvent) => {
    e.preventDefault();

    if (!name || !phone || !partyB) {
      toast.error('Please fill in all fields');
      return;
    }

    if (amount < 1) {
      toast.error('Amount must be at least 1 KES');
      return;
    }

    if (paymentType === 'paybill' && !accountReference) {
      toast.error('Account reference is required for Paybill payments');
      return;
    }

    setIsLoading(true);
    setStatus('pending');

    try {
      const initResponse = await fetch('https://tuk.onenetwork-system.com/mpesa/v1/stkpush.php', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          name,
          phone,
          amount,
          paymentType,
          partyB,
          ...(paymentType === 'paybill' ? { accountReference } : {}),
        }),
      });

      const initData = await initResponse.json();

      if (initData.status !== 'success') {
        toast.error(initData.message || 'Payment initiation failed');
        setStatus('failed');
        setIsLoading(false);
        return;
      }

      const checkoutRequestId = initData.data.CheckoutRequestID;
      setCheckoutId(checkoutRequestId);

      toast.success('Payment request sent! Check your phone for the M-Pesa prompt.');

      await pollPaymentStatus(checkoutRequestId);
    } catch (error: any) {
      toast.error('Network error. Please try again.');
      setStatus('failed');
    } finally {
      setIsLoading(false);
    }
  };

  const pollPaymentStatus = async (checkoutRequestId: string) => {
    const maxAttempts = 30;
    const interval = 3000;
    let attempts = 0;

    return new Promise<void>((resolve) => {
      const check = async () => {
        attempts++;

        try {
          const statusResponse = await fetch('https://tuk.onenetwork-system.com/mpesa/v1/statuscheck.php', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ CheckoutRequestID: checkoutRequestId }),
          });

          const statusData: PaymentData = await statusResponse.json();

          if (statusData.status === 'success') {
            setStatus('success');
            toast.success('Payment completed successfully!');
            resolve();
            return;
          }

          if (statusData.status === 'failure') {
            setStatus('failed');
            toast.error(statusData.message || 'Payment failed');
            resolve();
            return;
          }

          if (attempts >= maxAttempts) {
            setStatus('failed');
            toast.warning('Payment still pending. Please check manually.');
            resolve();
            return;
          }

          setTimeout(check, interval);
        } catch (error) {
          if (attempts >= maxAttempts) {
            setStatus('failed');
            toast.error('Status check timed out');
            resolve();
            return;
          }
          setTimeout(check, interval);
        }
      };

      check();
    });
  };

  return (
    <div className="max-w-md mx-auto p-6 bg-white rounded-lg shadow-lg">
      <h2 className="text-2xl font-bold text-center mb-6">M-Pesa Payment</h2>

      {status === 'success' && (
        <div className="mb-4 p-4 bg-green-50 border border-green-200 rounded-lg text-green-700">
          <p className="font-bold">Payment Successful!</p>
          <p className="text-sm">Transaction ID: {checkoutId}</p>
        </div>
      )}

      {status === 'failed' && (
        <div className="mb-4 p-4 bg-red-50 border border-red-200 rounded-lg text-red-700">
          <p className="font-bold">Payment Failed</p>
          <p className="text-sm">Please try again</p>
        </div>
      )}

      {status === 'pending' && (
        <div className="mb-4 p-4 bg-yellow-50 border border-yellow-200 rounded-lg text-yellow-700">
          <p className="font-bold">Processing...</p>
          <p className="text-sm">Please check your phone for the M-Pesa prompt</p>
        </div>
      )}

      <form onSubmit={initiatePayment} className="space-y-4">
        <div>
          <label className="block text-sm font-medium text-gray-700">Full Name</label>
          <input
            type="text"
            value={name}
            onChange={(e) => setName(e.target.value)}
            className="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
            placeholder="Brian Otieno"
            required
            disabled={isLoading}
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700">Phone Number</label>
          <input
            type="tel"
            value={phone}
            onChange={(e) => setPhone(e.target.value)}
            className="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
            placeholder="0712345678"
            required
            disabled={isLoading}
          />
          <p className="text-xs text-gray-500 mt-1">Format: 07XXXXXXXX or 2547XXXXXXXX</p>
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700">Amount (KES)</label>
          <input
            type="number"
            value={amount}
            onChange={(e) => setAmount(parseInt(e.target.value) || 0)}
            className="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
            placeholder="100"
            min="1"
            required
            disabled={isLoading}
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700">Payment Type</label>
          <select
            value={paymentType}
            onChange={(e) => setPaymentType(e.target.value as 'paybill' | 'till')}
            className="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
            disabled={isLoading}
          >
            <option value="paybill">Paybill</option>
            <option value="till">Till (BuyGoods)</option>
          </select>
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700">
            {paymentType === 'paybill' ? 'Paybill Shortcode (partyB)' : 'Till Number (partyB)'}
          </label>
          <input
            type="text"
            value={partyB}
            onChange={(e) => setPartyB(e.target.value)}
            className="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
            placeholder={paymentType === 'paybill' ? '1111111' : '123456'}
            required
            disabled={isLoading}
          />
        </div>

        {paymentType === 'paybill' && (
          <div>
            <label className="block text-sm font-medium text-gray-700">Account Reference</label>
            <input
              type="text"
              value={accountReference}
              onChange={(e) => setAccountReference(e.target.value)}
              className="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2 focus:border-blue-500 focus:ring-1 focus:ring-blue-500"
              placeholder="INV-2024-001"
              required
              disabled={isLoading}
            />
          </div>
        )}

        <button
          type="submit"
          disabled={isLoading || status === 'pending'}
          className="w-full bg-green-600 hover:bg-green-700 text-white font-bold py-2 px-4 rounded-lg transition duration-200 disabled:opacity-50 disabled:cursor-not-allowed"
        >
          {isLoading ? 'Processing...' : `Pay KES ${amount} with M-Pesa`}
        </button>
      </form>
    </div>
  );
}
```

---

## 5. Summary

| Endpoint | Purpose | Returns |
|----------|---------|---------|
| `POST /stkpush.php` | Initiate an M-Pesa STK Push payment | `CheckoutRequestID` for tracking |
| `POST /statuscheck.php` | Check the status of a pending transaction | `pending`, `success`, or `failure` |

### Payment Flow

```
1. Initiate Payment
2. Get CheckoutRequestID
3. Customer receives M-Pesa prompt on phone
4. Customer enters PIN
5. Query Status (pending → success/failure)
6. Display result to user
```

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.