### LazyPay Library (Version 1.0)

The LazyPay is a payment offering by Citrus Payments that enables customers to make easy payments for small and medium value online purchases. This gives the customers the ability to transact faster and also gives a higher payment success rate for merchants. LazyPay enables various merchants across a range of sectors to provide its customers a superior payment experience and helps them monetize the existing customer base with higher revenue mix.

#### Payment Process Flow

#### 1. Registered Users
LazyPay is an exclusive payment option given to a selected set of users based on internal qualification policies. These users are referred to as the Registered Users.

The flow for registered Users is as outlined below:
      
Step 1: The user goes to a merchant app and decides on the order to be placed where the LazyPay option is displayed as a payment mode with the other modes like credit card or debit card.
                
Step 2: On choosing the LazyPay option, an OTP is sent to the customer mobile number which needs to be entered for verification before making the purchase.
                        
Step 3: The customer is then redirected to the merchant app where a brief summary of the transaction is given along with the payment terms and conditions
                          
#### 2. New Users
LazyPay as an exclusive payment option is also provided to users who are  not currently registered. These users are referred to as the New Users.

New users will have to follow the following steps to avail LazyPay services:
                      
Step 1: The user goes to a merchant app and decides on the order to be placed where the LazyPay option is displayed as a payment mechanism with the other modes.
                        
Step 2: To qualify for Lazypay, the first purchase by the customer must be via a credit card. The customer needs to enter the credit card details to initiate the payment. For subsequent purchases, if qualified, the user will be able to pay using Lazypay
                        
Step 3: The customer is then redirected to the merchant app where a brief summary of the transaction is given along with the payment terms and conditions.

## Integrating with Lazypay

##### Everything has a beginning. For using a framework, it's installation.

#### Using [CocoaPods](https://cocoapods.org/) (recommended)
CocoaPods is a dependency manager for Cocoa projects. You can install it with the following command:

~~~{.m}
$ gem install cocoapods
~~~
To integrate LazyPay into your Xcode project using CocoaPods, specify it as a target in your Podfile:

~~~{.m}
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'
use_frameworks!

target 'MyApp' do
# your other pod
# ...
pod 'LazyPay', '~> 1.0'
end
~~~

Then, run the following command:

~~~{.m}
$ pod install
~~~
+ Done!

Open the {Project}.xcworkspace instead of the {Project}.xcodeproj when anything is installed from CocoaPods.

#### Including the SDK as a Git Submodule
If you do not wish to use CocoaPods then the secondary recommendation is to use a submodule. This allows you to easily track updates using standard Git commands. The first step to installation is to add the submodule to your project:
~~~{.m}
$ cd /path/to/MyApplication
# If this is a new project, initialize git...
$ git init
$ git submodule add git://github.com/citruspay/citruspay-ios-sdk.git
$ git submodule update --init --recursive
$ open citruspay-ios-sdk
~~~
+ Navigate to "Framework" folder & drag "lazypay-sdk" folder into your existing Xcode project
+ Select the target and Navigate to `Build Phases` tab and expand the `Link Binary With Libraries` section
+ Click the + and `LazyPay.framework` appropriate to your target's platform
+ Then navigate to `General` tab and expand the `Embedded Binaries` section
+ Click the + and `LazyPay.framework` appropriate to your target's platform

#### Manual inclusion
If you’d like to download and maintain the SDK manually, please follow the steps listed below:
+ Clone it using following command
~~~{.m}
$ git clone --recursive https://github.com/citruspay/citruspay-ios-sdk.git
$ open citruspay-ios-sdk
~~~
+ Navigate to the Citrus "Framework" folder & drag the "lazypay-sdk" folder into your existing Xcode project
+ In Xcode, go to your app's target settings. Under the `Build Phases` tab, expand the `Link Binary With Libraries` section.
+ Include the following framework:
- `LazyPay.framework`
+ In Xcode, go to your app's target settings. Under the `General` tab, expand the `Embedded Binaries` section.
+ Include the following framework:
- `LazyPay.framework`

#### Adding dependencies (required when including the SDK as a Submodule  including it manual)
##### CitrusPay
+ Navigate to "Framework" folder & drag "core-sdk" folder into your existing Xcode project
+ Select the target and Navigate to `Build Phases` tab and expand the `Link Binary With Libraries` section
+ Click the + and `CitrusPay.framework` appropriate to your target's platform
+ Then navigate to `General` tab and expand the `Embedded Binaries` section
+ Click the + and `CitrusPay.framework` appropriate to your target's platform

##### JSONModel
+ Navigate to "Dependency" folder & drag the `JSONModel.xcodeproj` from sub-folder into your Xcode project (i.e using direct project dependency)
+ Select the target and Navigate to `Build Phases` tab and expand the `Link Binary With Libraries` section
+ Click the + and `JSONModel.framework` appropriate to your target's platform
+ Then navigate to `General` tab and expand the `Embedded Binaries` section
+ Click the + and `JSONModel.framework` appropriate to your target's platform

##### CitrusGraphics
+ Navigate to "Framework" folder & drag "graphics-sdk" folder into your existing Xcode project
+ Select the target and Navigate to `Build Phases` tab and expand the `Link Binary With Libraries` section
+ Click the + and `CitrusGraphics.framework` appropriate to your target's platform
+ Then navigate to `General` tab and expand the `Embedded Binaries` section
+ Click the + and `CitrusGraphics.framework` appropriate to your target's platform

##### Kingfisher
+ Navigate to "Dependency" folder & drag the `Kingfisher.xcodeproj` from sub-folder into your Xcode project (i.e using direct project dependency)
+ Select the target and Navigate to `Build Phases` tab and expand the `Link Binary With Libraries` section
+ Click the + and `Kingfisher.framework` appropriate to your target's platform
+ Then navigate to `General` tab and expand the `Embedded Binaries` section
+ Click the + and `Kingfisher.framework` appropriate to your target's platform

+ Link your app to SystemConfiguration.framework
+ Done!

#### Next

After installation, you must import the LazyPay SDK in your project by adding this:

Swift
~~~{.m}
import LazyPay
~~~

Objective-C
~~~{.m}
#import <LazyPay/LazyPay.h>
~~~

to the files in which you want to use this framework.

Once you prepared, continue to have a look at the Documentation to see how to use LazyPay.

## Documentation
HTML documentation is hosted on our [CitrusPay Developer Guide](https://developers.citruspay.com/doc/integrations).

Git Wiki documentation is available on the [Git Wiki Documentation](https://github.com/citruspay/citruspay-ios-sdk/wiki/LazyPay-Library-(Version-1.0)).

## Implementation Readiness
There are two types of merchants who would be integrating with LazyPay:

#### 1. Existing PG Merchants
These are the merchants who are already integrated with us and do not have to go through a new cycle of Onboarding process [Proceed to directly here](https://github.com/citruspay/open-ios/wiki/LazyPay-Library-(Version-1.0)#initializing-the-sdk).

#### 2. New Merchants
These are the merchants who are completely new to the Citrus environment and have to go through the Onboarding process which will be shared with them before the start of the integration process [Proceed to directly here](https://github.com/citruspay/open-ios/wiki/LazyPay-Library-(Version-1.0)#implementation-readiness).

## Lets Start...

###  Initiation (skip this step if Lazypay is already setup)
+ [Initialize CitrusPay Core SDK](https://github.com/citruspay/citruspay-ios-sdk/wiki#integration-guide)
+ [Set Logger Level](https://github.com/citruspay/citruspay-ios-sdk/wiki#set-logger-level--by-default-its-none-)

Please ensure the CitrusPay SDK is initialized before proceed with subsequent steps

The SDK is logically belongs to UI layers or interfacing to UI
+ LazyPay - handles initializing LazyPay UI.

To use LazyPay payment you need to fetch its Singleton instance from LazyPay's class object

### LazyPay.h
`LazyPay.h` is the starting point for consuming the SDK, and contains the primary class you will interact with.
It exposes complete UI for LazyPay & you can see accepted payments via the supported payment UI.
Detailed reference documentation is available on the reference page for the `LazyPay` class.

### Samples

See the [Example app](https://github.com/citruspay/citruspay-ios-sdk/tree/master/SwiftExample/lazypay-sdk) for a working implementation of LazyPay.

Note: make sure to open the project using `LazyPay.xcworkspace` and not `LazyPay.xcodeproj`. If pod is not working try to install pod from Example directory `pod install` seems we do not check-in Pods file to the repo.

### See if anyone is logged in
To check if user is already logged into the SDK.

Swift
~~~{.m}
if LazyPay.isUserSignedIn() {
    print("user is sigined in")
}
else {
    print("user not sigined in")
}
~~~

Objective-C
~~~{.m}
if ([LazyPay isUserSignedIn]) {
    NSLog(@"user is sigined in");
}
else {
    NSLog(@"user not sigined in");
}
~~~

### Sign out
To do a local sign out from the SDK you have to call following method

Swift
~~~{.m}
LazyPay.signOut()
~~~

Objective-C
~~~{.m}
[LazyPay signOut];
~~~

### User can Make Payment
This API is the first API to be called to check whether the customer carrying out the transaction is eligible for LazyPay. Lazypay is an exclusive payment option given to select users based on the internal qualification policies. If a user is ineligible to use Lazypay,  a relevant reason is returned in the error message of response.

This API requires user email/mobile for identification, transaction amount for checking the available limit among other parameters.

If the merchant wishes  to display the Lazypay payment mode/tab in their app, they must call this API to check if the customer eligibility.

Swift
~~~{.m}
let lazyPayConfig =
    LazyPayConfig.init(1.00, // set your transaction amount here into float type
            billUrl: "set bill Url here",
  productSkuDetails: "set product details here",
               user: "set email Id/mobile number here",
            address: "set user address here")

LazyPay.canMakePayment(lazyPayConfig!) {
    (JSON, error) in
    if (error != nil) {
        print("error\(error?.localizedDescription)")
    }
    else {
        print("response\(JSON.debugDescription)")
    }
}
~~~

Objective-C
~~~{.m}
// Check User’s Eligibility With following parameters in your .m file
LazyPayConfig *lazyPayConfig =
[LazyPayConfig lazyPayConfig:1.00 // set your transaction amount here into float type
                     billUrl:@"set bill Url here"
           productSkuDetails:@"set product details here"
                        user:@"set email Id/mobile number here"
                     address:@"set user address here"];

[LazyPay canMakePayment:lazyPayConfig
      completionHandler:^(id JSON,
                          NSError *error) {
          if (error) {
              NSLog(@"error %@", [error localizedDescription]);
          }
          else {
              NSLog(@"response %@", [JSON toDictionary]);
          }
      }];
~~~

### Initiate Payment
Once the user’s eligibility has been verified, payment for the transaction using LazyPay can be initiated.

#### For Credit card flow ( The new user flow, referred to as Credit card flow )
When the user is not onboarded to Lazypay and transacting for the first time using SDK, we display the credit card entry screen. On successful payment, the user is onboarded to Lazypay.

#### For OTP flow ( The Registered user Flow also referred to as OTP flow )
Calling the API will trigger the OTP to the user’s mobile number if user is eligible for Lazypay.

In the OTP flow, the OTP is sent to the user during the transaction. This OTP has an expiry duration of 15 minutes. The transaction is attempted post the expiry, the transactino will be declined and an appropriate reason provided

#### For AUTO_DEBIT flow ( Repeat user flow known as AUTO_DEBIT flow )
When a user is already registered with Lazypay and has performed a transaction from SDK using OTP flow,the SDK already has the full scope token for the user and AUTO_DEBIT payment mode can be used.

Note: The method provided below will be used for all payment flow like CREDIT_CARD, OTP and AUTO_DEBIT.

Swift
~~~{.m}
let lazyPayConfig =
    LazyPayConfig.init(1.00, // set your transaction amount here into float type
            billUrl: "set bill Url here",
  productSkuDetails: "set product details here",
               user: "set email Id/mobile number here",
            address: "set user address here")

LazyPay.initiatePayment(lazyPayConfig,
                        andParentViewController: self) {
                            (JSON, error) in
                            if (error != nil) {
                                print("error\(error?.localizedDescription)")
                            }
                            else {
                                print("response\(JSON.debugDescription)")
                            }
}
~~~

Objective-C
~~~{.m}
// Initiate Payment With following parameters in your .m file
LazyPayConfig *lazyPayConfig =
[LazyPayConfig lazyPayConfig:1.00 // set your transaction amount here into float type
                     billUrl:@"set bill Url here"
           productSkuDetails:@"set product details here"
                        user:@"set email Id/mobile number here"
                     address:@"set user address here"];

[LazyPay initiatePayment:lazyPayConfig
 andParentViewController:self
       completionHandler:^(id JSON,
                           NSError *error) {
           if (error) {
               NSLog(@"error %@", [error localizedDescription]);
           }
           else {
               NSLog(@"response %@", [JSON toDictionary]);
           }
       }];
~~~