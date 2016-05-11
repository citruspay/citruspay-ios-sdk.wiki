###Load Money into Users Citrus Prepaid Account

Money can be loaded/added into users Citrus account using following method, this can be done using direct payments as well as saved cards.

### Load Money Using Saved Payment Instruments (A.K.A. Tokenized payments)

Saved payment instruments like CC, DC and NB Payments (A.K.A. Tokenized payments) Obtain users saved cards / NB and use this method to pay using saved payment instruments, Citrus server returns a token in each of the saved accounts. You only need send this token and CVV (cvv is not saved along with the other card information only in case of card payment) for doing the payment, rest of the information will be fetched by the Citrus server from its database using this token.

~~~{.m}
// Create instance for CTSPaymentOptions Class & set required payment details.
CTSPaymentOptions *creditCardTokenizedPayment =
[CTSPaymentOptions CreditCardTokenized:@"put your saved accounts token here"
                                   cvv:@"put your cvv here"];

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
