### SimpliPay

#### Paying through SimpliPay will enable the user using any of the payment instrument like Prepaid and/or MVC and/or Cards and/or Net-Banking.
The user can choose to pay using just one or a combination of above payment modes.

Before exploring payment feature you should refer specific SDK features consumption on the basis of scope of the user (Full or Limited scope) [refer for more details](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.--Integrating-CTSAuthLayer)

#### Update / Store User's Payment Information 
Once you have successfully Linked the user you can now store cards/net-banking accounts. 
There are two types of cards that's can be saved Credit and Debit.

##### Net-Banking

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions netBankingOption:@"set your bank name here"
                         issuerCode:@"set your issuer code here"];
~~~

##### Or Credit Card

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions creditCardOption:@"set your card number here"
                     cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                                cvv:nil];
~~~

##### Or Debit Card

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions debitCardOption:@"set your card number here"
                    cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                               cvv:nil];
~~~

##### Update Payment Information

~~~{.m}
// Configure your request here.
[proifleLayer updatePaymentInformation:paymentOption
                 withCompletionHandler:^(NSError *error) {
                     if (error) {
                         NSLog(@"error %@", [error localizedDescription]);
                     }
                     else {
                         NSLog(@"succesfully card saved \n%@",paymentOptions.cardNumber);
                     }
                 }];
~~~

#### Get Wallet / Request Payment Information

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

Following are the steps to implement simplified payments interface.

### Calculate Payment Distribution

This will return you amount distribution on basis of entered transaction amount & help you to determine further payment option is required or not to complete the split payment.

Suppose: Total Transaction Amount is &#8377; 100,
Prepaid Balance: &#8377; 50 and MVC Balance: &#8377; 0

~~~{.m}
{
    "useMVC": "NO",
    "useCash": "YES",
    "enoughMVCAndCash": "NO",
    "mvcAmount": "0.0"
    "cashAmount": "50.0",
    "remainingAmount": "50.0",
    "totalAmount": "100.00",
}
~~~

Or Suppose: Total Transaction Amount is &#8377; 100,
Prepaid Balance: &#8377; 50 and MVC Balance: &#8377; 50

~~~{.m}
{
    "useMVC": "YES",
    "useCash": "YES",
    "enoughMVCAndCash": "YES",
    "mvcAmount": "50.0"
    "cashAmount": "50.0",
    "remainingAmount": "0.0",
    "totalAmount": "100.00",
}
~~~

It will return you determinant response & you to have manage further required payment option on the basis "enoughMVCAndCash" bool value & split your amount to proceed further. 

Overall this will useful when your planing to display users consumer profile (saved accounts) & on the basis of this response you can easily manage payment selection to proceed further.

~~~{.m}
[paymentLayer requestCalculatePaymentDistribution:@"set your total transaction amount here"
                                completionHandler:^(CTSSimpliChargeDistribution *amountDistribution,
                                                    NSError *error) {
                                    if (error) {
                                        NSLog(@"error %@", [error localizedDescription]);
                                    }
                                    else {
                                        CTSPaymentOptions *debitCardPayment = nil;
                                        if (!amountDistribution.enoughMVCAndCash) {
                                            debitCardPayment = [CTSPaymentOptions
                                                                debitCardOption:@"4111111111111111"
                                                                cardExpiryDate:@"01/18"
                                                                cvv:@"000"];
                                        }
                                        // Pay using simplified payment interface
                                        [paymentLayer requestSimpliPay:amountDistribution.totalAmount
                                                               billURL:BillUrl
                                                         paymentOption:debitCardPayment
                                                                useMVC:amountDistribution.useMVC
                                                               useCash:amountDistribution.useCash
                                                       useDynamicPrice:NO
                                                              ruleInfo:nil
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
                                    }
                                }];
~~~

### Initiate Payment

### Payment Using Prepaid (If the Prepaid balance is sufficient)

~~~{.m}
// Pay using simplified payment interface
[paymentLayer requestSimpliPay:@"set your total transaction amount here"
                       billURL:@"set your bill generator URL here"
                 paymentOption:nil
                        useMVC:NO
                       useCash:YES
               useDynamicPrice:NO
                      ruleInfo:nil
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

### Payment Using MVC (Merchant Virtual Currency) (If the MVC balance is sufficient)

~~~{.m}
// Pay using simplified payment interface
[paymentLayer requestSimpliPay:@"set your total transaction amount here"
                       billURL:@"set your bill generator URL here"
                 paymentOption:nil
                        useMVC:YES
                       useCash:NO
               useDynamicPrice:NO
                      ruleInfo:nil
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


### Payment Using Saved Payment Instruments (A.K.A. Tokenized payments)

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
[CTSPaymentOptions netBankingTokenized:consumerProfileDetails];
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
[CTSPaymentOptions creditCardTokenized:consumerProfileDetails];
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
[CTSPaymentOptions debitCardTokenized:consumerProfileDetails];
~~~

~~~{.m}
// Pay using simplified payment interface
[paymentLayer requestSimpliPay:@"set your total transaction amount here"
                       billURL:@"set your bill generator URL here"
                 paymentOption:paymentOption
                        useMVC:NO
                       useCash:NO
               useDynamicPrice:NO
                      ruleInfo:nil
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

// Pay using simplified payment interface
[paymentLayer requestSimpliPay:@"set your total transaction amount here"
                       billURL:@"set your bill generator URL here"
                 paymentOption:bankPayment
                        useMVC:NO
                       useCash:NO
               useDynamicPrice:NO
                      ruleInfo:nil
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

### Payment Using Debit Card

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *debitCardPayment =
[CTSPaymentOptions debitCardOption:@"set your card number here"
                    cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                               cvv:@"set your cvv here"];

// Pay using simplified payment interface
[paymentLayer requestSimpliPay:@"set your total transaction amount here"
                       billURL:@"set your bill generator URL here"
                 paymentOption:debitCardPayment
                        useMVC:NO
                       useCash:NO
               useDynamicPrice:NO
                      ruleInfo:nil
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

// Pay using simplified payment interface
[paymentLayer requestSimpliPay:@"set your total transaction amount here"
                       billURL:@"set your bill generator URL here"
                 paymentOption:creditCardPayment
                        useMVC:NO
                       useCash:NO
               useDynamicPrice:NO
                      ruleInfo:nil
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

----

## Split Payments
Split Payments allow the users to pay partial amount using the wallet and remaining amount using other payment options such as Credit Card, Debit Card or Net-banking.

Suppose: Total Transaction Amount is &#8377; 100,
Prepaid Balance: &#8377; 50 and MVC Balance: &#8377; 50

## Split Payments using MVC + Prepaid

~~~{.m}
// Pay using simplified payment interface
[paymentLayer requestSimpliPay:@"set your total transaction amount here"
                       billURL:@"set your bill generator URL here"
                 paymentOption:nil
                        useMVC:YES
                       useCash:YES
               useDynamicPrice:NO
                      ruleInfo:nil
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

## Split Payments using MVC + Other Payment Option

##### Net-Banking

~~~{.m}
// Remaining amount to be paid using other payment option is 50.

// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions netBankingOption:@"set your bank name here"
                         issuerCode:@"set your issuer code here"];
~~~

##### Or Credit Card

~~~{.m}
// Remaining amount to be paid using other payment option is 50.

// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions creditCardOption:@"set your card number here"
                     cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                                cvv:@"set your cvv here"];
~~~

##### Or Debit Card

~~~{.m}
// Remaining amount to be paid using other payment option is 50.

// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions debitCardOption:@"set your card number here"
                    cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                               cvv:@"set your cvv here"];
~~~

~~~{.m}
// Pay using simplified payment interface
[paymentLayer requestSimpliPay:@"set your total transaction amount here"
                       billURL:@"set your bill generator URL here"
                 paymentOption:paymentOption
                        useMVC:YES
                       useCash:NO
               useDynamicPrice:NO
                      ruleInfo:nil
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

----

## Split Payments using Preapaid + Other Payment Option

##### Net-Banking

~~~{.m}
// Remaining amount to be paid using other payment option is 50.

// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions netBankingOption:@"set your bank name here"
                         issuerCode:@"set your issuer code here"];
~~~

##### Or Credit Card

~~~{.m}
// Remaining amount to be paid using other payment option is 50.

// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions creditCardOption:@"set your card number here"
                     cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                                cvv:@"set your cvv here"];
~~~

##### Or Debit Card

~~~{.m}
// Remaining amount to be paid using other payment option is 50.

// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions debitCardOption:@"set your card number here"
                    cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                               cvv:@"set your cvv here"];
~~~

~~~{.m}
// Pay using simplified payment interface
[paymentLayer requestSimpliPay:@"set your total transaction amount here"
                       billURL:@"set your bill generator URL here"
                 paymentOption:paymentOption
                        useMVC:NO
                       useCash:YES
               useDynamicPrice:NO
                      ruleInfo:nil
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

----

## Split Payments using MVC + Prepaid + Other Payment Option
Suppose: Total Transaction Amount is &#8377; 150,
Prepaid Balance: &#8377; 50 and MVC Balance: &#8377; 50

##### Net-Banking

~~~{.m}
// Remaining amount to be paid using other payment option is 50.

// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions netBankingOption:@"set your bank name here"
                         issuerCode:@"set your issuer code here"];
~~~

##### Or Credit Card

~~~{.m}
// Remaining amount to be paid using other payment option is 50.

// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions creditCardOption:@"set your card number here"
                     cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                                cvv:@"set your cvv here"];
~~~

##### Or Debit Card

~~~{.m}
// Remaining amount to be paid using other payment option is 50.

// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions debitCardOption:@"set your card number here"
                    cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                               cvv:@"set your cvv here"];
~~~

~~~{.m}
// Pay using simplified payment interface
[paymentLayer requestSimpliPay:@"set your total transaction amount here"
                       billURL:@"set your bill generator URL here"
                 paymentOption:paymentOption
                        useMVC:YES
                       useCash:YES
               useDynamicPrice:NO
                      ruleInfo:nil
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

###Dynamic Pricing, offer coupons, surcharge

Using dynamic pricing you can apply surcharge or discount or even issue a coupon to the user.

There are three ways in which rule can be applied

#####SearchAndApply
Search and apply will search for the possible rule depending upon the input data. 
The rule can be applied on the payment mode or card bin range or user details etc.
The system will check for matching rule using the input data and apply the rule and return the altered amount if proper rule was found. Once the request is successful the user can make transaction for the altered amount.
The input parameters will be transaction amount, payment details, userDetails , valid bill url .

~~~{.m}
CTSRuleInfo *ruleInfo = [[CTSRuleInfo alloc] init];
ruleInfo.originalAmount = @"100";
ruleInfo.operationType = DPRequestTypeSearchAndApply;
~~~
    
#####CalculatePricing
Calculate pricing will search for the given rule name and apply the rule, if rule with given name is found, it will return the altered amount. Once the request is successful the user can make transaction for altered amount.
The input parameters will be transaction amount, payment details, user details and rule name, valid bill url
    
~~~{.m}
CTSRuleInfo *ruleInfo = [[CTSRuleInfo alloc] init];
ruleInfo.ruleName = @"MonsoonSale";
ruleInfo.originalAmount = @"100";
ruleInfo.operationType = DPRequestTypeCalculate;
~~~

#####ValidateRule
Validate rule will be used to validate the whether the rule is properly applied or not. 
The input values will be transaction amount, payment details, user details, rule name and altered amount.
System will search for the given rule and apply the rule and check whether the given altered amount matches with the generated altered amount. Once the rule is validated you can proceed for the transaction with altered amount.

~~~{.m}
CTSRuleInfo *ruleInfo = [[CTSRuleInfo alloc] init];
ruleInfo.ruleName = @"50PrecentOff";
ruleInfo.alteredAmount = @"50";
ruleInfo.originalAmount = @"100";
ruleInfo.operationType = DPRequestTypeValidate;
~~~
      
#####Processing the payments for dynamic pricing
Only after one of the above services is applied user can proceed with the actual payments.to do that use the following method.

##### Net-Banking

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions netBankingOption:@"set your bank name here"
                         issuerCode:@"set your issuer code here"];
~~~

##### Or Credit Card

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions creditCardOption:@"set your card number here"
                     cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                                cvv:@"set your cvv here"];
~~~

##### Or Debit Card

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *paymentOption =
[CTSPaymentOptions debitCardOption:@"set your card number here"
                    cardExpiryDate:@"set your expiry date here" // only mm/yyyy format
                               cvv:@"set your cvv here"];
~~~

##### Wallet Payment

~~~{.m}
// Pay using simplified payment interface
[paymentLayer requestSimpliPay:@"set your total transaction amount here"
                       billURL:@"set your bill generator URL here"
                 paymentOption:paymentOption
                        useMVC:NO
                       useCash:NO
               useDynamicPrice:YES
                      ruleInfo:ruleInfo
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