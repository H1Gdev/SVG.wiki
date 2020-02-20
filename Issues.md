https://github.com/vvvv/SVG/issues/440

### crop
```cs
using (var image = new Bitmap(100, 100))
{
using (var g = Graphics.FromImage(image))
{
    g.TranslateTransform(-50, -50);
    svgDoc.Draw(g);
}
image.Save(Path.Combine(outputDir, "image.png"));
}
```

https://github.com/vvvv/SVG/issues/675

https://github.com/vvvv/SVG/issues/541#issuecomment-518098717

Extensions

```svg
<?xml version="1.0" encoding="utf-8"?>
<svg
  viewBox="0 0 200 200"
  xmlns="http://www.w3.org/2000/svg"
  xmlns:xlink="http://www.w3.org/1999/xlink">
  <g>
    <defs>
      <text id="text1">Text</text>
    </defs>
  </g>
  <use xlink:href="#text1" x="50" y="120" font-size="48" />
</svg>
```

```xml
<svg>
  <g>
    <defs>
      <text />
    </defs>
  </g>
  <use />
</svg>
```

gaussian

* negative
* zero
* more two
* filter effect error policy(throw exception and output original)

https://github.com/vvvv/SVG/issues/604

- ReadAttributeValue

https://github.com/vvvv/SVG/issues/84

```svg
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg
   xmlns="http://www.w3.org/2000/svg"
   xmlns:xlink="http://www.w3.org/1999/xlink"
   version="1.1"
   width="434.69778"
   height="206.8298">
  <defs>
    <filter
       x="-0.25"
       y="-0.25"
       width="1.5"
       height="1.5"
       color-interpolation-filters="sRGB"
       id="filter4020">
      <feGaussianBlur
         id="feGaussianBlur4022"
         in="SourceAlpha"
         stdDeviation="2"
         result="blur" />
      <feColorMatrix
         id="feColorMatrix4024"
         result="bluralpha"
         type="matrix"
         values="1 0 0 0 0 0 1 0 0 0 0 0 1 0 0 0 0 0 0.989 0 " />
      <feOffset
         id="feOffset4026"
         in="bluralpha"
         dx="0"
         dy="1"
         result="offsetBlur" />
      <feMerge
         id="feMerge4028">
        <feMergeNode
           id="feMergeNode4030"
           in="offsetBlur" />
        <feMergeNode
           id="feMergeNode4032"
           in="SourceGraphic" />
      </feMerge>
    </filter>
  </defs>
  <text
     x="135.05733"
     y="65.903526"
     xml:space="preserve"
     style="font-size:21.02058983px;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;text-align:start;line-height:125%;letter-spacing:0px;word-spacing:0px;writing-mode:lr-tb;text-anchor:start;fill:#ffffff;fill-opacity:1;stroke:none;filter:url(#filter4020);font-family:Optima;-inkscape-font-specification:Optima">
    <tspan
       x="135.05733"
       y="65.903526"
       style="font-family:Tahoma;-inkscape-font-specification:Tahoma">RESEARCH FIELD</tspan>
  </text>
</svg>
```
* filter...
* text...
* render...


https://github.com/vvvv/SVG/issues/435

pattern ViewBox issue.