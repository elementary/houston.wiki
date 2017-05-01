AppCenter Dashboard has a few requirements that must be met in order to publish your app. For a quick intro on writing apps for elementary OS, check out our [Getting Started](https://elementary.io/docs/code/getting-started) guide.

### Technical Requirements
It must be hosted in a [GitHub repository](https://elementary.io/docs/code/getting-started#pushing-to-github). AppCenter Dashboard works by importing source code from a GitHub repository and building it in a clean environment. Binaries cannot be uploaded.

It must come with an [appdata.xml file](https://elementary.io/docs/code/getting-started#appdata). AppCenter uses this metadata to create a listing for your app. It cannot be displayed in AppCenter without it.

It must come with a [.desktop file](https://elementary.io/docs/code/getting-started#the-desktop-file). elementary OS uses a .desktop file to display your app in the applications launcher and the dock. Without this file, your app will not be visible to users.

It must come with [Debian packaging](https://elementary.io/docs/code/getting-started#packaging). elementary OS uses Debian packages to manage software installation and updates. Your app cannot be downloaded without it.

It must be a native Gtk3 app. Web apps, Electron apps, Qt apps, and other non-native apps will be rejected during the review process.

### Legal Requirements
You must have permission to redistribute any software you attempt to publish through AppCenter. If you are not the copyright holder or the source code is not openly licensed, you likely do not have permission to redistribute the software.

You must have permission to use any trademarks in your software or its metadata. You may not publish your app using trademarks reserved by others.