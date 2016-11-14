## Integrating AppMonitor to your application
You can install AppMonitor to your projects in two ways
### Instalation using  CocoaPods (Recommented)
[CocoaPods](http://cocoapods.org) is a dependency manager for Cocoa projects. You can install it with the following command:

```bash
$ gem install cocoapods
```
To integrate AppMonitor into your Xcode project using CocoaPods, specify it in your `Podfile`:

```ruby
platform :ios, '8.0'
use_frameworks!

target '<Your Target Name>' do

pod 'AppMonitor', '~> 1.7'

end
```
### Manual Instalation
For Manual integration follow below steps

######     1. Download the AppMonitor.framework file to your system

######     2. Drag and drop framework to your Xcode project .In the displayed dialog, choose Create groups for any added folders and select Copy items into destination group's folder. This will copy framework to your project folder.

######    3. Add AppMonitor framework to the embeded framework section of your Xcode project (Target -> General Tab -> Embeded Binaries


You are done.
