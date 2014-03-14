Set the `GeodatabaseFeature` property to the GeodatabaseFeature you want to work with. Use the ApplyCompleted event to listen for when the user clicked apply, and then add the edited feature back into the GeodatabaseFeatureTable using the UpdateAsync(...) method.

```xml
  <esriTK:FeatureDataForm GeodatabaseFeature="{Binding MyGdbFeature}" IsReadOnly="False" />
```