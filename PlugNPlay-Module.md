### PlugNPlay Module (Version 1.1.0)

Citrus Plug and Play Module offers an easy use and integrate library that provides a set of ready to use, drop in User Screens to accept payments within your iOS apps. The Plug And Play Module provide a complete end to end payment experience with the features offered by the Citrus SDK without having to worry about designing the checkout screen, bank assets, understanding and dealing with complexity required to handle different payments methods.

### Key Features

+ Native iOS integration
+ Simple lightweight integration
+ Easy to integrate and use library
+ Provides a ready to use, drop in set of User Screens to enable payments with iOS Apps
+ Provide an end to end payment experience with all the features offered by the Citrus SDK
+ Reduces integration friction as merchants do not have to worry about designing the checkout screen, bank assets, or deal with complexity required to handle different payments methods
+ The payment component enables you to accept payments from your users through a wide variety of payment instruments such as Citrus Wallet, Virtual Currency, Cards or Netbanking
+ The Wallet/User profile component provides a single user interface to users and enables them to:
   1) Load Money in user’s Citrus Wallet
   2) Subscribe to periodic autoload of Citrus Wallet
   3) Manage saved cards
   4) Withdraw money from his Citrus Wallet to the bank account

### Integrating with PlugNPlay

##### Everything has a beginning. For using a framework, it's installation.

#### Using [CocoaPods](https://cocoapods.org/) (recommended)
CocoaPods is a dependency manager for Cocoa projects. You can install it with the following command:

~~~{.m}
$ gem install cocoapods
~~~
To integrate PlugNPlay into your Xcode project using CocoaPods, specify it as a target in your Podfile:

~~~{.m}
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '9.0'
use_frameworks!

target 'MyApp' do
# your other pod
# ...
pod 'PlugNPlay', '~> 1.1.0'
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
+ Navigate to "Framework" folder & drag "plugnplay-sdk" folder into your existing Xcode project
+ Select the target and Navigate to `Build Phases` tab and expand the `Link Binary With Libraries` section
+ Click the + and `PlugNPlay.framework` appropriate to your target's platform
+ Then navigate to `General` tab and expand the `Embedded Binaries` section
+ Click the + and `PlugNPlay.framework` appropriate to your target's platform

#### Manual inclusion
If you’d like to download and maintain the SDK manually, please follow the steps listed below:
+ Clone it using following command
~~~{.m}
$ git clone --recursive https://github.com/citruspay/citruspay-ios-sdk.git
$ open citruspay-ios-sdk
~~~
+ Navigate to the Citrus "Framework" folder & drag the "plugnplay-sdk" folder into your existing Xcode project
+ In Xcode, go to your app's target settings. Under the `Build Phases` tab, expand the `Link Binary With Libraries` section.
+ Include the following framework:
- `PlugNPlay.framework`
+ In Xcode, go to your app's target settings. Under the `General` tab, expand the `Embedded Binaries` section.
+ Include the following framework:
- `PlugNPlay.framework`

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

After installation, you must import the PlugNPlay SDK in your project by adding this:

Swift
~~~{.m}
import PlugNPlay
~~~

Objective-C
~~~{.m}
#import <PlugNPlay/PlugNPlay.h>
~~~

to the files in which you want to use this framework.

Once you prepared, continue to have a look at the Documentation to see how to use PlugNPlay.

## Documentation
HTML documentation is hosted on our [CitrusPay Developer Guide](https://developers.citruspay.com/documentation/mobile-payments/unified-mobile-sdk/plug-play/).

Git Wiki documentation is available on the [Git Wiki Documentation](https://github.com/citruspay/citruspay-ios-sdk/wiki/PlugNPlay-Module).

## Implementation Readiness
To Integrate Citrus Plug and Play you need to first fulfill all the prerequisites listed on our [CitrusPay Developer Guide](https://developers.citruspay.com/doc/integrations)

## Let’s Start...

###  Initiation (skip this step if PlugNPlay is already setup)
+ [Initialize CitrusPay Core SDK](https://github.com/citruspay/citruspay-ios-sdk/wiki#integration-guide)
+ [Set Logger Level](https://github.com/citruspay/citruspay-ios-sdk/wiki#set-logger-level--by-default-its-none-)

Please ensure the CitrusPay SDK is initialized before proceed with subsequent steps

The SDK is logically belongs to UI layers or interfacing to UI
+ PlugNPlay - handles initializing PlugNPlay UI.

To use PlugNPlay you need to fetch its Singleton instance from PlugNPlay's class object

### PlugNPlay.h
`PlugNPlay.h` is the starting point for consuming the SDK, and contains the primary class you will interact with.
It exposes complete UI for PlugNPlay & you can see accepted payments via the supported payment UI.
Detailed reference documentation is available on the reference page for the `PlugNPlay` class.

### Samples

See the [Example app](https://github.com/citruspay/citruspay-ios-sdk/tree/master/SwiftExample) for a working implementation of PlugNPlay.

Note: make sure to open the project using `PlugNPlay.xcworkspace` and not `PlugNPlay.xcodeproj` for Cocoa Pod example. To run the example project, run `pod install` from the Example directory first.

### Configure Plug And Play SDK’s Look & Feel (optional)

After completing the payment Citrus Plug and  Play SDK displays a completion screen,which looks like following. once user taps on Continue Shopping button, user will be redirected your app. You can disable this behaviour, once you disable it, Citrus Plug and Play SDK will redirect the user to your app directly after the payments.

[[images/pnp-merchant-configure.png]]

#### Completion Screen

Swift
~~~{.m}
 PlugNPlay.disableCompletionScreen(true)
~~~

Objective-C
~~~{.m}
[PlugNPlay disableCompletionScreen:YES];
~~~

#### Colors

##### Top bar color

This Sets the Top Bar Color, See the image below, default is :

Swift
~~~{.m}
 CitrusPaymentSDK.setTopBarColor(UIColorFromRGB(0X3b5998))
~~~

Objective-C
~~~{.m}
[CitrusPaymentSDK setTopBarColor:UIColorFromRGB(0X3b5998)];
~~~

##### Top bar text color

This Sets the Top Bar text Color, See the image below, default is : 0XFFFFFF

Swift
~~~{.m}
CitrusPaymentSDK.setTopTitleTextColor(UIColorFromRGB(0X3b5998))
~~~

Objective-C
~~~{.m}
[CitrusPaymentSDK setTopTitleTextColor:UIColorFromRGB(0Xf7f7f7)];
~~~

##### Button Color

This Sets the Button Color, See the image below, default is :
Swift
~~~{.m}
CitrusPaymentSDK.setButtonColor(UIColorFromRGB(0X3b5998))
~~~

Objective-C
~~~{.m}
[CitrusPaymentSDK setButtonColor:UIColorFromRGB( 0X3b5998)];
~~~

##### Button Text Color

This Sets the Button Text Color, See the image below, default is : 0XFFFFFF
Swift
~~~{.m}
CitrusPaymentSDK.setButtonTextColor(UIColorFromRGB(0X3b5998))
~~~

Objective-C
~~~{.m}
[CitrusPaymentSDK setButtonTextColor:UIColorFromRGB(0Xf7f7f7)];
~~~

##### Merchant Display Name, Default is “Payment”

This name is used at two place, one on the top bar and in the merchant virtual currency
Swift
~~~{.m}
PlugNPlay.setMerchantDisplayName("King Cinema")
~~~

Objective-C
~~~{.m}
[PlugNPlay setMerchantDisplayName:@"King Cinema"];
~~~

### Configure Plug And Play SDK’s Behaviour (optional)

#### Payment options 
All of the payment options,Wallet, Cards, Netbanking, are enabled for the user by default. You can configure to disable any of the payment options .

##### Disable Cards
Swift
~~~{.m}
 PlugNPlay.disableCards(true)
~~~

Objective-C
~~~{.m}
[PlugNPlay disableCards:YES];
~~~

##### Disable Netbanking
Swift
~~~{.m}
PlugNPlay.disableNetbanking(true)
~~~

Objective-C
~~~{.m}
[PlugNPlay disableNetbanking:YES];
~~~

##### Disable Wallet
Swift
~~~{.m}
PlugNPlay.disableWallet(true)
~~~

Objective-C
~~~{.m}
[PlugNPlay disableWallet:YES];
~~~

## Checkout

### Payments

Once user is ready to make the payment in your app, you can use following method to launch the Plug and Play UI and accept the payment. after user completes the payment, Plug and Play UI will close down and payment receipt with all the details related to the transaction will be returned back to you in a callback,

[[images/pnp-payment-flow.png]]

Swift
~~~{.m}
// This objects needs your bill url and the amount that needs to be paid by the user
let paymentInfo : PlugAndPlayPayment = PlugAndPlayPayment()
paymentInfo.billUrlOrCTSBillObject = "set your bill Url or CTSBill object here"
paymentInfo.payAmount = "100" // set your transaction amount

// This is user’s information
let user : CTSUser = CTSUser()
user.mobile = "<mobile number>" // set user's mobile number
user.email = "testuser@mail.com" // set user's email
user.firstName = "firstName" // optional
user.lastName = "lastName" // optional

// Finally make a call to Citrus Plug and Play SDK to launch the UI and start the payment flow
PlugNPlay.presentPaymentsViewController(paymentInfo,
                                        for: user,
                                        viewController: self)
{ (paymentReceipt, error) in
    if ((error) != nil) {
        UIUtility.toastMessage(onScreen: error?.localizedDescription)
    } else {
        if(paymentReceipt?.isSuccess())! {
            UIUtility.toastMessage(onScreen: "payment successful")
        } else {
            UIUtility.toastMessage(onScreen: NSString(format: "Failed, %@",(paymentReceipt?.transactionStatus())!) as String!)
            
        }
    }
}
~~~

Objective-C
~~~{.m}
// This objects needs your bill url and the amount that needs to be paid by the user
PlugAndPlayPayment *paymentInfo = [[PlugAndPlayPayment alloc] init];
paymentInfo.billUrlOrCTSBillObject = @"set your bill Url or CTSBill object here";
paymentInfo.payAmount = @"100"; // set your transaction amount

// This is user’s information
CTSUser* user = [[CTSUser alloc] init];
user.mobile = @"<mobile number>"; // set user's mobile number
user.email = @"testuser@mail.com"; // set user's email
user.firstName = @"firstName"; // optional
user.lastName = @"lastName"; // optional

// Finally make a call to Citrus Plug and Play SDK to launch the UI and start the payment flow
[PlugNPlay presentPaymentsViewController:paymentInfo
                                 forUser:user
                          viewController:self
                              completion:^(CTSPaymentReceipt *paymentReceipt, NSError *error) {
                                  if (error != nil) {
                                      [UIUtility toastMessageOnScreen:[error localizedDescription]];
                                  } else {
                                      if ([paymentReceipt isSuccess]) {
                                          [UIUtility toastMessageOnScreen:@"Payment successful"];
                                      }
                                      else {
                                          [UIUtility toastMessageOnScreen:[NSString stringWithFormat:@"Failed,  %@",[paymentReceipt transactionStatus]]];
                                      }
                                  }
                              }];
~~~

### Wallet Payments
For the user to fetch all the wallet information from your app, you can use  the following method to launch the Plug and Play UI for Wallet Flow

[[images/pnp-wallet-flow-1.png]]

[[images/pnp-wallet-flow-2.png]]

Swift
~~~{.m}
// This is user’s information
let user : CTSUser = CTSUser()
user.mobile = "<mobile number>" // set user's mobile number
user.email = "testuser@mail.com" // set user's email
user.firstName = "firstName" // optional
user.lastName = "lastName" // optional

var customParams: [String : AnyObject] = [:]
customParams = ["USERDATA2":"MOB_RC|44343" as AnyObject,
                "USERDATA3":"MOB_RC|4111XXXXXXXX1111" as AnyObject]

// Finally make a call to Citrus Plug and Play SDK to launch the UI and start the wallet flow
// LoadWalletReturnUrl is the return URL which user needs to provided while making call to wallet flow.
PlugNPlay.presentWalletViewController(user,
                                      returnURL: "set your load wallet return Url here",
                                      customParams: customParams,
                                      viewController: self)
{ (error) in
    if((error) != nil){
        UIUtility.toastMessage(onScreen: error?.localizedDescription)
    }
    else {
        UIUtility.toastMessage(onScreen: "payment successful")
    }
}
~~~

Objective-C
~~~{.m}
// This is user’s information
CTSUser* user = [[CTSUser alloc] init];
user.mobile = @"<mobile number>"; // set user's mobile number
user.email = @"testuser@mail.com"; // set user's email
user.firstName = @"firstName"; // optional
user.lastName = @"lastName"; // optional

NSDictionary *customParams =
[NSDictionary dictionaryWithObjectsAndKeys:@"0019",@"MerchantName",@"998",@"PaymentId",nil];

// Finally make a call to Citrus Plug and Play SDK to launch the UI and start the wallet flow
// LoadWalletReturnUrl is the return URL which user needs to provided while making call to wallet flow.
[PlugNPlay presentWalletViewController:user
                             returnURL:@"set your load wallet return Url here"
                          customParams:customParams
                        viewController:self
                            completion:^(NSError *error) {
                                if (error != nil) {
                                    [UIUtility toastMessageOnScreen:[validationError localizedDescription]];
                                }
                                else {
                                    [UIUtility toastMessageOnScreen:@"Payment successful"];
                                }
                            }];
~~~