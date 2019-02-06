# Product Features

Store allows merchants to add features to their products, both in a structured and unstructured form.

## Feature

A feature is defined as such:

```
// Feature specifies a characteristic of a product, e.g. its
// width or height.
type Feature struct {
	Kind   string   `json:"kind,omitempty"`
	Name   string   `json:"name"`
	Values []string `json:"values"`
	Unit   string   `json:"unit,omitempty"`
}
```

A `Product` can have a list of such features.

A `Feature` is considered valid (e.g. when importing) when it has a `Name` and at least one `Value`. Before importing, whitespace is trimmed from all strings and the values are sorted.

Here are a few examples of valid features:

```
// An unstructured feature describing the Voltage of a product as being 110 Volt.
f1 := &Feature{Kind: "", Name: "Voltage", Values: []string{"110"}, Unit: "Volt"}

// An unstructured feature describing the Voltage of a product as both/either 110 and 220 V.
f2 := &Feature{Kind: "", Name: "Voltage", Values: []string{"110", "220"}, Unit: "V"},

// A structured feature describing the max. nominal voltage as described by feature 02-BAC679 in eCl@ss 8.0.
// In this case, the Name is the IrdiPR, a worldwide unique key describing a combination of
// "Supplier+TypeOfSE+Identifier+VersionNumber".
f3 := &Feature{Kind: "ECLASS-8.0", Name: "0173-1#02-BAC742#004", Values: []string{"110.0"}, Unit: "VLT"},

// A structured feature describing the max. nominal voltage as described by feature BAC742 in eCl@ss 8.0.
// In this case, the Name is the just the Identifier of the feature as defined in the eCl@ss 8.0 specs.
f4 := &Feature{Kind: "ECLASS-8.0", Name: "BAC742", Values: []string{"110.0"}, Unit: "VLT"},
```

Store doesn't enforce any kind of structure on `Kind`, `Name`, `Values` or `Unit`, as different projects might use different forms for its features. Store simply passes data on. It is up to the consumer to interpret the data accordingly.

Store currently doesn't have built-in knowledge of features in standard classifications, but that might change in the future. Once that is implemented, Store can validate that features are correct for a specific project.

## Import

Features can be imported by all supported import mechanisms.

### Excel

Excel import currently allows importing features by columns named as `FNAMEx`, `FVALUEx` and `FUNITx`, where `x` starts with 1 and must be consecutive (or feature import stops).

* `FNAMEx` is the feature name as described above
* `FVALUEx` is the feature value as described above
* `FUNITx` is the feature unit as described above

The Excel import currently has the following shortcomings:

* You cannot import the feature `Kind`.
* You cannot import multiple feature values.

### BMEcat 1.2

BMEcat import imports all specified `ARTICLE_FEATURES` of a product.

If the value of `REFERENCE_FEATURE_SYSTEM_NAME` for a specific set of `ARTICLE_FEATURES` has an `ECLASS` prefix, it is considered to be the eCl@ss classification and the feature's `Kind` is set to `ECLASS-x.y` where `x.y` is the version as specified with `<major>.<minor>` versioning scheme in `REFERENCE_FEATURE_SYSTEM_NAME` as specified by BMEcat specification. The UNSPSC standard classification is handled similarly, using a `UNSPSC` prefix as an indicator. All other `ARTICLE_FEATURES` use the `REFERENCE_FEATURE_SYSTEM_NAME` as the feature's `Kind` (notice that `REFERENCE_FEATURE_SYSTEM_NAME` can be an empty string as well).

The `Name`, `Values` and `Unit` fields of a `Feature` are imported by the `FEATURE` elements specified for the given `ARTICLE_FEATURES`, using the `Kind` determined as described above.

* `Name` is copied over from `FNAME`
* `Values` is copied over from `FVALUE`
* `Unit` is copied over from `FUNIT`

Notice these issues with BMEcat import:

* Store doesn't allow feature variants, specified in `VARIANTS`
* Store doesn't import and use the feature order, specified in `FORDER`
* Store ignores the feature's description `FDESCR` and value details `FVALUE_DETAILS`

### API

As outlined in the [Store API documentation for developers](https://developer.meplato.com/store2/rest/products/get), users have to pass features as part of a product. Here's an example:

```
...
"features": [
  {
    "name": "Durchmesser",
    "values": ["900 x 60"],
    "unit": "mm"
  },
  {
    "name": "Einsatzbereich",
    "values": ["Tischsägen", "Blocksägen"]
  },
  {
    "kind": "ECLASS-5.1",
    "name": "BAA919001",
    "values": ["12"],
    "unit": "mm"
  }
],
...
```