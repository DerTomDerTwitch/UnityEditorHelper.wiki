### Layer Attribute

Can be applied to any integer property/field. Replaces the default integer field editor with a dropdown field of all Layers.

```csharp
[Layer]
public int LayerTest;
```

![Imgur](http://i.imgur.com/ApZcIaa.png)

### SortingLayer Attribute

Can be applied to any integer property/field. Replaces the default integer field editor with a dropdown field of all Sorting Layers.

```csharp
[SortingLayer]
public int SortingLayerTest;
```

![Imgur](http://i.imgur.com/gAwlO7U.png)

### Tag Attribute

Can be applied to any string property/field. Replaces the default text field editor with a dropdown field of all Tags.

```csharp
[Tag]
public string TagTest;
```

![Imgur](http://i.imgur.com/JqypWpZ.png)


### Limit Attribute

Can be applied to any integer property/field. Can be used to set a lower limit and/or upper limit to keep the value within a specific range.

**Example 1: Allow only positive values**
```csharp
[Limit(0)]
public int LimitTest;
```

**Example 2: Allow only values between 5 and 12**
```csharp
[Limit(5,12)]
public int LimitTest;
```