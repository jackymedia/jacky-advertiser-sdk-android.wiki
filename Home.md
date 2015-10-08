Welcome to the jacky-advertiser-sdk-android wiki!
# Getting Started
## Table of Contents

* [Install the SDK](#install)
* [Integrate into your project](#integration)
* [Test mode](#testmode)
* [Tracking Events](#tracking)
    * [Tracking Launch](#tracking_launch)
    * [Tracking User Registrations](#tracking_register)
    * [Tracking Purchases](#tracking_purchase)
    * [Tracking Revenues](#tracking_revenue)
* [Further information](#further_information)

<a name="install"></a>
## Install the SDK
### Manual

You can install the SDK manually. To make the integration easier for you, we provide an AAR file.

#### Step 1: Download
Download the latest [SDK archive ZIP](https://github.com/jackymedia/jacky-advertiser-sdk-android/archive/2.0.0.zip) and unzip it to an arbitrary location.

#### Step 2: Add Jacky Advertiser AAR to project
Open the folder that was unzipped and drag and drop the ```jackyadvertisersdk.aar``` into the ```libs``` directory of your project.
![Advertiser AAR](wiki/images/advertiser_aar_drag_drop.png)


<a name="integration"></a>
## Integration
### Add dependencies setting
```
repositories {
    flatDir {
        dirs 'libs'
    }
}

dependencies {
    compile 'com.android.support:appcompat-v7:22.2.0'
    compile 'com.google.android.gms:play-services-ads:7.8.0'
    compile(name:'jackyadvertisersdk-2.0.0', ext:'aar')
}
```
### Add permission settings
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

### Modify proguard.cfg(If you app has proguarad enabled.)
```
-dontwarn com.jackymedia.advertiser.**

-keep class com.jackymedia.advertiser.** { *; }
-keep interface com.jackymedia.advertiser.** { *; }
```

<a name="testmode"></a>
## Test mode

To make initial testing easier for you, we provide a **test mode**, which allows you to test all features of the SDK without further configuration in the Jacky Advertiser Dashboard.

**Important: Before you can submit actual tracking requests, you need to hit every tracking event once with test mode enabled! This is a safety net to ensure that your tracking code is correct. You can see the verification status for every event type in your [Jacky Advertiser Dashboard](https://www.jackymedia.com/advertiser/).**

By default, test mode is disabled, so let's enable it for now. You can toggle test mode via the ```setTestModeEnabled``` method on ```AdvertiserManager```. 

```java
// TestMode
AdvertiserManager.getInstance().setTestModeEnabled(true);
```
**Please note:** Even with test mode enabled, you still need a Jacky advertiser account and call AdvertiserManager.initialize() with your API key and API secret!

<a name="tracking"></a>
## Tracking Events

The Jacky Advertiser SDK allows you to track several different kinds of events, like user registrations, in-app purchases, or even custom events.

In general, the event tracking API is "fire and forget" - just submit your tracking request and forget about it. The Jacky SDK will do the heavy lifting and ensure that all events are delivered by repeating failed requests, monitoring the device's connectivity and potentially storing unsent tracking requests in a persistent queue for later retrying.

For this reason, the tracking API does not allow to pass completion blocks/callbacks. However, in case you are interested in failures (which is generally a good idea, especially during development), you can [register a delegate](#delegate).

**Please note: The SDK will detect if the user's app installation originates from the Jacky network (that is, if the user is coming from a Jacky ad). If this is not the case, event tracking is immediately disabled.**

<a name="tracking_launch"></a>
### Tracking Launch
```java
AdvertiserManager.getInstance().trackLaunch(new ApiListener() {
    @Override
    public void onSuccess() {
        // everything went fine
    }

    @Override
    public void onError(JackyException e) {
        // there was some issue     
    }
});
```

<a name="tracking_register"></a>
### Tracking User Registrations

Tracking user registrations is easy. Just supply a unique user ID and an arbitrary (human-readable) name of that user:

```java
AdvertiserManager.getInstance().trackRegister("123", "John Doe", new ApiListener() {
    @Override
    public void onSuccess() {
        // everything went fine
    }

    @Override
    public void onError(JackyException e) {
        // there was some issue     
    }
});
```

This code should usually be called within the completion handler for successful registrations. The user ID can be an arbitrary ID string, as long as it is unique.

<a name="tracking_purchase"></a>
### Tracking Purchases
```java
AdvertiserManager.getInstance().trackPurchase(new BigDecimal("19.99"), "EUR", new ApiListener() {
    @Override
    public void onSuccess() {
        // everything went fine
    }

    @Override
    public void onError(JackyException e) {
        // there was some issue
    }
});
```

<a name="tracking_revenue"></a>
### Tracking Revenues
```java
AdvertiserManager.getInstance().trackRevenue(new BigDecimal("0.99"), "EUR", "John Doe" new ApiListener() {
    @Override
    public void onSuccess() {
        // everything went fine
    }

    @Override
    public void onError(JackyException e) {
        // there was some issue
    }
});
```

<a name="further_information"></a>
## Further information

Of course, we also have a [**full API reference**](http://jackymedia.github.io/jacky-advertiser-sdk-android/).