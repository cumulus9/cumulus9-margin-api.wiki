This document defines the required structure for the portfolio payload when interacting with our REST API. To ensure accurate processing, the payload must adhere strictly to the outlined specifications.

The portfolio payload should be an array of JSON objects, each conforming to one of the predefined structures described below. A single portfolio payload can include multiple structures, provided every object in the array strictly matches one of the formats listed.

### 1. ETD (Exchange-Traded Derivatives)

| Key               | Description                                | Required |
| ----------------- | ------------------------------------------ | -------- |
| `account_code`    | Unique identifier for the trading account. | Yes      |
| `exchange_code`   | Code representing the exchange.            | Yes      |
| `contract_code`   | Code for the specific contract.            | Yes      |
| `contract_type`   | Type of contract, e.g., future or option.  | Yes      |
| `contract_strike` | Strike price for options contracts.        | No       |
| `contract_expiry` | Expiry date of the contract.               | Yes      |
| `net_position`    | Net position of the contract.              | Yes      |
| `account_type`    | Type of trading account.                   | No       |

### 2. FI (Fixed Income)

| Key                | Description                                | Required |
| ------------------ | ------------------------------------------ | -------- |
| `account_code`     | Unique identifier for the trading account. | Yes      |
| `currency`         | Currency of the financial instrument.      | Yes      |
| `contract_type`    | Type of fixed income contract.             | Yes      |
| `maturity`         | Maturity date of the instrument.           | Yes      |
| `coupon_rate`      | Coupon rate of the instrument.             | Yes      |
| `coupon_frequency` | Frequency of coupon payments.              | Yes      |
| `notional`         | Notional value of the contract.            | Yes      |

### 3. FI by CUSIP

| Key            | Description                                | Required |
| -------------- | ------------------------------------------ | -------- |
| `account_code` | Unique identifier for the trading account. | Yes      |
| `cusip`        | CUSIP identifier for the instrument.       | Yes      |
| `notional`     | Notional value of the instrument.          | Yes      |

### 4. CRIF (Common Risk Interchange Format)

| Key                   | Description                                | Required |
| --------------------- | ------------------------------------------ | -------- |
| `valuation_date`      | Date for valuation calculations.           | No       |
| `end_date`            | End date for the period.                   | No       |
| `account_code`        | Unique identifier for the trading account. | Yes      |
| `im_model`            | Initial margin model used.                 | No       |
| `trade_id`            | Unique identifier for the trade.           | No       |
| `product_class`       | Product classification of the instrument.  | Yes      |
| `risk_type`           | Type of risk associated.                   | Yes      |
| `qualifier`           | Qualifier for the risk type.               | Yes      |
| `bucket`              | Risk bucket classification.                | Yes      |
| `label1`              | Additional label for risk classification.  | Yes      |
| `label2`              | Second label for risk classification.      | Yes      |
| `collect_regulations` | Applicable collection regulations.         | No       |
| `post_regulations`    | Applicable posting regulations.            | No       |
| `amount`              | Amount in the instrument’s currency.       | No       |
| `amount_currency`     | Currency for the specified amount.         | No       |
| `amount_usd`          | Amount converted to USD.                   | Yes      |

### 5. FX (Forex)

| Key             | Description                                | Required |
| --------------- | ------------------------------------------ | -------- |
| `account_code`  | Unique identifier for the trading account. | Yes      |
| `currency_pair` | Currency pair                              | Yes      |
| `contract_type` | FWD/SPOT                                   | Yes      |
| `expiry`        | Maturity date of the instrument.           | Yes      |
| `amount`        | Total amount                               | Yes      |

---

## Notes

1. **Mandatory Fields**: Ensure all fields marked as required are included in the payload.
2. **Optional Fields**: Fields marked as not required can be omitted, but including them will provide more detail for better processing.
3. **JSON Format**: The payload must be formatted as valid JSON.
