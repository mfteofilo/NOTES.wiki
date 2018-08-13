The Lender Manager is the platform used by KayaCredit (borrower) to search for available loans offered by Lenders. All charges are also computed by this platform.  

## Objective
Provide the borrower portal with all the information on the available offers per lenders. This will lessen the coupling and processing needed on the consumer app's side of things.


## Scope and Limitations

### Client
Only the borrower portal uses this platform.

### Available Loans
* Microfinance
* Personal

New loan types requires coding and enhancement.

### Offers Provisioning
As of now, all lender offers are provisioned in this platform manually.

## Usage
```sh
#> curl http://<host>/loanamount/27000.00/duration/7/unit/MONTHS/loanType/PERSONAL
```

## Sample Output
```json
{
  "offers": [
    {
      "lender": {
        "name": "PERAJET",
        "image": "image pic",
        "enabled": true
      },
      "productName": "PeraJet Loan",
      "productType": "PERSONAL",
      "currency": "PHP",
      "loanAmount": 27000.00,
      "interestRate": 0.1500,
      "amortization": 7907.15,
      "amortizationUnit": "MONTHS",
      "loanProceeds": 27000.00,
      "totalPayments": 55350.00,
      "loanDuration": 7,
      "minDuration": 3,
      "maxDuration": 12,
      "minLoanAmount": 25001.00,
      "maxLoanAmount": 35000.00,
      "charges": {
        "fixedTransactionFee": 0.00,
        "variableTransactionFeeRate": 0.0000,
        "variableTransactionFee": 0.00,
        "totalCharges": 0.00
      }
    },
    {
      "lender": {
        "name": "Test Lender",
        "image": "image uri",
        "enabled": false
      },
      "productName": "Test Lender Personal Loan",
      "productType": "PERSONAL",
      "currency": "PHP",
      "loanAmount": 27000.00,
      "interestRate": 0.1000,
      "amortization": 6557.15,
      "amortizationUnit": "MONTHS",
      "loanProceeds": 25650.00,
      "totalPayments": 45900.00,
      "loanDuration": 7,
      "minDuration": 3,
      "maxDuration": 12,
      "minLoanAmount": 25001.00,
      "maxLoanAmount": 100000.00,
      "charges": {
        "fixedTransactionFee": 0.00,
        "variableTransactionFeeRate": 0.0500,
        "variableTransactionFee": 1350.00,
        "totalCharges": 1350.00
      }
    }
  ]
}
```

### Source Tree
https://github.com/Ayannah/kayacredit/tree/develop/lender-mgr

### Next Release
* Provide an API for lender provisioning (Add/Disable) 