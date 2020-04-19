### Font

#### Issues

- PrivateFontCollection
	- https://github.com/vvvv/SVG/blob/40600c77bbd93c173694dbe14dfa7ff5ddb337e1/Source/SvgElementStyle.cs#L473
		- leak...
	- https://github.com/vvvv/SVG/blob/a5c35959592fc1c2696312fa630f72dfdb8d1b5c/Source/SvgFontManager.cs#L42
		- has no meaning...
- InstalledFontCollection
	- do not create.
- Svg.Text.FontFamily
	- define but not use.
- FontFamily is not disposed.
- What is `FontDefns` in `SvgDocument` ? ([#333](https://github.com/vvvv/SVG/pull/333))
- Add Localized ([#706](https://github.com/vvvv/SVG/pull/706))
- Remove `FontLoaderCallback` ([#414](https://github.com/vvvv/SVG/pull/414))

#### Purposes

- Manage `PrivateFontCollection`.
- Dispose `PrivateFontCollection`.
- Dispose `FontFamily`.
- Expand `LocalizedFamilyNames`.

### CSS

font-family `+`

https://www.w3.org/TR/css-fonts-3/#font-family-prop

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





`GraphicsPath`, `PrivateFontCollection` not disposed...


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

```bat
taskkill /IM explorer.exe /F
explorer.exe
```

[EditorConfig](https://editorconfig.org/)