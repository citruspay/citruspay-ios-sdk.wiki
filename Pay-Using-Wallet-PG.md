### Pay Using Wallet PG

#### Paying through Wallet will enable the user using any of the payment instrument like Citrus Cash and/or MVC and/or Cards and/or Net-banking.
The user can choose to pay using just one or a combination of above payment modes.

Following are the steps to implement wallet payments.
* Get Wallet/Get Payment Info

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
The list includes all the saved payment instruments as well as Citrus Cash and MVC as payment modes.

You need to present user with the UI to decide to the user using which payment instrument the user wants to make the payment.

### Initiate Payment

### Payment Using Prepaid (If the prepaid balance is sufficient)

~~~{.m}

CTSPaymentOptions *prepaidPayment = [[CTSPaymentOptions alloc] initWithPrepiadCard];
prepaidPayment.name = @"put your name here";
prepaidPayment.amount = @"put your transaction amount here";

// Initialize the CTSWalletPaymentDetailUpdate Class & create object
CTSWalletPaymentDetailUpdate *paymentDetailUpdate = [[CTSWalletPaymentDetailUpdate alloc] init];

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:prepaidPayment]; 

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator url here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             [UIUtility toastMessageOnScreen:error.localizedDescription];
                         }
                         else {
                             [paymentLayer requestCitrusWalletChargeWithPayment:paymentDetailUpdate
                                                                    withContact:contactInfo
                                                                       withBill:bill
                                                        andParentViewController:self
                                                              completionHandler:^(CTSPaymentTransaction *paymentTransaction,
                                                                                  NSError *error) {
                                                                  if (error) {
                                                                      // Your code to handle error.
                                                                      
                                                                      [UIUtility toastMessageOnScreen:error.localizedDescription];
                                                                  }
                                                                  else {
                                                                      // Your code to handle success.
                                                                      
                                                                      NSLog(@"paymentTransaction.paymentTransaction %@", paymentTransaction.paymentTransaction);
                                                                      [UIUtility toastMessageOnScreen:[NSString stringWithFormat:@"Payment Status: %@", [paymentTransaction.paymentTransaction valueForKey:@"TxStatus"]]];
                                                                  }
                                                                  
                                                              }];
                         }
                         
                     }];

~~~

### Payment Using MVC(Merchant Virtual Currency) (If the MVC balance is sufficient)

~~~{.m}

CTSPaymentOptions *mvcPayment = [[CTSPaymentOptions alloc] initWithMVC];
mvcPayment.name = @"put your name here";
mvcPayment.campaignCode = @"put your campaign code here";
mvcPayment.amount = @"put your transaction amount here";

// Initialize the CTSWalletPaymentDetailUpdate Class & create object
CTSWalletPaymentDetailUpdate *paymentDetailUpdate = [[CTSWalletPaymentDetailUpdate alloc] init];

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:mvcPayment];

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator url here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             [UIUtility toastMessageOnScreen:error.localizedDescription];
                         }
                         else {
                             [paymentLayer requestCitrusWalletChargeWithPayment:paymentDetailUpdate
                                                                    withContact:contactInfo
                                                                       withBill:bill
                                                        andParentViewController:self
                                                              completionHandler:^(CTSPaymentTransaction *paymentTransaction,
                                                                                  NSError *error) {
                                                                  if (error) {
                                                                      // Your code to handle error.
                                                                      
                                                                      [UIUtility toastMessageOnScreen:error.localizedDescription];
                                                                  }
                                                                  else {
                                                                      // Your code to handle success.
                                                                      
                                                                      NSLog(@"paymentTransaction.paymentTransaction %@", paymentTransaction.paymentTransaction);
                                                                      [UIUtility toastMessageOnScreen:[NSString stringWithFormat:@"Payment Status: %@", [paymentTransaction.paymentTransaction valueForKey:@"TxStatus"]]];
                                                                  }
                                                                  
                                                              }];
                         }
                         
                     }];

~~~


### Payment Using Saved Cards

~~~{.m}

CTSPaymentOptions *creditCardTokenizedPayment = [[CTSPaymentOptions alloc] initWithCreditCard]; //if its DC use initWithDebitCard
creditCardTokenizedPayment.savedCardToken = @"put your saved accounts token here"; //you will get from requestPaymentInformationWithCompletionHandler method
creditCardTokenizedPayment.name = @"put your name here";
creditCardTokenizedPayment.cvv = @"put your cvv here";
creditCardTokenizedPayment.amount = @"put your transaction amount here";

// Initialize the CTSWalletPaymentDetailUpdate Class & create object
CTSWalletPaymentDetailUpdate *paymentDetailUpdate = [[CTSWalletPaymentDetailUpdate alloc] init];

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:creditCardTokenizedPayment];

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator url here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             [UIUtility toastMessageOnScreen:error.localizedDescription];
                         }
                         else {
                             [paymentLayer requestCitrusWalletChargeWithPayment:paymentDetailUpdate
                                                                    withContact:contactInfo
                                                                       withBill:bill
                                                        andParentViewController:self
                                                              completionHandler:^(CTSPaymentTransaction *paymentTransaction,
                                                                                  NSError *error) {
                                                                  if (error) {
                                                                      // Your code to handle error.
                                                                      
                                                                      [UIUtility toastMessageOnScreen:error.localizedDescription];
                                                                  }
                                                                  else {
                                                                      // Your code to handle success.
                                                                      
                                                                      NSLog(@"paymentTransaction.paymentTransaction %@", paymentTransaction.paymentTransaction);
                                                                      [UIUtility toastMessageOnScreen:[NSString stringWithFormat:@"Payment Status: %@", [paymentTransaction.paymentTransaction valueForKey:@"TxStatus"]]];
                                                                  }
                                                                  
                                                              }];
                         }
                         
                     }];

~~~

### Payment Using Debit Card

~~~{.m}

CTSPaymentOptions *creditCardPayment = [[CTSPaymentOptions alloc] initWithCreditCard]; //if its DC use initWithDebitCard
creditCardPayment.cardNumber = @"put your card number here";
creditCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
creditCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber]; // fetch card scheme
creditCardPayment.name = @"put your name here";
creditCardPayment.cvv = @"put your cvv here";
creditCardPayment.amount = @"put your transaction amount here";

// Initialize the CTSWalletPaymentDetailUpdate Class & create object
CTSWalletPaymentDetailUpdate *paymentDetailUpdate = [[CTSWalletPaymentDetailUpdate alloc] init];

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:creditCardPayment];

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator url here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             [UIUtility toastMessageOnScreen:error.localizedDescription];
                         }
                         else {
                             [paymentLayer requestCitrusWalletChargeWithPayment:paymentDetailUpdate
                                                                    withContact:contactInfo
                                                                       withBill:bill
                                                        andParentViewController:self
                                                              completionHandler:^(CTSPaymentTransaction *paymentTransaction,
                                                                                  NSError *error) {
                                                                  if (error) {
                                                                      // Your code to handle error.
                                                                      
                                                                      [UIUtility toastMessageOnScreen:error.localizedDescription];
                                                                  }
                                                                  else {
                                                                      // Your code to handle success.
                                                                      
                                                                      NSLog(@"paymentTransaction.paymentTransaction %@", paymentTransaction.paymentTransaction);
                                                                      [UIUtility toastMessageOnScreen:[NSString stringWithFormat:@"Payment Status: %@", [paymentTransaction.paymentTransaction valueForKey:@"TxStatus"]]];
                                                                  }
                                                                  
                                                              }];
                         }
                         
                     }];

~~~

### Payment Using Credit Card

~~~{.m}

CTSPaymentOptions *creditCardPayment = [[CTSPaymentOptions alloc] initWithCreditCard]; //if its DC use initWithDebitCard
creditCardPayment.cardNumber = @"put your card number here";
creditCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
creditCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber]; // fetch card scheme
creditCardPayment.name = @"put your name here";
creditCardPayment.cvv = @"put your cvv here";
creditCardPayment.amount = @"put your transaction amount here";

// Initialize the CTSWalletPaymentDetailUpdate Class & create object
CTSWalletPaymentDetailUpdate *paymentDetailUpdate = [[CTSWalletPaymentDetailUpdate alloc] init];

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:creditCardPayment];

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator url here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             [UIUtility toastMessageOnScreen:error.localizedDescription];
                         }
                         else {
                             [paymentLayer requestCitrusWalletChargeWithPayment:paymentDetailUpdate
                                                                    withContact:contactInfo
                                                                       withBill:bill
                                                        andParentViewController:self
                                                              completionHandler:^(CTSPaymentTransaction *paymentTransaction,
                                                                                  NSError *error) {
                                                                  if (error) {
                                                                      // Your code to handle error.
                                                                      
                                                                      [UIUtility toastMessageOnScreen:error.localizedDescription];
                                                                  }
                                                                  else {
                                                                      // Your code to handle success.
                                                                      
                                                                      NSLog(@"paymentTransaction.paymentTransaction %@", paymentTransaction.paymentTransaction);
                                                                      [UIUtility toastMessageOnScreen:[NSString stringWithFormat:@"Payment Status: %@", [paymentTransaction.paymentTransaction valueForKey:@"TxStatus"]]];
                                                                  }
                                                                  
                                                              }];
                         }
                         
                     }];

~~~

### Payment Using Net-banking

~~~{.m}

CTSPaymentOptions *bankPayment = [[CTSPaymentOptions alloc] initWithNetBanking];
bankPayment.bank = @"put your bank name here";
bankPayment.issuerCode = @"put your issuer code here";
bankPayment.name = @"put your name here";
bankPayment.amount = @"put your transaction amount here";

// Initialize the CTSWalletPaymentDetailUpdate Class & create object
CTSWalletPaymentDetailUpdate *paymentDetailUpdate = [[CTSWalletPaymentDetailUpdate alloc] init];

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:bankPayment];

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator url here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             [UIUtility toastMessageOnScreen:error.localizedDescription];
                         }
                         else {
                             [paymentLayer requestCitrusWalletChargeWithPayment:paymentDetailUpdate
                                                                    withContact:contactInfo
                                                                       withBill:bill
                                                        andParentViewController:self
                                                              completionHandler:^(CTSPaymentTransaction *paymentTransaction,
                                                                                  NSError *error) {
                                                                  if (error) {
                                                                      // Your code to handle error.
                                                                      
                                                                      [UIUtility toastMessageOnScreen:error.localizedDescription];
                                                                  }
                                                                  else {
                                                                      // Your code to handle success.
                                                                      
                                                                      NSLog(@"paymentTransaction.paymentTransaction %@", paymentTransaction.paymentTransaction);
                                                                      [UIUtility toastMessageOnScreen:[NSString stringWithFormat:@"Payment Status: %@", [paymentTransaction.paymentTransaction valueForKey:@"TxStatus"]]];
                                                                  }
                                                                  
                                                              }];
                         }
                         
                     }];

~~~

----

## Split Payments
Split Payments allow the users to pay partial amount using the wallet and remaining amount using other payment options such as Credit Card, Debit Card or Net-banking.

Suppose: Total Transaction Amount is &#8377; 100.
Citrus Cash Balance: &#8377; 50
MVC Balance: &#8377; 30

## Split Payments using MVC + Other Payment Option

~~~{.m}

CTSPaymentOptions *mvcPayment = [[CTSPaymentOptions alloc] initWithMVC];
mvcPayment.name = @"put your name here";
mvcPayment.campaignCode = @"put your campaign code here";
mvcPayment.amount = @"100";

// Initialize the CTSWalletPaymentDetailUpdate Class & create object
CTSWalletPaymentDetailUpdate *paymentDetailUpdate = [[CTSWalletPaymentDetailUpdate alloc] init];

// Set the transaction amount for the particular payment option.
[paymentDetailUpdate addPaymentOptions:mvcPayment];

// Remaining amount to be paid using other payment option is 80.

~~~

##### Netbanking

~~~{.m}

CTSPaymentOptions *bankPayment = [[CTSPaymentOptions alloc] initWithNetBanking];
bankPayment.bank = @"put your bank name here";
bankPayment.issuerCode = @"put your issuer code here";
bankPayment.name = @"put your name here";
bankPayment.amount = @"put your transaction amount here";

// Set the transaction amount for the particular payment option.
[paymentDetailUpdate addPaymentOptions:bankPayment];

~~~

##### Or CreditCard

~~~{.m}

CTSPaymentOptions *creditCardPayment = [[CTSPaymentOptions alloc] initWithCreditCard]; //if its DC use initWithDebitCard
creditCardPayment.cardNumber = @"put your card number here";
creditCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
creditCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber]; // fetch card scheme
creditCardPayment.name = @"put your name here";
creditCardPayment.cvv = @"put your cvv here";
creditCardPayment.amount = @"put your transaction amount here";

// Set the transaction amount for the particular payment option.
[paymentDetailUpdate addPaymentOptions:creditCardPayment];

~~~

##### Or DebitCard

~~~{.m}

CTSPaymentOptions *creditCardPayment = [[CTSPaymentOptions alloc] initWithCreditCard]; //if its DC use initWithDebitCard
creditCardPayment.cardNumber = @"put your card number here";
creditCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
creditCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber]; // fetch card scheme
creditCardPayment.name = @"put your name here";
creditCardPayment.cvv = @"put your cvv here";
creditCardPayment.amount = @"put your transaction amount here";

// Set the transaction amount for the particular payment option.
[paymentDetailUpdate addPaymentOptions:creditCardPayment];

~~~

~~~{.m}

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator url here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             [UIUtility toastMessageOnScreen:error.localizedDescription];
                         }
                         else {
                             [paymentLayer requestCitrusWalletChargeWithPayment:paymentDetailUpdate
                                                                    withContact:contactInfo
                                                                       withBill:bill
                                                        andParentViewController:self
                                                              completionHandler:^(CTSPaymentTransaction *paymentTransaction,
                                                                                  NSError *error) {
                                                                  if (error) {
                                                                      // Your code to handle error.
                                                                      
                                                                      [UIUtility toastMessageOnScreen:error.localizedDescription];
                                                                  }
                                                                  else {
                                                                      // Your code to handle success.
                                                                      
                                                                      NSLog(@"paymentTransaction.paymentTransaction %@", paymentTransaction.paymentTransaction);
                                                                      [UIUtility toastMessageOnScreen:[NSString stringWithFormat:@"Payment Status: %@", [paymentTransaction.paymentTransaction valueForKey:@"TxStatus"]]];
                                                                  }
                                                                  
                                                              }];
                         }
                         
                     }];

~~~

----

## Split Payments using Preapaid + Other Payment Option

~~~{.m}

CTSPaymentOptions *prepaidPayment = [[CTSPaymentOptions alloc] initWithPrepiadCard];
prepaidPayment.name = @"put your name here";
prepaidPayment.amount = @"put your transaction amount here";

// Initialize the CTSWalletPaymentDetailUpdate Class & create object
CTSWalletPaymentDetailUpdate *paymentDetailUpdate = [[CTSWalletPaymentDetailUpdate alloc] init];

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:prepaidPayment];

// Remaining amount to be paid using other payment option is 80.

~~~

##### Netbanking

~~~{.m}
CTSPaymentOptions *bankPayment = [[CTSPaymentOptions alloc] initWithNetBanking];
bankPayment.bank = @"put your bank name here";
bankPayment.issuerCode = @"put your issuer code here";
bankPayment.name = @"put your name here";
bankPayment.amount = @"put your transaction amount here";

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:bankPayment];

~~~

##### Or CreditCard

~~~{.m}
CTSPaymentOptions *creditCardPayment = [[CTSPaymentOptions alloc] initWithCreditCard]; //if its DC use initWithDebitCard
creditCardPayment.cardNumber = @"put your card number here";
creditCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
creditCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber]; // fetch card scheme
creditCardPayment.name = @"put your name here";
creditCardPayment.cvv = @"put your cvv here";
creditCardPayment.amount = @"put your transaction amount here";

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:creditCardPayment];
~~~

##### Or DebitCard

~~~{.m}
CTSPaymentOptions *creditCardPayment = [[CTSPaymentOptions alloc] initWithCreditCard]; //if its DC use initWithDebitCard
creditCardPayment.cardNumber = @"put your card number here";
creditCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
creditCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber]; // fetch card scheme
creditCardPayment.name = @"put your name here";
creditCardPayment.cvv = @"put your cvv here";
creditCardPayment.amount = @"put your transaction amount here";

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:creditCardPayment];

~~~

~~~{.m}

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator url here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             [UIUtility toastMessageOnScreen:error.localizedDescription];
                         }
                         else {
                             [paymentLayer requestCitrusWalletChargeWithPayment:paymentDetailUpdate
                                                                    withContact:contactInfo
                                                                       withBill:bill
                                                        andParentViewController:self
                                                              completionHandler:^(CTSPaymentTransaction *paymentTransaction,
                                                                                  NSError *error) {
                                                                  if (error) {
                                                                      // Your code to handle error.
                                                                      
                                                                      [UIUtility toastMessageOnScreen:error.localizedDescription];
                                                                  }
                                                                  else {
                                                                      // Your code to handle success.
                                                                      
                                                                      NSLog(@"paymentTransaction.paymentTransaction %@", paymentTransaction.paymentTransaction);
                                                                      [UIUtility toastMessageOnScreen:[NSString stringWithFormat:@"Payment Status: %@", [paymentTransaction.paymentTransaction valueForKey:@"TxStatus"]]];
                                                                  }
                                                                  
                                                              }];
                         }
                         
                     }];

~~~

----

## Split Payments using MVC + Prepaid + Other Payment Option

~~~{.m}

CTSPaymentOptions *mvcPayment = [[CTSPaymentOptions alloc] initWithMVC];
mvcPayment.name = @"put your name here";
mvcPayment.campaignCode = @"put your campaign code here";
mvcPayment.amount = @"100";

CTSPaymentOptions *prepaidPayment = [[CTSPaymentOptions alloc] initWithPrepiadCard];
prepaidPayment.name = @"put your name here";
prepaidPayment.amount = @"put your transaction amount here";

// Initialize the CTSWalletPaymentDetailUpdate Class & create object
CTSWalletPaymentDetailUpdate *paymentDetailUpdate = [[CTSWalletPaymentDetailUpdate alloc] init];

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:mvcPayment];

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:prepaidPayment];

// Remaining amount to be paid using other payment option is 80.

~~~

##### Netbanking

~~~{.m}

CTSPaymentOptions *bankPayment = [[CTSPaymentOptions alloc] initWithNetBanking];
bankPayment.bank = @"put your bank name here";
bankPayment.issuerCode = @"put your issuer code here";
bankPayment.name = @"put your name here";
bankPayment.amount = @"put your transaction amount here";

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:bankPayment];

~~~

##### Or CreditCard

~~~{.m}

CTSPaymentOptions *creditCardPayment = [[CTSPaymentOptions alloc] initWithCreditCard]; //if its DC use initWithDebitCard
creditCardPayment.cardNumber = @"put your card number here";
creditCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
creditCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber]; // fetch card scheme
creditCardPayment.name = @"put your name here";
creditCardPayment.cvv = @"put your cvv here";
creditCardPayment.amount = @"put your transaction amount here";

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:creditCardPayment];

~~~

##### Or DebitCard

~~~{.m}

CTSPaymentOptions *creditCardPayment = [[CTSPaymentOptions alloc] initWithCreditCard]; //if its DC use initWithDebitCard
creditCardPayment.cardNumber = @"put your card number here";
creditCardPayment.cardExpiryDate = @"put your expiry date here"; // only mm/yyyy format
creditCardPayment.cardScheme = [CTSUtility fetchCardSchemeForCardNumber:creditCardPayment.cardNumber]; // fetch card scheme
creditCardPayment.name = @"put your name here";
creditCardPayment.cvv = @"put your cvv here";
creditCardPayment.amount = @"put your transaction amount here";

// Add payment option for this transaction amount.
[paymentDetailUpdate addPaymentOptions:creditCardPayment];

~~~

~~~{.m}

[CTSUtility requestBillAmount:@"put your total transaction amount here"
                      billURL:@"put your bill generator url here"
                     callback:^(CTSBill *bill,
                                NSError *error) {
                         if (error) {
                             [UIUtility toastMessageOnScreen:error.localizedDescription];
                         }
                         else {
                             [paymentLayer requestCitrusWalletChargeWithPayment:paymentDetailUpdate
                                                                    withContact:contactInfo
                                                                       withBill:bill
                                                        andParentViewController:self
                                                              completionHandler:^(CTSPaymentTransaction *paymentTransaction,
                                                                                  NSError *error) {
                                                                  if (error) {
                                                                      // Your code to handle error.
                                                                      
                                                                      [UIUtility toastMessageOnScreen:error.localizedDescription];
                                                                  }
                                                                  else {
                                                                      // Your code to handle success.
                                                                      
                                                                      NSLog(@"paymentTransaction.paymentTransaction %@", paymentTransaction.paymentTransaction);
                                                                      [UIUtility toastMessageOnScreen:[NSString stringWithFormat:@"Payment Status: %@", [paymentTransaction.paymentTransaction valueForKey:@"TxStatus"]]];
                                                                  }
                                                                  
                                                              }];
                         }
                         
                     }];

~~~
