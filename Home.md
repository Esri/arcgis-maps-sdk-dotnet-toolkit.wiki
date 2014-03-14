- [Building the Toolkit](Build)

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

<i>Note: Some of the following examples assumes an ArcGIS map view control named 'MyMapView' containing an ArcGIS map named 'MyMap' is present.</i>

- [Legend - Displays a legend for a set of layers in your map.](Legend-Control)
- [Attribution - Displays copyright/attribution information for layers in your map.](Attribution-Control)
- [ScaleLine - Displays current scale reference.](ScaleLine-Control)
- [SignInDialog - (Desktop only) SignIn dialog that challenges the user when accessign ArcGIS secured resources.](SignInDialog-Control)
- [FeatureDataField - Edit control for working with individual feature attributes.](FeatureDataField-Control)
- [FeatureDataForm - A simple form layout of all editable fields in a feature using the FeatureDataField for each attribute.](FeatureDataForm-Control)