### Overriding the SDK’s default Login screen

By default, the SDK displays it’s own login screen., This login screen can can be overridden to display a customized login screen.

[[images/otp-loginscreen.png]] [[images/otp-entered-loginscreen.png]] [[images/resend-otp-loginscreen.png]] [[images/password-loginscreen.png]]

Swift
~~~{.m}
let userDetails = CTSUser()
userDetails.mobile = "9702222222"
userDetails.email = "test@gmail.com"
userDetails.firstName = "FIRST NAME" //optional
userDetails.lastName = "LAST NAME" //optional
userDetails.address = nil //optional

var authLayer : CTSAuthLayer?
authLayer = CTSAuthLayer.fetchShared()

authLayer?.requestDefaultLoginView(userDetails,
                                   scope: CTSWalletScopeFull,
                                   customParams: nil,
                                   screenOverride: false,
                                   viewController: self,
                                   callback: { (error , response) in
                                    if(error != nil) {
                                        print("error: \(error?.localizedDescription)")
                                    } else {
                                        print("success: \(response)")
                                    }
})
~~~

Objective-C
~~~{.m}
CTSUser* user = [[CTSUser alloc] init];
user.mobile = @"9702222222";
user.email = @"test@gmail.com";
user.firstName = @"FIRST NAME"; //optional
user.lastName = @"LAST NAME"; //optional
user.address = nil; //optional

CTSAuthLayer *authLayer = [CitrusPaymentSDK fetchSharedAuthLayer];

[authLayer requestDefaultLoginView:user // set user details
                             scope:CTSWalletScopeFull // can set limited scope (CTSWalletScopeLimited) also
                      customParams:nil // it will be use for future customParams
                    screenOverride:NO
                    viewController:self // parent viewController object
                          callback:^(NSError *error, CTSLinkedUserState *userState) {
                              if (error) {
                                  // Your code to handle error.
                              }
                              else {
                                  // Your code to handle success.
                              }
                          }];
~~~