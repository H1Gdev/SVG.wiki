# SVG

Scalable Vector Graphics

- svg
  - File extension is `.svg`.
  - MIME type is `image/svg+xml`.
- svgz
  - File extension is `.svgz`.
  - MIME type is `image/svg+xml`.
  - Encoding is `gzip`.

## W3C

[Latest version](https://www.w3.org/TR/SVG/)

- [SVG 2](https://www.w3.org/TR/SVG2/)
- [SVG 1.1 (Second Edition)](https://www.w3.org/TR/SVG11/)
- [SVG 1.0](https://www.w3.org/TR/SVG10/)

|Combinator||
|:-|:-|
|`\|\|`|Concat|

## MDN

[SVG: Scalable Vector Graphics](https://developer.mozilla.org/docs/Web/SVG)

## Software

- [Inkscape](https://inkscape.org/)

# [SVG](https://github.com/vvvv/SVG)

[![NuGet version](https://badge.fury.io/nu/svg.svg)](https://badge.fury.io/nu/svg)

## Svg

### Elements

|Class|Element|
|:-|:-|
|`SvgFragment`|`<svg>`|
|`SvgRectangle`|`<rect>`|
|`SvgCircle`|`<circle>`|
|`SvgEllipse`|`<ellipse>`|
|`SvgLine`|`<line>`|
|`SvgPolygon`|`<polygon>`|
|`SvgPolyline`|`<polyline>`|
|`SvgPath`|`<path>`|
|`SvgText`|`<text>`|
|`SvgTextSpan`|`<tspan>`|
|`SvgDefinitionList`|`<defs>`|
|`SvgUnknownElement`||
|`NonSvgElement`||

|`SvgElement`||
|:-:|:-:|
|&uarr;||
|`SvgVisualElement`||
|&uarr;|&uarr;|
|`SvgPathBasedElement`|`SvgTextBase`|
|&uarr;||
|`SvgMarkerElement`||

#### SvgElement

##### Attribute
```cs
protected internal virtual SvgAttributeCollection Attributes { get; }
// -> SVG attributes

public SvgCustomAttributeCollection CustomAttributes { get; }
// -> User custom attributes
```

##### SvgAttributeCollection

|Method||
|:-|:-|
|`GetAttribute`||
|`GetInheritedAttribute`|== Indexer|

`attributeValue` > `parentAttributeValue` > `defaultValue`

#### SvgVisualElement

##### Boundary

```cs
public abstract GraphicsPath Path(ISvgRenderer renderer);
// renderer
//  null -> Boundary with stroke.
//  other -> Boundary without stroke.

public RectangleF Bounds { get; }
// -> Boundary with stroke.
```

#### SvgDocument

- Load
  - `Open`
  - `FromSvg`
    - `FlushStyles`
- Set
  - `BaseUri` (if needed.)
- Render
  - `Draw`
    - `Render`
- Save
  - `Write`

#### SvgElementFactory

#### SvgElementAttribute

|Parameter|Description|
|:-|:-|
|ElementName||

### Attributes

#### TypeConverter

[TypeConverter](#typeconverter-1)

[TypeConverterAttribute](#typeconverterattribute)

|Class|Type|
|:-|:-|
|`SvgUnitConverter`|length|
|`SvgPaintServerFactory`|color|
|`SvgPathBuilder`|path data|

- do not use [EnumConverter](https://docs.microsoft.com/dotnet/api/system.componentmodel.enumconverter).

#### SvgPaintServer

|`SvgElement`||||||
|:-:|:-:|:-:|:-:|:-:|:-:|
|&uarr;||||||
|`SvgPaintServer`||||||
|&uarr;|&uarr;|&uarr;|&uarr;||&uarr;|
|`SvgColourServer`|`SvgDeferredPaintServer`|`SvgFallbackPaintServer`|`SvgGradientServer`||`SvgPatternServer`|
||||&uarr;|&uarr;||
||||`SvgLinearGradientServer`|`SvgRadialGradientServer`||

[SpecifyingPaint](https://www.w3.org/TR/SVG11/painting.html#SpecifyingPaint)

#### SvgAttributeAttribute

|Parameter|Description|
|:-|:-|
|Name||
|NameSpace|Namespace URI.(**svg**, xml, xlink)|

### Render

#### SvgRenderer

- Implement `IGraphicsProvider` and `ISvgRenderer`.
- Has `Graphics`.

##### `Graphics` settings

```cs
public static ISvgRenderer FromImage(Image image)
{
    g.PixelOffsetMode = PixelOffsetMode.Half;
    g.CompositingQuality = CompositingQuality.HighQuality; // for compositing.
    // for text.
    g.TextRenderingHint = TextRenderingHint.AntiAlias;
    g.TextContrast = 1;
}
```

```cs
g.SmoothingMode = SmoothingMode.AntiAlias;
// -> completely horizontal and one width lines are blurred...
```

## Svg.Pathing

|Class|Command|
|:-|:-|
|`SvgMoveToSegment`|`M` `m`|
|`SvgClosePathSegment`|`Z` `z`|
|`SvgLineSegment`|`L` `l`|
||`H` `h`|
||`V` `v`|
|`SvgCubicCurveSegment`|`C` `c`|
||`S` `s`|
|`SvgQuadraticCurveSegment`|`Q` `q`|
||`T` `t`|
|`SvgArcSegment`|`A` `a`|

## Svg.FilterEffects

### Elements

|Class|Element|
|:-|:-|
|`SvgFilter`|`<filter>`|
|`SvgGaussianBlur`|`<feGaussianBlur>`|

|`SvgElement`||
|:-:|:-:|
|&uarr;|&uarr;|
|`SvgFilter`|`SvgFilterPrimitive`|

## Svg.Css

### CSS

- [ExCSS](https://github.com/TylerBrinks/ExCSS)
  - full LINQ support.
- [Fizzler](https://github.com/atifaziz/Fizzler)
  - like functional. 

## [System.ComponentModel](https://docs.microsoft.com/dotnet/api/system.componentmodel)

### [TypeConverter](https://docs.microsoft.com/dotnet/api/system.componentmodel.typeconverter)

- If `destinationType` is [string](https://docs.microsoft.com/dotnet/api/system.string), `CanConvertTo` always returns true and `ConvertTo` calls [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring).

### [TypeConverterAttribute](https://docs.microsoft.com/dotnet/api/system.componentmodel.typeconverterattribute)

## [System.Drawing](https://docs.microsoft.com/dotnet/api/system.drawing)

GDI+(Graphics Device Interface +)

### [Graphics](https://docs.microsoft.com/dotnet/api/system.drawing.graphics)

- Draw
- Fill

#### [Graphics](https://docs.microsoft.com/dotnet/api/system.drawing.graphics) vs. [TextRenderer](https://docs.microsoft.com/dotnet/api/system.windows.forms.textrenderer)

|Class|Interface|.NET Framework|[SetCompatibleTextRenderingDefault](https://docs.microsoft.com/dotnet/api/system.windows.forms.application.setcompatibletextrenderingdefault)|[UseCompatibleTextRendering](https://docs.microsoft.com/dotnet/api/system.windows.forms.label.usecompatibletextrendering)|
|:-:|:-:|:-:|:-:|:-:|
|[Graphics](https://docs.microsoft.com/dotnet/api/system.drawing.graphics)|GDI+|1.1 -|true|true|
|[TextRenderer](https://docs.microsoft.com/dotnet/api/system.windows.forms.textrenderer)|GDI|2.0 -|false|false|

### [ColorTranslator](https://docs.microsoft.com/dotnet/api/system.drawing.colortranslator)

- LightGr**a**y is LightGr**e**y

### [Brush](https://docs.microsoft.com/dotnet/api/system.drawing.brush)

#### [SolidBrush](https://docs.microsoft.com/dotnet/api/system.drawing.solidbrush)

#### [LinearGradientBrush](https://docs.microsoft.com/dotnet/api/system.windows.media.lineargradientbrush)

#### [TextureBrush](https://docs.microsoft.com/dotnet/api/system.drawing.texturebrush)

- Origin is `Graphics` (0, 0).

### [Pen](https://docs.microsoft.com/dotnet/api/system.drawing.pen)

### [RectangleF](https://docs.microsoft.com/dotnet/api/system.drawing.rectanglef)

### [Region](https://docs.microsoft.com/dotnet/api/system.drawing.region)

- Graphics shape

## [System.Drawing.Drawing2D](https://docs.microsoft.com/dotnet/api/system.drawing.drawing2d)

### [GraphicsPath](https://docs.microsoft.com/dotnet/api/system.drawing.drawing2d.graphicspath)

- `GetBounds()`
  - `GetBounds()` is readonly. (returns Bounds copied.)
  - Bounds is only draw area. (Whitespace character etc. at both ends are not included.)
- `AddPath()`
  - `AddPath()` cannot set empty `GraphicsPath`(`PointCount` is zero). (`ArgumentException` is thrown.)

### [Matrix](https://docs.microsoft.com/dotnet/api/system.drawing.drawing2d.matrix)

## [System.Drawing.Text](https://docs.microsoft.com/dotnet/api/system.drawing.text)

[Remarks](https://docs.microsoft.com/dotnet/api/system.drawing.text#remarks)

### [InstalledFontCollection](https://docs.microsoft.com/dotnet/api/system.drawing.text.installedfontcollection)

### [PrivateFontCollection](https://docs.microsoft.com/dotnet/api/system.drawing.text.privatefontcollection)

## [System.Xml](https://docs.microsoft.com/dotnet/api/system.xml)

### [XmlReader](https://docs.microsoft.com/dotnet/api/system.xml.xmlreader)

#### [XmlReaderSettings](https://docs.microsoft.com/dotnet/api/system.xml.xmlreadersettings)

### ~~[XmlTextReader](https://docs.microsoft.com/dotnet/api/system.xml.xmltextreader)~~

### [XmlWriter](https://docs.microsoft.com/dotnet/api/system.xml.xmlwriter)

#### [XmlWriterSettings](https://docs.microsoft.com/dotnet/api/system.xml.xmlwritersettings)

### ~~[XmlTextWriter](https://docs.microsoft.com/dotnet/api/system.xml.xmltextwriter)~~

## Implements [IDisposable](https://docs.microsoft.com/dotnet/api/system.idisposable)

- [Region](https://docs.microsoft.com/dotnet/api/system.drawing.region) ★
- [GraphicsPath](https://docs.microsoft.com/dotnet/api/system.drawing.drawing2d.graphicspath) ★
- [Matrix](https://docs.microsoft.com/dotnet/api/system.drawing.drawing2d.matrix)
- [Image](https://docs.microsoft.com/dotnet/api/system.drawing.image)
  - [Bitmap](https://docs.microsoft.com/dotnet/api/system.drawing.bitmap)
  - Must **keep** `Stream` open for lifetime of `Image`.
- [Graphics](https://docs.microsoft.com/dotnet/api/system.drawing.graphics)
- [ImageAttributes](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.imageattributes)
- [StringFormat](https://docs.microsoft.com/dotnet/api/system.drawing.stringformat)
- [PrivateFontCollection](https://docs.microsoft.com/dotnet/api/system.drawing.text.privatefontcollection)
- [Stream](https://docs.microsoft.com/dotnet/api/system.io.stream)

# .NET

[Download .NET](https://dotnet.microsoft.com/download)

[Target frameworks](https://docs.microsoft.com/dotnet/standard/frameworks)
- [Supported target frameworks](https://docs.microsoft.com/dotnet/standard/frameworks#supported-target-frameworks)
- [How to specify a target framework](https://docs.microsoft.com/dotnet/standard/frameworks#how-to-specify-a-target-framework)

[microsoft/dotnet](https://github.com/microsoft/dotnet)

## Frameworks

### .NET Framework

- [Reference Source](https://referencesource.microsoft.com/)

#### Assembly

- [Strong Name Signing](https://docs.microsoft.com/dotnet/standard/assembly/strong-named)

### [.NET Core](https://github.com/dotnet/core)

- [.NET Core 2.2 for Visual Studio 2017](https://dotnet.microsoft.com/download/visual-studio-sdks)

### ~~[.NET Standard](https://github.com/dotnet/standard)~~

- [.NET Standard](https://docs.microsoft.com/dotnet/standard/net-standard)

### [.NET](https://github.com/dotnet/core)

- [.NET repositories](https://github.com/dotnet/core/blob/main/Documentation/core-repos.md)
- [.NET Runtime](https://github.com/dotnet/runtime)
- TFM(Target Framework Moniker)

## Tests

### [NUnit](https://nunit.org/)

- [nunit/nunit](https://github.com/nunit/nunit)
- [nunit/nunit3-vs-adapter](https://github.com/nunit/nunit3-vs-adapter)

#### Documentation

- [Documentation](https://docs.nunit.org/)

#### Model

[Constraint Model](https://github.com/nunit/docs/wiki/Constraint-Model) vs [Classic Model](https://github.com/nunit/docs/wiki/Classic-Model)

#### Directory

- `TestContext.TestDirectory`
- `TestContext.WorkDirectory`
- [AppDomain.BaseDirectory](https://docs.microsoft.com/dotnet/api/system.appdomain.basedirectory)
- [Environment.CurrentDirectory](https://docs.microsoft.com/dotnet/api/system.environment.currentdirectory)
- [Directory.GetCurrentDirectory()](https://docs.microsoft.com/dotnet/api/system.io.directory.getcurrentdirectory)

## Windows Application

### Windows Form

### Windows Presentation Foundation (WPF)

- XAML(eXtensible Application Markup Language)

### [Universal Windows Platform (UWP)](https://docs.microsoft.com/windows/uwp/)

### [Windows UI Library (WinUI)](https://docs.microsoft.com/windows/apps/winui/)

- Latest version is `WinUI 3`.

## Documentation

### [docfx](https://github.com/dotnet/docfx)

[![Nuget](https://img.shields.io/nuget/v/docfx)](https://nuget.org/packages/docfx)
[![Nuget](https://img.shields.io/nuget/v/docfx.console)](https://nuget.org/packages/docfx.console)
