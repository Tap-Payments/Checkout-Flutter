# Pods with a minimum below iOS 15

On Xcode 27, some transitive pods still declare a minimum below iOS 15 and fail to build. Add the deployment target line to the `post_install` hook of your Podfile (as in [`example/cocoapods_example/ios/Podfile`](example/cocoapods_example/ios/Podfile)):

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    flutter_additional_ios_build_settings(target)
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
    end
  end
end
```
