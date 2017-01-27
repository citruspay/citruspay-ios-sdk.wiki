## Integration Guide

## Samples
See the [Objective-C Example app](https://github.com/citruspay/citruspay-ios-sdk/tree/master/Objective-CExample) and [Swift Example app](https://github.com/citruspay/citruspay-ios-sdk/tree/master/SwiftExample) for a working implementation of all API methods.

Note: make sure to open the project using `CitrusPay.xcworkspace` and not `CitrusPay.xcodeproj` for Cocoa-Pod Example. If pod is not working try to install pod from Example directory `pod install` seems we do not check-in Pods file to the repo.

### Initializing the SDK

+ Complete the installation steps (above).

Swift
+ Include CitrusPay
~~~{.m}
import CitrusPay
~~~

Objective-C
+ Include CitrusPay.h
~~~{.m}
#import <CitrusPay/CitrusPay.h>
~~~

####Setup working Enviroments

SDK operates in two different modes Sandbox and Production mode. for both the enviroments Citrus PG Prerequisites key sets are different. keys from one enviroment won't work on other. so please make sure you are using correct set of keys.
During the developement you would always want to use the Sandbox mode. once you are done with your App development you can switch to production mode . 

Swift
~~~{.m}
#if PRODUCTION_MODE
CitrusPaymentSDK.initWithSign(inID: SignInId, signInSecret: SignInSecretKey, signUpID: SubscriptionId, signUpSecret: SubscriptionSecretKey, vanityUrl: VanityUrl, environment: CTSEnvProduction)
#else
CitrusPaymentSDK.initWithSign(inID: SignInId, signInSecret: SignInSecretKey, signUpID: SubscriptionId, signUpSecret: SubscriptionSecretKey, vanityUrl: VanityUrl, environment: CTSEnvSandbox)
#endif
~~~

Objective-C
~~~{.m}
#if PRODUCTION_MODE
[CitrusPaymentSDK initWithSignInID: SignInId signInSecret: SignInSecretKey signUpID: SubscriptionId signUpSecret: SubscriptionSecretKey vanityUrl: VanityUrl environment: CTSEnvProduction];
#else
[CitrusPaymentSDK initWithSignInID: SignInId signInSecret: SignInSecretKey signUpID: SubscriptionId signUpSecret: SubscriptionSecretKey vanityUrl: VanityUrl environment: CTSEnvSandbox];
#endif
~~~

Only after you are done with initialization you can proceed with following guide 

The SDK is logically divided into 3 modules/layers or interfacing classes
+ CTSAuthLayer - handles all of the user creation related tasks .
+ CTSProfileLayer - handles all of the user profile related tasks .
+ CTSPaymentLayer - handles all of the payment related tasks .

To use any of the above layers your need to fetch their singlton instance from CitrusPaymentSDK's class methods,

Swift
~~~{.m}
// initialization in your .m file
var authLayer : CTSAuthLayer?
var profileLayer : CTSProfileLayer?
var paymentLayer : CTSPaymentLayer?

authLayer = CTSAuthLayer.fetchShared()
profileLayer = CTSProfileLayer.fetchShared()
paymentLayer = CTSPaymentLayer.fetchShared()
~~~

Objective-C
~~~{.m}
// initialization in your .m file
CTSAuthLayer * authLayer = [CTSAuthLayer fetchSharedAuthLayer];
CTSProfileLayer * proifleLayer = [CTSProfileLayer fetchSharedProfileLayer];
CTSPaymentLayer * paymentLayer = [CTSPaymentLayer fetchSharedPaymentLayer];
~~~

### Set Logger Level ( By Default it's None )

Swift
~~~{.m}
CitrusPaymentSDK.setLogLevel(.verbose)
~~~

Objective-C
~~~{.m}
[CitrusPaymentSDK setLogLevel:CTSLogLevelVerbose];
~~~

### Get the Card's Schemes & Bank Logo Images
+ [CitrusGraphics Library (Version 1.0)](https://github.com/citruspay/citruspay-ios-sdk/wiki/7.-CitrusGraphics-Library-(Version-1.0))

Following are the specific tasks related to each of the layer 

#[Important Update for iOS 9](https://github.com/citruspay/citruspay-ios-sdk/wiki/4.-Common-Errors#ios-9-ssl-errors--fix)

#####Doing direct payments
+ [CC, DC, NB Direct Payments](https://github.com/citruspay/citruspay-ios-sdk/wiki/2.3-Standard-Payment)
+ [Saved CC, DC Payments (A.K.A. Tokenized payments)](https://github.com/citruspay/citruspay-ios-sdk/wiki/2.2-Saved-Card-Payments#payment-using-saved-payment-instruments-aka-tokenized-payments)

#####User Management

+ [User Creation/Authentication Flow](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.1--Integrating-CTSAuthLayer#citrus-wallet-user-creation)
+  [See if anyone is logged in](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.1--Integrating-CTSAuthLayer#see-if-anyone-is-logged-in)
+ [Reset User Password](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.1--Integrating-CTSAuthLayer#reset-user-password)
+ [Sign Out](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.1--Integrating-CTSAuthLayer#sign-out)

#####Card Management
+ [Save User Cards](https://github.com/citruspay/citruspay-ios-sdk/wiki/2.2-Saved-Card-Payments#update--store-users-payment-information)
+ [Get Saved Cards](https://github.com/citruspay/citruspay-ios-sdk/wiki/2.2-Saved-Card-Payments#get-wallet--request-payment-information)
+ [Delete Saved Cards](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.2--Integrating-CTSProfileLayer#delete-saved-cards)

#####Using Citrus Cash a.k.a Prepaid Account
+ [Get User's Citrus Cash Balance](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.2--Integrating-CTSProfileLayer#get-users-prepaid-balance)
+ [Loading Money into Users Citrus Cash Account](https://github.com/citruspay/citruspay-ios-sdk/wiki/2.1-Wallet-Payments#load-money-into-users-citrus-prepaid-account)
+ [Paying via Citrus Cash account](https://github.com/citruspay/citruspay-ios-sdk/wiki/2.1-Wallet-Payments#payment-using-prepaid-citrus-cash-if-the-prepaid-balance-is-sufficient)
+ [Save Cashout Bank Account](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.2--Integrating-CTSProfileLayer#save-cash-out-bank-account)
+ [Get Saved Cashout Bank Acoount](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.2--Integrating-CTSProfileLayer#get-saved-cashout-bank-acoount)
+ [Initiate Cashout Proccess into users Bank Account from Citrus Cash  account](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.3--Integrating-CTSPaymentLayer#initiate-cashout-process-into-users-account-from-citrus-prepaid-account)
+ [Send Citrus Cash to another Citrus User](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.3--Integrating-CTSPaymentLayer#send-money-to-another-citrus-user)

#####Dynamic Pricing Offer Coupons and Surcharge
+ [How to use dynamic pricing ?](https://github.com/citruspay/citruspay-ios-sdk/wiki/2.4-Dynamic-Pricing-and-Surcharge)

#####One Tap Payment
+ [What is One Tap Payment? ](https://github.com/citruspay/citruspay-ios-sdk/wiki/2.5-One-Tap-Payment)

#####Others
+ [Fetch Available Schemes and Banks for the Merchant and for Load Money in Citrus Cash](https://github.com/citruspay/citruspay-ios-sdk/wiki/1.3--Integrating-CTSPaymentLayer#fetch-available-schemes-and-banks-for-the-merchant-and-for-load-money)

=====
####[Common Integration Issues](https://github.com/citruspay/open-ios/wiki/4.-Common-Errors)
+ [Could Not Connect to Internet](https://github.com/citruspay/citruspay-ios-sdk/wiki/4.-Common-Errors#could-not-connect-to-internet)
+ [postResponseiOS() error](https://github.com/citruspay/citruspay-ios-sdk/wiki/4.-Common-Errors#postresponseios-error)
+ [iOS 9 SSL Errors](https://github.com/citruspay/citruspay-ios-sdk/wiki/4.-Common-Errors#ios-9-ssl-errors--fix)

#[Important Instructions for the Releasing to Apple](https://github.com/citruspay/citruspay-ios-sdk/wiki/6.-Releasing-to-Apple)