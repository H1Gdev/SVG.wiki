### EnumConverters

Not need `DefaultValue`.

* `SvgCoordinateUnitsConverter` -> `Inherit`...
* `SvgFontWeightConverter` `TODO`
* SvgPatternServer

#484
#486
#577
#599

```cs
SvgDocument.Draw
this.Overflow = SvgOverflow.Auto;

Visible ??
```
#112
#96

```svg
<?xml version="1.0" encoding="utf-8"?>
<svg version="1.1" xmlns="http://www.w3.org/2000/svg" width="220" height="220">
<circle cx="110" cy="110" r="100" stroke="black" stroke-width="1" fill="navy" />
<circle cx="110" cy="110" r="90"  stroke="black" stroke-width="1" fill="blue" />
<circle cx="110" cy="110" r="80"  stroke="black" stroke-width="1" fill="cyan" />
<circle cx="110" cy="110" r="70"  stroke="black" stroke-width="1" fill="springgreen" />
<circle cx="110" cy="110" r="60"  stroke="black" stroke-width="1" fill="lime" />
<circle cx="110" cy="110" r="50"  stroke="black" stroke-width="1" fill="yellow" />
<circle cx="110" cy="110" r="40"  stroke="black" stroke-width="1" fill="orange" />
<circle cx="110" cy="110" r="30"  stroke="black" stroke-width="1" fill="red" />
<circle cx="110" cy="110" r="20"  stroke="black" stroke-width="1" fill="magenta" />
<circle cx="110" cy="110" r="10"  stroke="black" stroke-width="1" fill="darkmagenta" />
</svg>
```

### Paths
Relative commands cannot be expressed in code.

* move ToAbsolute().
* only convert in SvgPathBuilder.

#### absolute
```svg
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="200" height="200">
<path d="M100 20 L20 180 L180 180 Z" />
</svg>
```

#### relative
```svg
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="200" height="200">
<path d="m100 20 l-80 160 l160 0 z" />
</svg>
```





GraphicsPath not disposed...


struct-use-10-f.svg is write issue ?

### Mask

https://developer.mozilla.org/docs/Web/SVG/Element/mask

https://www.w3.org/TR/SVG11/masking.html#Masking

### Why not SvgPointCollection has SvgPoint
https://github.com/vvvv/SVG/commit/3f4ee3330917fed60ae81d4640bab037bb01959e#diff-704003d313cc5414973c6772fa0f8cac

### inherit

```cs
            if (inherited || inherit)
            {
                // error __issue-227-02.svg
                // SvgMarker.Fill is repeated...
                var parent = _owner.Parent;
                if (parent != null)
                {
                    var elementType = parent.GetType();
                    var properties = System.ComponentModel.TypeDescriptor.GetProperties(elementType, new[] { new SvgAttributeAttribute(attributeName) });
                    if (properties.Count > 0)
                    {
                        var descriptor = properties[0];
                        return (TAttributeType)descriptor.GetValue(parent);
                    }
                }
            }
```

[EditorConfig](https://editorconfig.org/)