GraphicsPath not disposed...


struct-use-10-f.svg is write issue ?

### Path
Relative commands cannot be expressed in code.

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