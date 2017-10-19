## ArcGIS Runtime SDK for .NET

Two concurrent and supported versions of ArcGIS Runtime SDK are now available: 100.x and 10.2.x:

- [100.x (current version)](https://developers.arcgis.com/net/latest/)
- [10.2.x (previous version)](https://developers.arcgis.com/net/10-2/)

Resources for ArcGIS Runtime SDK for .NET Toolkit v10.2.7.1234:

- [NuGet Package] (https://www.nuget.org/packages/Esri.ArcGISRuntime.Toolkit/10.2.7.1234)
- [Release Source Code](https://github.com/Esri/arcgis-toolkit-dotnet/releases/tag/v10.2.7)

## Controls

Once a reference to the ArcGIS Toolkit is made in a project, register the xmlns namespace in the `Page` or `UserControl` where you want to use a Toolkit control:

Windows Store:
```xml
  xmlns:esriTK="using:Esri.ArcGISRuntime.Toolkit.Controls" 
```
Windows Phone:
```xml
  xmlns:esriTK="clr-namespace:Esri.ArcGISRuntime.Toolkit.Controls;assembly:Esri.ArcGISRuntime.Toolkit" 
```
WPF:
WPF supports broader namespace registration and you can use the same prefix you use for the .NET Runtime SDK.
```xml
  xmlns:esri="http://schemas.esri.com/arcgis/runtime/2013" 
```

<i>Note: Some of the following examples assumes an ArcGIS map view control named 'MyMapView' is present.</i>

- [Legend - Displays a legend for a set of layers in your map.](Legend-Control)
- [Attribution - Displays copyright/attribution information for layers in your map.](Attribution-Control)
- [ScaleLine - Displays current scale reference.](ScaleLine-Control)
- [SignInDialog - (Desktop only) SignIn dialog that challenges the user when accessign ArcGIS secured resources.](SignInDialog-Control)
- [FeatureDataField - Edit control for working with individual feature attributes.](FeatureDataField-Control)
- [FeatureDataForm - A simple form layout of all editable fields in a feature using the FeatureDataField for each attribute.](FeatureDataForm-Control)