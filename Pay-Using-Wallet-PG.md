### Pay Using Wallet PG

#### Paying through Wallet will enable the user using any of the payment instrument like Prepaid and/or MVC and/or Cards and/or Net-Banking.
The user can choose to pay using just one or a combination of above payment modes.

* Get Wallet / Get Payment Info

Use following code to get the saved payment instruments, a Saved payment instruments also will have a token which looks like this 5115669e6129247a1e7a3599ea58e947, this can be used for payment using this instruments. you won't need to collect the card / NB information except CVV from user again.

~~~{.m}

[proifleLayer requestPaymentInformationWithCompletionHandler:^(CTSConsumerProfile *consumerProfile,
                                                               NSError *error)  {
    if  (error  ==  nil)  {
        // Your code to handle success.
        
        // get saved NetBanking payment options
        NSArray  *netBankingArray = consumerProfile.getSavedNBPaymentOptions;
        NSLog(@"netBankingArray %@", netBankingArray);
        
        // get saved Debit cards payment options
        NSArray  *debitCardArray = consumerProfile.getSavedDCPaymentOptions;
        NSLog(@"debitCardArray %@", debitCardArray);
        
        // get saved Credit cards payment options
        NSArray  *creditCardArray = consumerProfile.getSavedCCPaymentOptions;
        NSLog(@"creditCardArray %@", creditCardArray);
        
        if ([consumerProfile.paymentOptionsList count]) {
            //process the saved accounts here
        }
        else {
            // no saved accounts
        }
    }
    else {
        // Your code to handle error.
    }
}];

~~~

This will return the list of payment options for the logged in user.
The list includes all the saved payment instruments as well as Prepaid and MVC as payment modes.

You need to present user with the UI to decide to the user using which payment instrument the user wants to make the payment.

Following are the steps to implement wallet payments.

### Initiate Payment

### Payment Using Prepaid (If the Prepaid balance is sufficient)

~~~{.m}

// Create object for CTSPaymentOptionsList Class to collect PaymentOptions.
CTSPaymentOptionsList *paymentOptionsList = [CTSPaymentOptionsList new];

CTSPaymentOptions *prepaidPayment = [CTSPaymentOptions PrepaidOption];

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"put your transaction amount here"
                              forPayment:prepaidPayment];

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator URL here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             
                             [UIUtility toastMessageOnScreen:
                              [error localizedDescription]];
                         }
                         else {
                             [paymentLayer requestWalletPGPayment:paymentOptionsList
                                                      withContact:contactInfo
                                                         withBill:bill
                                          andParentViewController:self
                                                completionHandler:^(CTSPaymentTransaction *
                                                                    paymentTransaction,
                                                                    NSError *error) {
                                                    if (error) {
                                                        // Your code to handle error.
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [error localizedDescription]];
                                                    }
                                                    else {
                                                        // Your code to handle success.
                                                        
                                                        NSLog(@"response %@",
                                                              paymentTransaction.paymentTransaction);
                                                        
                                                        NSString *paymentStatus =
                                                        paymentTransaction.paymentTransaction[@"TxStatus"];
                                                        
                                                        if ([paymentStatus length] == 0) {
                                                            paymentStatus =
                                                            paymentTransaction.paymentTransaction[@"Reason"];
                                                        }
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [NSString stringWithFormat:@"Payment Status: %@",
                                                          paymentStatus]];
                                                    }
                                                    
                                                }];
                         }
                         
                     }];

~~~

### Payment Using MVC (Merchant Virtual Currency) (If the MVC balance is sufficient)

~~~{.m}

// Create object for CTSPaymentOptionsList Class to collect PaymentOptions.
CTSPaymentOptionsList *paymentOptionsList = [CTSPaymentOptionsList new];

CTSPaymentOptions *mvcPayment = [CTSPaymentOptions MVCOption];
mvcPayment.campaignCode = @"put your campaign code here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"put your transaction amount here"
                              forPayment:mvcPayment];

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator URL here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             
                             [UIUtility toastMessageOnScreen:
                              [error localizedDescription]];
                         }
                         else {
                             [paymentLayer requestWalletPGPayment:paymentOptionsList
                                                      withContact:contactInfo
                                                         withBill:bill
                                          andParentViewController:self
                                                completionHandler:^(CTSPaymentTransaction *
                                                                    paymentTransaction,
                                                                    NSError *error) {
                                                    if (error) {
                                                        // Your code to handle error.
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [error localizedDescription]];
                                                    }
                                                    else {
                                                        // Your code to handle success.
                                                        
                                                        NSLog(@"response %@",
                                                              paymentTransaction.paymentTransaction);
                                                        
                                                        NSString *paymentStatus =
                                                        paymentTransaction.paymentTransaction[@"TxStatus"];
                                                        
                                                        if ([paymentStatus length] == 0) {
                                                            paymentStatus =
                                                            paymentTransaction.paymentTransaction[@"Reason"];
                                                        }
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [NSString stringWithFormat:@"Payment Status: %@",
                                                          paymentStatus]];
                                                    }
                                                    
                                                }];
                         }
                         
                     }];

~~~


### Payment Using Saved Payment Instruments (A.K.A. Tokenized payments)

Saved payment instruments like CC, DC and NB Payments (A.K.A. Tokenized payments) Obtain users saved cards / NB and use this method to pay using saved payment instruments, Citrus server returns a token in each of the saved accounts. You only need send this token and CVV (cvv is not saved along with the other card information only in case of card payment) for doing the payment, rest of the information will be fetched by the Citrus server from its database using this token.

~~~{.m}

// Create object for CTSPaymentOptionsList Class to collect PaymentOptions.
CTSPaymentOptionsList *paymentOptionsList = [CTSPaymentOptionsList new];

CTSPaymentOptions *creditCardTokenizedPayment = [CTSPaymentOptions CreditCardOption];
creditCardTokenizedPayment.savedCardToken = @"put your saved accounts token here";
creditCardTokenizedPayment.name = @"put your name here";
creditCardTokenizedPayment.cvv = @"put your cvv here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"put your transaction amount here"
                              forPayment:creditCardTokenizedPayment];

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator URL here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             
                             [UIUtility toastMessageOnScreen:
                              [error localizedDescription]];
                         }
                         else {
                             [paymentLayer requestWalletPGPayment:paymentOptionsList
                                                      withContact:contactInfo
                                                         withBill:bill
                                          andParentViewController:self
                                                completionHandler:^(CTSPaymentTransaction *
                                                                    paymentTransaction,
                                                                    NSError *error) {
                                                    if (error) {
                                                        // Your code to handle error.
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [error localizedDescription]];
                                                    }
                                                    else {
                                                        // Your code to handle success.
                                                        
                                                        NSLog(@"response %@",
                                                              paymentTransaction.paymentTransaction);
                                                        
                                                        NSString *paymentStatus =
                                                        paymentTransaction.paymentTransaction[@"TxStatus"];
                                                        
                                                        if ([paymentStatus length] == 0) {
                                                            paymentStatus =
                                                            paymentTransaction.paymentTransaction[@"Reason"];
                                                        }
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [NSString stringWithFormat:@"Payment Status: %@",
                                                          paymentStatus]];
                                                    }
                                                    
                                                }];
                         }
                         
                     }];

~~~

### Payment Using Net-Banking

~~~{.m}

// Create object for CTSPaymentOptionsList Class to collect PaymentOptions.
CTSPaymentOptionsList *paymentOptionsList = [CTSPaymentOptionsList new];

CTSPaymentOptions *bankPayment = [CTSPaymentOptions NetBankingOption];
bankPayment.bank = @"put your bank name here";
bankPayment.issuerCode = @"put your issuer code here";
bankPayment.name = @"put your name here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"put your transaction amount here"
                              forPayment:bankPayment];

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator URL here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             
                             [UIUtility toastMessageOnScreen:
                              [error localizedDescription]];
                         }
                         else {
                             [paymentLayer requestWalletPGPayment:paymentOptionsList
                                                      withContact:contactInfo
                                                         withBill:bill
                                          andParentViewController:self
                                                completionHandler:^(CTSPaymentTransaction *
                                                                    paymentTransaction,
                                                                    NSError *error) {
                                                    if (error) {
                                                        // Your code to handle error.
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [error localizedDescription]];
                                                    }
                                                    else {
                                                        // Your code to handle success.
                                                        
                                                        NSLog(@"response %@",
                                                              paymentTransaction.paymentTransaction);
                                                        
                                                        NSString *paymentStatus =
                                                        paymentTransaction.paymentTransaction[@"TxStatus"];
                                                        
                                                        if ([paymentStatus length] == 0) {
                                                            paymentStatus =
                                                            paymentTransaction.paymentTransaction[@"Reason"];
                                                        }
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [NSString stringWithFormat:@"Payment Status: %@",
                                                          paymentStatus]];
                                                    }
                                                    
                                                }];
                         }
                         
                     }];

~~~

### Payment Using Debit Card

~~~{.m}

// Create object for CTSPaymentOptionsList Class to collect PaymentOptions.
CTSPaymentOptionsList *paymentOptionsList = [CTSPaymentOptionsList new];

CTSPaymentOptions *debitCardPayment = [CTSPaymentOptions DebitCardOption];
debitCardPayment.cardNumber = @"put your card number here";
debitCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
debitCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber];
debitCardPayment.name = @"put your name here";
debitCardPayment.cvv = @"put your cvv here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"put your transaction amount here"
                              forPayment:debitCardPayment];

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator URL here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             
                             [UIUtility toastMessageOnScreen:
                              [error localizedDescription]];
                         }
                         else {
                             [paymentLayer requestWalletPGPayment:paymentOptionsList
                                                      withContact:contactInfo
                                                         withBill:bill
                                          andParentViewController:self
                                                completionHandler:^(CTSPaymentTransaction *
                                                                    paymentTransaction,
                                                                    NSError *error) {
                                                    if (error) {
                                                        // Your code to handle error.
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [error localizedDescription]];
                                                    }
                                                    else {
                                                        // Your code to handle success.
                                                        
                                                        NSLog(@"response %@",
                                                              paymentTransaction.paymentTransaction);
                                                        
                                                        NSString *paymentStatus =
                                                        paymentTransaction.paymentTransaction[@"TxStatus"];
                                                        
                                                        if ([paymentStatus length] == 0) {
                                                            paymentStatus =
                                                            paymentTransaction.paymentTransaction[@"Reason"];
                                                        }
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [NSString stringWithFormat:@"Payment Status: %@",
                                                          paymentStatus]];
                                                    }
                                                    
                                                }];
                         }
                         
                     }];

~~~

### Payment Using Credit Card

~~~{.m}

// Create object for CTSPaymentOptionsList Class to collect PaymentOptions.
CTSPaymentOptionsList *paymentOptionsList = [CTSPaymentOptionsList new];

CTSPaymentOptions *creditCardPayment = [CTSPaymentOptions CreditCardOption];
creditCardPayment.cardNumber = @"put your card number here";
creditCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
creditCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber];
creditCardPayment.name = @"put your name here";
creditCardPayment.cvv = @"put your cvv here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"put your transaction amount here"
                              forPayment:creditCardPayment];

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator URL here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             
                             [UIUtility toastMessageOnScreen:
                              [error localizedDescription]];
                         }
                         else {
                             [paymentLayer requestWalletPGPayment:paymentOptionsList
                                                      withContact:contactInfo
                                                         withBill:bill
                                          andParentViewController:self
                                                completionHandler:^(CTSPaymentTransaction *
                                                                    paymentTransaction,
                                                                    NSError *error) {
                                                    if (error) {
                                                        // Your code to handle error.
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [error localizedDescription]];
                                                    }
                                                    else {
                                                        // Your code to handle success.
                                                        
                                                        NSLog(@"response %@",
                                                              paymentTransaction.paymentTransaction);
                                                        
                                                        NSString *paymentStatus =
                                                        paymentTransaction.paymentTransaction[@"TxStatus"];
                                                        
                                                        if ([paymentStatus length] == 0) {
                                                            paymentStatus =
                                                            paymentTransaction.paymentTransaction[@"Reason"];
                                                        }
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [NSString stringWithFormat:@"Payment Status: %@",
                                                          paymentStatus]];
                                                    }
                                                }];
                         }
                     }];

~~~

----

## Split Payments
Split Payments allow the users to pay partial amount using the wallet and remaining amount using other payment options such as Credit Card, Debit Card or Net-banking.

Suppose: Total Transaction Amount is &#8377; 100,
Prepaid Balance: &#8377; 50 and MVC Balance: &#8377; 50

## Split Payments using MVC + Prepaid

~~~{.m}

// Create object for CTSPaymentOptionsList Class to collect PaymentOptions.
CTSPaymentOptionsList *paymentOptionsList = [CTSPaymentOptionsList new];

CTSPaymentOptions *mvcPayment = [CTSPaymentOptions MVCOption];
mvcPayment.campaignCode = @"VCASH";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"50"
                              forPayment:mvcPayment];

// Remaining amount to be paid using other payment option is 50.

~~~

##### Prepaid

~~~{.m}

CTSPaymentOptions *prepaidPayment = [CTSPaymentOptions PrepaidOption];

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"50"
                              forPayment:prepaidPayment];

~~~

~~~{.m}

[CTSUtility requestBillAmount:@"100"
                      billURL:@"put your bill generator URL here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             
                             [UIUtility toastMessageOnScreen:
                              [error localizedDescription]];
                         }
                         else {
                             [paymentLayer requestWalletPGPayment:paymentOptionsList
                                                      withContact:contactInfo
                                                         withBill:bill
                                          andParentViewController:self
                                                completionHandler:^(CTSPaymentTransaction *
                                                                    paymentTransaction,
                                                                    NSError *error) {
                                                    if (error) {
                                                        // Your code to handle error.
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [error localizedDescription]];
                                                    }
                                                    else {
                                                        // Your code to handle success.
                                                        
                                                        NSLog(@"response %@",
                                                              paymentTransaction.paymentTransaction);
                                                        
                                                        NSString *paymentStatus =
                                                        paymentTransaction.paymentTransaction[@"TxStatus"];
                                                        
                                                        if ([paymentStatus length] == 0) {
                                                            paymentStatus =
                                                            paymentTransaction.paymentTransaction[@"Reason"];
                                                        }
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [NSString stringWithFormat:@"Payment Status: %@",
                                                          paymentStatus]];
                                                    }
                                                }];
                         }
                     }];

~~~

## Split Payments using MVC + Other Payment Option

~~~{.m}

// Create object for CTSPaymentOptionsList Class to collect PaymentOptions.
CTSPaymentOptionsList *paymentOptionsList = [CTSPaymentOptionsList new];

CTSPaymentOptions *mvcPayment = [CTSPaymentOptions MVCOption];
mvcPayment.campaignCode = @"VCASH";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"50"
                              forPayment:mvcPayment];

// Remaining amount to be paid using other payment option is 50.

~~~

##### Net-Banking

~~~{.m}

CTSPaymentOptions *bankPayment = [CTSPaymentOptions NetBankingOption];
bankPayment.bank = @"put your bank name here";
bankPayment.issuerCode = @"put your issuer code here";
bankPayment.name = @"put your name here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"50"
                              forPayment:bankPayment];

~~~

##### Or Credit Card

~~~{.m}

CTSPaymentOptions *creditCardPayment = [CTSPaymentOptions CreditCardOption];
creditCardPayment.cardNumber = @"put your card number here";
creditCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
creditCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber];
creditCardPayment.name = @"put your name here";
creditCardPayment.cvv = @"put your cvv here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"50"
                              forPayment:creditCardPayment];

~~~

##### Or Debit Card

~~~{.m}

CTSPaymentOptions *debitCardPayment = [CTSPaymentOptions DebitCardOption];
debitCardPayment.cardNumber = @"put your card number here";
debitCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
debitCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber];
debitCardPayment.name = @"put your name here";
debitCardPayment.cvv = @"put your cvv here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"50"
                              forPayment:debitCardPayment];

~~~

~~~{.m}

[CTSUtility requestBillAmount:@"100"
                      billURL:@"put your bill generator URL here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             
                             [UIUtility toastMessageOnScreen:
                              [error localizedDescription]];
                         }
                         else {
                             [paymentLayer requestWalletPGPayment:paymentOptionsList
                                                      withContact:contactInfo
                                                         withBill:bill
                                          andParentViewController:self
                                                completionHandler:^(CTSPaymentTransaction *
                                                                    paymentTransaction,
                                                                    NSError *error) {
                                                    if (error) {
                                                        // Your code to handle error.
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [error localizedDescription]];
                                                    }
                                                    else {
                                                        // Your code to handle success.
                                                        
                                                        NSLog(@"response %@",
                                                              paymentTransaction.paymentTransaction);
                                                        
                                                        NSString *paymentStatus =
                                                        paymentTransaction.paymentTransaction[@"TxStatus"];
                                                        
                                                        if ([paymentStatus length] == 0) {
                                                            paymentStatus =
                                                            paymentTransaction.paymentTransaction[@"Reason"];
                                                        }
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [NSString stringWithFormat:@"Payment Status: %@",
                                                          paymentStatus]];
                                                    }
                                                }];
                         }
                     }];

~~~

----

## Split Payments using Preapaid + Other Payment Option

~~~{.m}

// Create object for CTSPaymentOptionsList Class to collect PaymentOptions.
CTSPaymentOptionsList *paymentOptionsList = [CTSPaymentOptionsList new];

CTSPaymentOptions *prepaidPayment = [CTSPaymentOptions PrepaidOption];

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"50"
                              forPayment:prepaidPayment];

// Remaining amount to be paid using other payment option is 50.

~~~

##### Net-Banking

~~~{.m}
CTSPaymentOptions *bankPayment = [CTSPaymentOptions NetBankingOption];
bankPayment.bank = @"put your bank name here";
bankPayment.issuerCode = @"put your issuer code here";
bankPayment.name = @"put your name here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"50"
                              forPayment:bankPayment];

~~~

##### Or Credit Card

~~~{.m}

CTSPaymentOptions *creditCardPayment = [CTSPaymentOptions CreditCardOption];
creditCardPayment.cardNumber = @"put your card number here";
creditCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
creditCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber];
creditCardPayment.name = @"put your name here";
creditCardPayment.cvv = @"put your cvv here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"50"
                              forPayment:creditCardPayment];

~~~

##### Or Debit Card

~~~{.m}

CTSPaymentOptions *debitCardPayment = [CTSPaymentOptions DebitCardOption];
debitCardPayment.cardNumber = @"put your card number here";
debitCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
debitCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber];
debitCardPayment.name = @"put your name here";
debitCardPayment.cvv = @"put your cvv here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"50"
                              forPayment:debitCardPayment];

~~~

~~~{.m}

[CTSUtility requestBillAmount:@"100"
                      billURL:@"put your bill generator URL here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             
                             [UIUtility toastMessageOnScreen:
                              [error localizedDescription]];
                         }
                         else {
                             [paymentLayer requestWalletPGPayment:paymentOptionsList
                                                      withContact:contactInfo
                                                         withBill:bill
                                          andParentViewController:self
                                                completionHandler:^(CTSPaymentTransaction *
                                                                    paymentTransaction,
                                                                    NSError *error) {
                                                    if (error) {
                                                        // Your code to handle error.
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [error localizedDescription]];
                                                    }
                                                    else {
                                                        // Your code to handle success.
                                                        
                                                        NSLog(@"response %@",
                                                              paymentTransaction.paymentTransaction);
                                                        
                                                        NSString *paymentStatus =
                                                        paymentTransaction.paymentTransaction[@"TxStatus"];
                                                        
                                                        if ([paymentStatus length] == 0) {
                                                            paymentStatus =
                                                            paymentTransaction.paymentTransaction[@"Reason"];
                                                        }
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [NSString stringWithFormat:@"Payment Status: %@",
                                                          paymentStatus]];
                                                    }
                                                }];
                         }
                     }];

~~~

----

## Split Payments using MVC + Prepaid + Other Payment Option

~~~{.m}

// Create object for CTSPaymentOptionsList Class to collect PaymentOptions.
CTSPaymentOptionsList *paymentOptionsList = [CTSPaymentOptionsList new];

CTSPaymentOptions *mvcPayment = [CTSPaymentOptions MVCOption];
mvcPayment.campaignCode = @"VCASH";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"20"
                              forPayment:mvcPayment];

// Remaining amount to be paid using other payment option is 80.

~~~

~~~{.m}

CTSPaymentOptions *prepaidPayment = [CTSPaymentOptions PrepaidOption];

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"20"
                              forPayment:prepaidPayment];

// Remaining amount to be paid using other payment option is 60.

~~~

##### Net-Banking

~~~{.m}

CTSPaymentOptions *bankPayment = [CTSPaymentOptions NetBankingOption];
bankPayment.bank = @"put your bank name here";
bankPayment.issuerCode = @"put your issuer code here";
bankPayment.name = @"put your name here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"60"
                              forPayment:bankPayment];

~~~

##### Or Credit Card

~~~{.m}

CTSPaymentOptions *creditCardPayment = [CTSPaymentOptions CreditCardOption];
creditCardPayment.cardNumber = @"put your card number here";
creditCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
creditCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber];
creditCardPayment.name = @"put your name here";
creditCardPayment.cvv = @"put your cvv here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"60"
                              forPayment:creditCardPayment];

~~~

##### Or Debit Card

~~~{.m}

CTSPaymentOptions *debitCardPayment = [CTSPaymentOptions DebitCardOption];
debitCardPayment.cardNumber = @"put your card number here";
debitCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
debitCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber];
debitCardPayment.name = @"put your name here";
debitCardPayment.cvv = @"put your cvv here";

// Set the transaction amount for this payment option.
[paymentOptionsList setTransactionAmount:@"60"
                              forPayment:debitCardPayment];

~~~

~~~{.m}

[CTSUtility requestBillAmount:@"100"
                      billURL:@"put your bill generator URL here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             
                             [UIUtility toastMessageOnScreen:
                              [error localizedDescription]];
                         }
                         else {
                             [paymentLayer requestWalletPGPayment:paymentOptionsList
                                                      withContact:contactInfo
                                                         withBill:bill
                                          andParentViewController:self
                                                completionHandler:^(CTSPaymentTransaction *
                                                                    paymentTransaction,
                                                                    NSError *error) {
                                                    if (error) {
                                                        // Your code to handle error.
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [error localizedDescription]];
                                                    }
                                                    else {
                                                        // Your code to handle success.
                                                        
                                                        NSLog(@"response %@",
                                                              paymentTransaction.paymentTransaction);
                                                        
                                                        NSString *paymentStatus =
                                                        paymentTransaction.paymentTransaction[@"TxStatus"];
                                                        
                                                        if ([paymentStatus length] == 0) {
                                                            paymentStatus =
                                                            paymentTransaction.paymentTransaction[@"Reason"];
                                                        }
                                                        
                                                        [UIUtility toastMessageOnScreen:
                                                         [NSString stringWithFormat:@"Payment Status: %@",
                                                          paymentStatus]];
                                                    }
                                                }];
                         }
                     }];

~~~
