### Style

```cs
var doc = new SvgDocument
{
    Width = 100,
    Height = 100,
};
var text = new SvgText("Test")
{
    X = new SvgUnitCollection(),
    Y = new SvgUnitCollection(),
    Fill = new SvgColourServer(System.Drawing.Color.Blue),
};
text.X.Add(new SvgUnit(0f));
text.Y.Add(new SvgUnit(20f));
text.AddStyle("cursor", "pointer", 0);
doc.Children.Add(text);
// can not apply style...
doc.Write("output.svg");
```

It is useless to make it public....


### Mask

https://developer.mozilla.org/docs/Web/SVG/Element/mask

https://www.w3.org/TR/SVG11/masking.html#Masking
