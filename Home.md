## Include Tunnl Mobile Ads SDK using Android Studio

There are two required files to use our api:
* tunnlmobileads.jar
* google play services

### _Adding tunnlmobileads.jar and Google play services as dependency_

Firstly, as you can see at the picture below, after downloading _tunnlmobileads.jar_ file from our page, it is supposed to be placed into "libs" folder under your project. Copy _tunnlmobileads.jar_ file and paste it into "libs" folder.

Secondly and finally, the library is supposed to be included and compiled at "build.gradle". The picture below illustrate how to do it. 

<img src="http://www.gamedistribution.com/images/gd-android/gdand2.png" width="700">

## How to Use

```
TunnlAds.Init(context, "com.test.mobile", new AdsListener() {
            @Override
            public void onAdClosed() {
                super.onAdClosed();
            }

            @Override
            public void onAdStarted() {
                super.onAdStarted();
            }

            @Override
            public void onAdRecieved(AdEvent data) {
                super.onAdRecieved(data);
            }

            @Override
            public void onAdFailed(String msg) {
                super.onAdFailed(msg);
            }

            @Override
            public void onAPIReady() {
                super.onAPIReady();
                TunnlAds.RequestBannerAd(TunnlAdSize.BANNER, AdAlignment.CENTER, AdPosition.BOTTOM);
                // TunnlAds.RequestInterstitialAd();
            }

            @Override
            public void onAPINotReady(String error) {
                super.onAPINotReady(error);
            }
        });
```

### _Initialize_

There are three parameters required to invoke init function: bundle id of your game, activity context which is required to show the ad in. You can also pass an event listener to listen ad events.

### _Request Ad_

There are two types ads which the developer can request for: Interstitial and banner ads.

**Interstitial ads** are full screen ads that cover the interface of their host application. They're typically displayed at natural transition points in the flow of an application, such as between activities or during the pause between levels in a game. 

**Banner ads** are rectangular graphic display that stretches across bottom of a website.

### _Events_

**onAdReceived**: This event is fired when an ad is received. Also "adType" of data contains the type of ads loaded.

**onAdStarted**: This event is fired when an ad starts to show up.

**onAdClosed**: This event is fired when an ad is closed.

**onAdFailed**: This event is fired when an ad is failed to load. Also, "message" of data contains why.

**onAPIReady**: This event means the api is ready to serve ads. You can request an ad here if you desire.

**onAPINotReady**: When something goes wrong with the api, this event is invoked. Api is supposed to be init again.
