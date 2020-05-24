Here is setup guide for Android apps:

1) Include all files under java.com.logpost.android folder into your Android Studio project
2) LogPost service API Gateway URL OR host IP should be configured as per your application framework. In this framework, this IP is setup in LogPostMessage.java file in LOGPOST_SERVICE_IP. You may like to read this from application preferences and set here
3) Following entries need to be made in strings.xml file under res\values

```xml
<string name="app_name">LogPostDemo</string>
<string name="warn_url">logpost-ws/warn</string>
<string name="info_url">logpost-ws/info</string>
<string name="error_url">logpost-ws/err</string>
```

4) Create your App's Application class derived from Android Application class and override onCreate and onCreate methods. Start looper in onCreate method an stop looper in onTerminate method. 

```xml
    @Override
    public void onCreate(){
        super.onCreate();

        applicationInstance = this;
        Logger.startLooper();
    }

    @Override
    public void onTerminate() {

        Logger.stopLooper();
        super.onTerminate();
    }
```
_Exposing reference of application class here to read service methods from string.xml methods. This can be removed if you want to pass context reference differently to model classes._

5) Log messages to logcat and logpost service by calling below methods:

```xml
info logs - Logger.i(TAG, "<<message>>")
warning logs - Logger.w(TAG, "<<message>>")
error logs - Logger.e(TAG, "<<message>>")
exception logs - Logger.e(TAG, "<<message>>", <<exception reference>>)
```


[LogPost Overview](https://github.com/dhapola/LogPost/wiki/LogPost-Overview)

[LogPost Service Setup](https://github.com/dhapola/LogPost/wiki/LogPost-Service-Setup)

[Android Client Setup](https://github.com/dhapola/LogPost/wiki/Android-Client-Setup)

[WebClient Setup](https://github.com/dhapola/LogPost/wiki/WebClient-Setup)
