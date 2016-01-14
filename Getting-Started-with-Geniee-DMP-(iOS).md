# 1 Project Setting

## 1.1 Add framework

Add GenieeDMP.framework and below frameworks provided by Apple

* GenieeDMP.framework
* SystemConfiguration.framework
* AdSupport.framework
* StoreKit.framework
* CoreTelephony.framework
* CoreData.framework

AdSupport.framework, StoreKit.framework are for after iOS6

Reference
![](images/LinkBinary.png)

## 1.2 Add Reachability

Reachability is library of confirming Network connection

1. No need to add, if reachability already included in project or other libraries (if added, it happened conflicts compiler)
1. If you do not use Reachability yet, add to project the file (Reachability.h and Reachability.m) in libs folder of provided SDK

## 1.3 Other Setup

Add **-ObjC** to other Linker Flags in "Build Settings" tab

Reference
![](images/Other_Linker.png)


# 2 How to implement


## 2.1 Import header

Write the below code to AppDelegate.m

    #import <GenieeDMP/GenieeDMP.h>


## 2.2 Initialization

Write initialization code to  "applicaiton:application didFinishLaunchingWithOptions:launchOptions" in AppDelegate.m

```
+ (void)initialize:(NSString *)trackingId
```

First argument of above initialization method is Tracking ID
You can get it on DMP console.


e.g.
```
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
        [GNDTracker initialize:@"12345678"];
        (略)
        return YES;
    }
```
You can set up the other SDK setting more than initialization SDK.
There is an example below that sending setting for information of purchasing in APPs and log output setting.

e.g.
```
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
        [GNDTracker initialize:@"12345678" sourceTracking:YES appUrl:@"sampleapp://jp.co.geniee.sample"];
        [GNDTracker setAutoSubmitForPayment:YES];
        [GNDTracker setLogLevel:GNTLogLevelVerbose];
        (略)
        return YES;
    }
```

## 2.3 Push Event

### 2.3.1 Sending Arbitrary Event

Call up below.  `eventName` is arbitrary string you can set.
```
 + (void)pushEvent:(NSString *)eventName;
```

Or call up below if you send mulitiple strings.

```
+ (void)pushEvent:(NSString *)eventName attributes:(NSDictionary *)attributes;
```

### 2.3.2 Sending purchasing Event

Push the Event at the purchasing in APP
There are 2 types of sending setting at the purchasing (Auto and manual)
both need setup at the initialization SDK (To avoid duplication of events during auto sending setting not with manual sending setting.)

* Auto sending

Call up below in didFinishLaunchingWithOptions in AppDelegate.m at the initialization SDK

```
 + (void)setAutoSubmitForPayment:(BOOL)
```

e.g.

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    [GNDTracker initialize:@"12345678" conversionTracking:YES appUrl:@"sampleapp://jp.co.geniee.sample"];
    [GNDTracker setAutoSubmitForPayment:YES];
    (略)
    return YES;
}
```

* Manual sending

Call up below

```
+ (void)pushPurchase:(NSString *)productId price:(float)price currency:(NSString *)currency
```

e.g.

```
[GNDTracker pushPurchase:productId price:@(200.0) currency:@"JPY"];
```

<br>

## 2.4 Setting Conversion mesurement

If conversion measurement is executed, You have to use URL scheme and return control to the app (apps are implemented using the SDK) after executing conversion mesurement.

Need to setup process below.

 * Setting URL scheme to APP
 * Designate above URL scheme to SDK at the initialization SDK
 * Implement OpenURL method of UIApplicationDelegate protocol

### 2.4.1 Setting URL scheme to APP

Press the + button under the heading URL Types in Info tab, adds a set of URL schemes.

Reference
![](images/URL_Types.png)

### 2.4.2 Designate APP URL scheme at the initialization SDK
Designate APP URL scheme shortly after initialization SDK.
Designate by using Method below.

```
+ (void)setAppUrl(NSString *)appUrl;
```

e.g. (initalization SDK)
```
[GNDTracker initialize:@"12345678"];
[GNDTracker setAppUrl:@"sampleapp://jp.co.geniee.sample"];
```

### 2.4.3 Implement OpenURL method
Implement the OpenURL method of UIApplicationDelegate protocol in AppDelegate.m file.
Passing the parameter to openURL method.
And passing those parameter to handleUrlScheme method of GNDTracker.

e.g.
```
    - (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation {
        [GNDTracker handleUrlScheme:url sourceApplication:sourceApplication annotation:annotation];
    }
```

### 2.4.4 Others

APP Version(is using conversion mesurement) setup with x.y.z (e.g.:1.0.0)
Can not excute conversion mesurement with x.y
