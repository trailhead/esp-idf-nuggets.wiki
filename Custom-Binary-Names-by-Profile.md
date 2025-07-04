In profile `/profiles/prod1`:

```
-B build-production1 -DBUILD_TYPE=smart_led -DSDKCONFIG=build-production1/sdkconfig -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.prod1"
```

In root `CMakeLists.txt`
```
project(firmware_${BUILD_TYPE})
```