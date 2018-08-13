## Loan Application Diagram

![](https://github.com/Ayannah/kayacredit/blob/develop/wiki_imgs/BORROWER'S%20LOAN%20APPLICATION.JPG)

## Flow

1. User searches for loan offerings from KayaCredit.
2. KayaCredit borrower portal makes a call to LenderMgr App, to search for all loan offers for the search parameters indicated by borrower/user.
3. Borrower then selects, reviews and confirms acceptance of Terms & Conditions of KayaCredit
4. KayaCredit confirms and processes the loan application.
5. Loan Applications are then scored via the [Scoring API](https://github.com/Ayannah/adatos-scoring/wiki) and passed to a message queue/broker


The borrower portal process ends upon putting the messages (loan application) on the message broker. This is one of the major changes for this version of KayaCredit. The market place application is no longer aware of the Lender platform.


## Lender Portal
As of this writing, the Lender platform is still being developed. Functions are limited to viewing and approval of loan applications.




