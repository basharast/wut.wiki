Welcome to the WUT wiki!

## Important links

<a href="https://github.com/basharast/wut/wiki/Privacy">Privacy Policy</a>

<a href="https://github.com/basharast/wut/wiki/Mega-Repo">Generate MEGA-Repo</a>

<a href="https://github.com/basharast/wut/wiki/GitHub-Item">GitHub Item</a>

<a href="https://github.com/basharast/wut/wiki/Commander-Script">Commander Documentation</a>

<a href="https://github.com/basharast/wut/tree/main/Commander">Commander Demos</a>

## Integrate your app with WUT

You can use the following URIs to invoke WUT on specific commands:

- `wutb::WebURL` or `wutb:WebURL`: Invoke WUT built-in browser
- `wuts::FileToken` or `wuts:FileToken`: Invoke WUT files manager [Checkout [SharedStorage](https://learn.microsoft.com/en-us/uwp/api/windows.applicationmodel.datatransfer.sharedstorageaccessmanager)]
- `wut::FileURL` or `wut:FileURL`: Invoke WUT file download manager
- `wuti::FileID` or `wuti:FileID`: Invoke WUT file locator [ID can be copied while sharing from WUT]

## Register Packages

Starting from WUT 1.4.21 you will be able to register packages as developer mode

to keep the packages functioning you must understand the following:

- WUT will extract the package to `Custom->WUTPackages`
- The package will be registered from this folder
- You shouldn't remove/move this folder
- Developer mode must be enabled on your system ([Click here](https://learn.microsoft.com/en-us/gaming/game-bar/guide/developer-mode))
- External storage is not supported
