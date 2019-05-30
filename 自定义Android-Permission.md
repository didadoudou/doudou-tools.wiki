1、在frameworks/base/data/etc/platform.xml中添加
`<permission name="android.permission.VEHICLE_SEND" >
        <group gid="vehicle_send" />
</permission>`
2、在system/core/include/private/android_filesystem_config.h中添加
`#define AID_VEHICLE_SEND 8001`
3、在frameworks/base/core/res/AndroidManifest.xml中添加
`<permission android:name="android.permission.VEHICLE_SEND"
        android:protectionLevel="signature"
        android:label="vehicle send" />`
