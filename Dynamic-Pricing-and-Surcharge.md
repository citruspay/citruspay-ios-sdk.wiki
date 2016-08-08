#### Paying through SimpliPay will enable the user using any of the payment instrument like Cards and Net-Banking.

Before exploring payment feature you should refer specific SDK features consumption on the basis of scope of the user (Full or Limited scope) [refer for more details](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.--Integrating-CTSAuthLayer)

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

##### Dynamic Pricing Payment

~~~{.m}
// Set your payment type here
PaymentType *paymentType =

// If you wish to use BillURL follow below signature
[PaymentType performDynamicPricing:@"set your total transaction amount here"
                           billUrl:@"set your bill generator URL here" // pass BillURL string
                     paymentOption:paymentOption
                          ruleInfo:ruleInfo
                       extraParams:@"set your extra params here"
                           contact:@"set your contact info here"
                           address:@"set your address info here"];
// Optional
// Or if you wish to use CTSBill object follow below signature
[PaymentType performDynamicPricing:@"set your total transaction amount here"
                        billObject:@"set your CTSBill object here" // pass CTSBill object
                     paymentOption:paymentOption
                          ruleInfo:ruleInfo
                       extraParams:@"set your extra params here"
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