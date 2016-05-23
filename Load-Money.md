###Load Money into Users Citrus Prepaid Account

Money can be loaded/added into users Citrus account using following method, this can be done using direct payments as well as saved cards.

### Load Money Using Saved Payment Instruments (A.K.A. Tokenized payments)

Saved payment instruments like CC, DC and NB Payments (A.K.A. Tokenized payments) Obtain users saved cards / NB and use this method to pay using saved payment instruments, Citrus server returns a token in each of the saved accounts. You only need send this token and CVV (cvv is not saved along with the other card information only in case of card payment) for doing the payment, rest of the information will be fetched by the Citrus server from its database using this token.

##### Net-Banking Tokenized

~~~{.m}
// Step 1 - Get All the saved instruments.(requestPaymentInformationWithCompletionHandler method of SDK).
// Step 2 - Display List on the UI.
// Step 3 - If option selected by user is Netbanking Option, set Netbanking Option to NetBankingTokenized method.

// Parse the selected paymentOptionsList dictionary to CTSConsumerProfileDetails model object
JSONModelError* jsonError;
CTSConsumerProfileDetails* consumerProfileDetails = [[CTSConsumerProfileDetails alloc]
                                                     initWithDictionary:[consumerProfile.paymentOptionsList
                                                                         objectAtIndex:selectedRow]
                                                     error:&jsonError];

// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions NetBankingTokenized:consumerProfileDetails];
~~~

##### Or Credit Card Tokenized

~~~{.m}
// Step 1 - Get All the saved instruments.(requestPaymentInformationWithCompletionHandler method of SDK).
// Step 2 - Display List on the UI.
// Step 3 - If option selected by user is CardOption, call set CVV method and set payment option to CreditCardTokenized method.

// Parse the selected paymentOptionsList dictionary to CTSConsumerProfileDetails model object
JSONModelError* jsonError;
CTSConsumerProfileDetails* consumerProfileDetails = [[CTSConsumerProfileDetails alloc]
                                                     initWithDictionary:[consumerProfile.paymentOptionsList
                                                                         objectAtIndex:selectedRow]
                                                     error:&jsonError];

// Set the CVV for cardOption
[consumerProfileDetails setCvv:@"set your cvv here"];

// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions CreditCardTokenized:consumerProfileDetails];
~~~

##### Or Debit Card Tokenized

~~~{.m}
// Step 1 - Get All the saved instruments.(requestPaymentInformationWithCompletionHandler method of SDK).
// Step 2 - Display List on the UI.
// Step 3 - If option selected by user is CardOption, call set CVV method and set payment option to DebitCardTokenized method.

// Parse the selected paymentOptionsList dictionary to CTSConsumerProfileDetails model object
JSONModelError* jsonError;
CTSConsumerProfileDetails* consumerProfileDetails = [[CTSConsumerProfileDetails alloc]
                                                     initWithDictionary:[consumerProfile.paymentOptionsList
                                                                         objectAtIndex:selectedRow]
                                                     error:&jsonError];

// Set the CVV for cardOption
[consumerProfileDetails setCvv:@"set your cvv here"];

// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions DebitCardTokenized:consumerProfileDetails];
~~~

~~~{.m}
// Load money using simplified payment interface
[paymentLayer requestLoadMoney:@"set your total transaction amount here"
                     returnURL:@"set your return URL here"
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
[CTSPaymentOptions NetBankingOption:@"set your bank name here"
                         issuerCode:@"set your issuer code here"];

// Load money using simplified payment interface
[paymentLayer requestLoadMoney:@"set your total transaction amount here"
                     returnURL:@"set your return URL here"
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
[CTSPaymentOptions DebitCardOption:@"set your card number here"
                    cardExpiryDate:@"set your expiry date here"//only mm/yyyy format
                               cvv:@"set your cvv here"];

// Load money using simplified payment interface
[paymentLayer requestLoadMoney:@"set your total transaction amount here"
                     returnURL:@"set your return URL here"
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
[CTSPaymentOptions CreditCardOption:@"set your card number here"
                     cardExpiryDate:@"set your expiry date here"//only mm/yyyy format
                                cvv:@"set your cvv here"];

// Load money using simplified payment interface
[paymentLayer requestLoadMoney:@"set your total transaction amount here"
                     returnURL:@"set your return URL here"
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
