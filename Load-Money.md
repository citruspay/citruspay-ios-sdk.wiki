###Load Money into Users Citrus Prepaid Account

Money can be loaded/added into users Citrus account using following method, this can be done using direct payments as well as saved cards.

### Load Money Using Saved Payment Instruments (A.K.A. Tokenized payments)

Saved payment instruments like CC, DC and NB Payments (A.K.A. Tokenized payments) Obtain users saved cards / NB and use this method to pay using saved payment instruments, Citrus server returns a token in each of the saved accounts. You only need send this token and CVV (cvv is not saved along with the other card information only in case of card payment) for doing the payment, rest of the information will be fetched by the Citrus server from its database using this token.

##### Net-Banking Tokenized

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions NetBankingTokenized:@"put your saved accounts token here"];
~~~

##### Or Credit Card Tokenized

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions CreditCardTokenized:@"put your saved accounts token here"
                                   cvv:@"put your cvv here"];
~~~

##### Or Debit Card Tokenized

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions DebitCardTokenized:@"put your saved accounts token here"
                                  cvv:@"put your cvv here"];
~~~

~~~{.m}
// Load money using simplified payment interface
[paymentLayer loadMoney:@"put your total transaction amount here"
              returnURL:@"put your return URL here"
          paymentOption:paymentOption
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

### Load Money Using Net-Banking

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *bankPayment =
[CTSPaymentOptions NetBankingOption:@"put your bank name here"
                         issuerCode:@"put your issuer code here"];

// Load money using simplified payment interface
[paymentLayer loadMoney:@"put your total transaction amount here"
              returnURL:@"put your return URL here"
          paymentOption:bankPayment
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

### Load Money Using Debit Card

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *debitCardPayment =
[CTSPaymentOptions DebitCardOption:@"put your card number here"
                    cardExpiryDate:@"put your expiry date here"//only mm/yyyy format
                               cvv:@"put your cvv here"];

// Load money using simplified payment interface
[paymentLayer loadMoney:@"put your total transaction amount here"
              returnURL:@"put your return URL here"
          paymentOption:debitCardPayment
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

### Load Money Using Credit Card

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *creditCardPayment =
[CTSPaymentOptions CreditCardOption:@"put your card number here"
                     cardExpiryDate:@"put your expiry date here"//only mm/yyyy format
                                cvv:@"put your cvv here"];

// Load money using simplified payment interface
[paymentLayer loadMoney:@"put your total transaction amount here"
              returnURL:@"put your return URL here"
          paymentOption:creditCardPayment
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
