The "Tasty.ViewModel.JsonNet" library contains a few overrides for "Tasty.ViewModel" to make sure collections play nicely with Newtonsoft.Json by adding [JSONIgnore] flags to some properties.
Use this library if you need so save collections as json.

**Requires Newtonsoft.Json 9.0.0 or higher!**

* NuGet: `Install-Package TastyApps.Core.ViewModel.JsonNet -Version 1.0.4`
* GitHub packages: `dotnet add PROJECT package TastyApps.Core.ViewModel.JsonNet --version 1.0.4`
* Or build it yourself by cloning this repository

The steps of setting up collections of type "JsonObservableCollection<T>" and "JsonObservableStackCollection<T>" are exactly the same as described in "[Bindable collections & observing changes](https://github.com/BlackTasty/Tasty.Toolkit/wiki/ViewModel---Bindable-collections-&-observing-changes)".

***

> Next up: [Commands](https://github.com/BlackTasty/Tasty.Toolkit/wiki/ViewModel---Commands)