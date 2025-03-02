> [!NOTE]
> If you think the announcement placeholders you are creating would be a good fit for Create: Tramways (whether they pull info from Create, an existing compat, or even a new compat), you could submit a pull request. Please ask in the Discord or Issues before submitting the feature.

## For trains

You will need to implement the `getProperties` method from the [`TrainInfo.PropertyGetter`](https://github.com/PurpleCreate/Tramways/blob/859310008c9a11d986d7f253aa2fc0bdbe3cebc3/common/src/main/java/purplecreate/tramways/content/announcements/info/TrainInfo.java#L127) interface. You are supplied with an instance of [`Train`](https://github.com/Creators-of-Create/Create/blob/mc1.20.1/dev/src/main/java/com/simibubi/create/content/trains/entity/Train.java) and you should return a map (where the keys and values are strings). Important: you should not prepend a prefix here, this is done for you.

To register your property getter, call `TrainInfo.registerPropertyGetter` and supply it your prefix and a new instance of your property getter. This registration call should be made in some sort of common (runs on both server and client) initialisation method.

## For stations

> [!NOTE]
> Custom placeholders are not available for stations yet, but any placeholder you add to a train will be available in station announcements

## See also:

- For trains
  - [Javadoc](https://purplecreate.github.io/Tramways/purplecreate/tramways/content/announcements/info/TrainInfo.PropertyGetter.html)
  - [Implementation example: CRNTrainInfo](https://github.com/PurpleCreate/Tramways/blob/main/common/src/main/java/purplecreate/tramways/compat/createrailwaysnavigator/CRNTrainInfo.java)
  - [Registration/Conditional Registration example](https://github.com/PurpleCreate/Tramways/blob/859310008c9a11d986d7f253aa2fc0bdbe3cebc3/common/src/main/java/purplecreate/tramways/TExtras.java#L56)
