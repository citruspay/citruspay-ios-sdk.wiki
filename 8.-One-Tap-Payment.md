One Tap Payment feature saves the user trouble of entering the CVV of his/her card.
One Tap Payment will work only after user pays once by entering CVV with saved card or by entering the details directly.
One Tap Payment is enabled by default, it can be disabled at any time using following method.

#### Step 1. Disable the One Tap Payment

~~~{.m}
    [CitrusPaymentSDK disableOneTapPayment];
~~~

####Step 2. Check whether the One Tap Payment Enabled for the card.

Below method will return YES if One Tap Payment is enabled for saved Credit/Debit card else return false

##### Credit Card Tokenized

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
if([paymentOption canDoOneTapPayment]) {
    //do not prompt CVV from end user
    paymentOption.cvv = nil;
}
else {
    //prompt CVV from end user
    paymentOption.cvv = @"set your cvv here"
}
~~~

#### Step 3. Load Money using One Tap Payment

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

#### Step 4. PG Payment using One Tap Payment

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