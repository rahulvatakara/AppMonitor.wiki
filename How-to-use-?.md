## Usage

### Intialising Framework
SDK should be initialised before  invoking any APIs available in the framewok. 

```ObjC
#import <AppMonitor/AppMonitor.h>

[AppMonitor initializeWithAPIKey:<YOUR_API_KEY> logLevel:AppMonitorLoggingLevelAllLogs];
```

### Posting Events

You can post events with name and attributes.

```ObjC
[[AppMonitor sharedSDK]postEvent:@"Test Event" withAttributes:@[@"arg1",@"arg2"]];
```

### Retrieving App Launch Count
This API will returns the app lunch count till that time . It will be returning an `NSInteger`.

```ObjC
[[AppMonitor sharedSDK]appLaunchCount];
```

### Retrieving App spent time
This API will returns the spent time of user in the application till that time . It will be returning an `NSTimeInterval`.
```ObjC
[[AppMonitor sharedSDK]appSpentTime];
```