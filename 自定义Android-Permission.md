### 1、frameworks/base/data/etc/platform.xml
`<permission name="android.permission.VEHICLE_SEND" >
        <group gid="vehicle_send" />
</permission>`
### 2、system/core/include/private/android_filesystem_config.h
`#define AID_VEHICLE_SEND 8001`
### 3、frameworks/base/core/res/AndroidManifest.xml
`<permission android:name="android.permission.VEHICLE_SEND"
        android:protectionLevel="signature"
        android:label="vehicle send" />`
