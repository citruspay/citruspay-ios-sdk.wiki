
One Tap Payment feature saves the user trouble of entering the CVV of his/her card.
One Tap Payment will work only after user pays once by entering CVV with saved card or by entering the details directly
One Tap Payment is enabled by default, it can be disabled at any time using following method
####Step 1. Disable the One Tap Payment
 ```objective-c
    [CitrusPaymentSDK disableOneTapPayment];
 ``` 
    
    

  
####Step 2. Check whether the One Tap Payment Enabled for the card.
Below method will return YES if One Tap Payment is enabled for saved Credit/Debit card else return false
 ```objective-c
//fetch your saved payment option from the array returned 
CTSPaymentOption *paymentOption = [paymentInfo.paymentOptions objectAtIndex:0];
if([paymentOption canDoOneTapPayment]){
     //do not prompt CVV from end user
   }
else
   {
     //prompt CVV from end user
   }
  ``` 




####Step 3. Load Money using One Tap Payment

 ```objective-c

CTSElectronicCardUpdate *tokenizedCard = [[CTSElectronicCardUpdate alloc] initCreditCard];
tokenizedCard.token= card.token;
if([card canDoOneTapPayment]){
  //do not prompt user for CVV
  tokenizedCard.cvv= nil;
 }
else
 {
  //get cvv from user
  tokenizedCard.cvv= @"234";
 }
[tokenizedCardInfo addCard:tokenizedCard];
                
//load money flow
[paymentLayer requestLoadMoneyInCitrusPay:tokenizedCardInfo withContact:contactInfo withAddress:addressInfo amount:@"100" returnUrl:LoadWalletReturnUrl customParams:nil  returnViewController:self withCompletionHandler:^(CTSCitrusCashRes *citrusCashResponse, NSError *error) {

}];

 ``` 
####Step 4. PG Payment using One Tap Payment

 ```objective-c
  CTSElectronicCardUpdate *tokenizedCard = [[CTSElectronicCardUpdate alloc] initCreditCard];
tokenizedCard.token= card.token;
if([card canDoOneTapPayment]){
   //do not prompt user for CVV
   tokenizedCard.cvv= nil;
 }
else
 {
   //get cvv from user
   tokenizedCard.cvv= @"234";
 }
 [tokenizedCardInfo addCard:tokenizedCard];
                

[paymentLayer requestChargePayment:tokenizedCardInfo withContact:contactInfo withAddress:addressInfo bill:bill customParams:customParams returnViewController:self withCompletionHandler:^(CTSCitrusCashRes *citrusCashResponse, NSError *error) {
                }];

 ``` 

    
    