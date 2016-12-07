#### Paying through SimpliPay will enable the user using any of the payment instrument like Cards and Net-Banking.

Before exploring payment feature you should refer specific SDK features consumption on the basis of scope of the user (Full or Limited scope) [refer for more details](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.--Integrating-CTSAuthLayer)

### Payment Using Debit Card

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *debitCardPayment =
[CTSPaymentOptions debitCardOption:@"set your card number here"
                    cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                               cvv:@"set your cvv here"];

// Set your payment type here
PaymentType *paymentType =

// If you wish to use BillURL follow below signature
[PaymentType PGPayment:@"set your total transaction amount here"
               billUrl:@"set your bill generator URL here" // pass BillURL string
         paymentOption:debitCardPayment
               contact:@"set your contact info here"
               address:@"set your address info here"];
// Optional
// Or if you wish to use CTSBill object follow below signature
[PaymentType PGPayment:@"set your total transaction amount here"
            billObject:@"set your CTSBill object here" // pass CTSBill object
         paymentOption:debitCardPayment
               contact:@"set your contact info here"
               address:@"set your address info here"];

// Pay using simplified payment interface
[paymentLayer requestSimpliPay:paymentType
       andParentViewController:self
             completionHandler:^(CTSPaymentReceipt *paymentReceipt,
                                 NSError *error) {
                 if (error) {
                     NSLog(@"error %@", [error localizedDescription]);
                 }
                 else {
                     NSLog(@"response %@", paymentReceipt.toDictionary);
                 }
             }];
~~~

### Payment Using Credit Card

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *creditCardPayment =
[CTSPaymentOptions creditCardOption:@"set your card number here"
                     cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                                cvv:@"set your cvv here"];

// Set your payment type here
PaymentType *paymentType =

// If you wish to use BillURL follow below signature
[PaymentType PGPayment:@"set your total transaction amount here"
               billUrl:@"set your bill generator URL here" // pass BillURL string
         paymentOption:creditCardPayment
               contact:@"set your contact info here"
               address:@"set your address info here"];
// Optional
// Or if you wish to use CTSBill object follow below signature
[PaymentType PGPayment:@"set your total transaction amount here"
            billObject:@"set your CTSBill object here" // pass CTSBill object
         paymentOption:creditCardPayment
               contact:@"set your contact info here"
               address:@"set your address info here"];

// Pay using simplified payment interface
[paymentLayer requestSimpliPay:paymentType
       andParentViewController:self
             completionHandler:^(CTSPaymentReceipt *paymentReceipt,
                                 NSError *error) {
                 if (error) {
                     NSLog(@"error %@", [error localizedDescription]);
                 }
                 else {
                     NSLog(@"response %@", paymentReceipt.toDictionary);
                 }
             }];
~~~

### Payment Using Net-Banking

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *bankPayment =
[CTSPaymentOptions netBankingOption:@"set your bank name here"
                         issuerCode:@"set your issuer code here"];

// Set your payment type here
PaymentType *paymentType =

// If you wish to use BillURL follow below signature
[PaymentType PGPayment:@"set your total transaction amount here"
               billUrl:@"set your bill generator URL here" // pass BillURL string
         paymentOption:bankPayment
               contact:@"set your contact info here"
               address:@"set your address info here"];
// Optional
// Or if you wish to use CTSBill object follow below signature
[PaymentType PGPayment:@"set your total transaction amount here"
            billObject:@"set your CTSBill object here" // pass CTSBill object
         paymentOption:bankPayment
               contact:@"set your contact info here"
               address:@"set your address info here"];

// Pay using simplified payment interface
[paymentLayer requestSimpliPay:paymentType
       andParentViewController:self
             completionHandler:^(CTSPaymentReceipt *paymentReceipt,
                                 NSError *error) {
                 if (error) {
                     NSLog(@"error %@", [error localizedDescription]);
                 }
                 else {
                     NSLog(@"response %@", paymentReceipt.toDictionary);
                 }
             }];
~~~