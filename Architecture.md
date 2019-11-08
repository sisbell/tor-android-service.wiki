![Packages](https://github.com/sisbell/tor-android-service/blob/docs/docs/TOPLPackages.png)

## Integration

1. **VPN**

Tor Browser does not depend on the VPN module. _Move VPN into its own module_ so it can be built and used if needed. This will require decoupling various preference fields and making the VPN service optional within TorService

2. **TorService**

Currently TOPL launches tor as a process. _Use tor as an embedded service with JNI layer_.

3. **Installation**

_Create common installer for config files and native libraries_. Tor Android Service only installs config files, not the the tor libraries. This is done by naming the native library libTor.so . Android knows to pick this up and install it. Orbot has fallback logic to handle native library installation itself. Such fallbacks were needed to deal with installation bugs on certain Android devices. I believe such bugs are no longer common and shouldn't be needed anymore.

4. **Settings**

Settings and preferences could be moved into its own module for Android, a standard module that could be extended if needed. The reason would be to allow divergent paths for the implementation of tor settings but keeping the interface the same.

5. **Broadcasts**

Orbot broadcasts messages from TorService to the main app to update logs and metrics that are displayed to the user. Most of these are supported in the TOPL EventBroadcaster. However, I can see Orbot evolving where it needs to add additional ones. We need to find a way to handle this case, allowing specialization when needed.


