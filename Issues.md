write visibility issue.(like Displayable)

https://www.w3.org/TR/SVG11/painting.html#VisibilityProperty


https://github.com/vvvv/SVG/issues/252

https://github.com/vvvv/SVG/pull/93

https://hugogiraudel.com/2013/02/04/css-gradients/

```svg
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" width="1000" height="1000" version="1.1">
<!-- https://docs.microsoft.com/dotnet/framework/wpf/graphics-multimedia/how-to-paint-an-area-with-a-linear-gradient -->
<defs>
<linearGradient id="horizontal" x1="0" y1="0.5" x2="1" y2="0.5">
<stop offset="0"    stop-color="yellow" />
<stop offset="0.25" stop-color="red" />
<stop offset="0.75" stop-color="blue" />
<stop offset="1"    stop-color="limegreen" />
</linearGradient>
<linearGradient id="horizontal1" x1="1" y1="0.5" x2="0" y2="0.5">
<stop offset="0"    stop-color="yellow" />
<stop offset="0.25" stop-color="red" />
<stop offset="0.75" stop-color="blue" />
<stop offset="1"    stop-color="limegreen" />
</linearGradient>
<linearGradient id="vertical" x1="0.5" y1="0" x2="0.5" y2="1">
<stop offset="0"    stop-color="yellow" />
<stop offset="0.25" stop-color="red" />
<stop offset="0.75" stop-color="blue" />
<stop offset="1"    stop-color="limegreen" />
</linearGradient>
<linearGradient id="vertical1" x1="0.5" y1="1" x2="0.5" y2="0">
<stop offset="0"    stop-color="yellow" />
<stop offset="0.25" stop-color="red" />
<stop offset="0.75" stop-color="blue" />
<stop offset="1"    stop-color="limegreen" />
</linearGradient>
<linearGradient id="diagonal" x1="0" y1="0" x2="1" y2="1">
<stop offset="0"    stop-color="yellow" />
<stop offset="0.25" stop-color="red" />
<stop offset="0.75" stop-color="blue" />
<stop offset="1"    stop-color="limegreen" />
</linearGradient>
<linearGradient id="diagonal1" x1="1" y1="1" x2="0" y2="0">
<stop offset="0"    stop-color="yellow" />
<stop offset="0.25" stop-color="red" />
<stop offset="0.75" stop-color="blue" />
<stop offset="1"    stop-color="limegreen" />
</linearGradient>
<linearGradient id="diagonal2" x1="0" y1="1" x2="1" y2="0">
<stop offset="0"    stop-color="yellow" />
<stop offset="0.25" stop-color="red" />
<stop offset="0.75" stop-color="blue" />
<stop offset="1"    stop-color="limegreen" />
</linearGradient>
<linearGradient id="diagonal3" x1="1" y1="0" x2="0" y2="1">
<stop offset="0"    stop-color="yellow" />
<stop offset="0.25" stop-color="red" />
<stop offset="0.75" stop-color="blue" />
<stop offset="1"    stop-color="limegreen" />
</linearGradient>
</defs>

<rect fill="url(#horizontal)"  x="10"  y="10"  width="200" height="100" />
<rect fill="url(#horizontal1)" x="220" y="10"  width="200" height="100" />
<rect fill="url(#vertical)"    x="430" y="10"  width="200" height="100" />
<rect fill="url(#vertical1)"   x="640" y="10"  width="200" height="100" />
<rect fill="url(#diagonal)"    x="10"  y="120" width="200" height="100" />
<rect fill="url(#diagonal1)"   x="220" y="120" width="200" height="100" />
<rect fill="url(#diagonal2)"   x="430" y="120" width="200" height="100" />
<rect fill="url(#diagonal3)"   x="640" y="120" width="200" height="100" />

<rect fill="url(#horizontal)"  x="10"  y="230" width="100" height="200" />
<rect fill="url(#horizontal1)" x="120" y="230" width="100" height="200" />
<rect fill="url(#vertical)"    x="230" y="230" width="100" height="200" />
<rect fill="url(#vertical1)"   x="340" y="230" width="100" height="200" />
<rect fill="url(#diagonal)"    x="450" y="230" width="100" height="200" />
<rect fill="url(#diagonal1)"   x="560" y="230" width="100" height="200" />
<rect fill="url(#diagonal2)"   x="670" y="230" width="100" height="200" />
<rect fill="url(#diagonal3)"   x="780" y="230" width="100" height="200" />

<rect fill="url(#horizontal)"  x="10"  y="440" width="200" height="200" />
<rect fill="url(#horizontal1)" x="220" y="440" width="200" height="200" />
<rect fill="url(#vertical)"    x="430" y="440" width="200" height="200" />
<rect fill="url(#vertical1)"   x="640" y="440" width="200" height="200" />

<rect fill="url(#diagonal)"    x="10"  y="650" width="200" height="200" />
<rect fill="url(#diagonal1)"   x="220" y="650" width="200" height="200" />
<rect fill="url(#diagonal2)"   x="430" y="650" width="200" height="200" />
<rect fill="url(#diagonal3)"   x="640" y="650" width="200" height="200" />

</svg>
```

**(OK)**
```svg
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" width="700" height="200" version="1.1">
<defs>
<linearGradient id="gradient1" y2="100%">
<stop offset="0" stop-opacity="0" />
<stop offset="1" stop-opacity="1" />
</linearGradient>
</defs>
<rect fill="url(#gradient1)" width="699" height="200" />
</svg>
```
**(NG)**
```svg
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" width="700" height="200" version="1.1">
<defs>
<linearGradient id="gradient1">
<stop offset="0" stop-opacity="0" />
<stop offset="1" stop-opacity="1" />
</linearGradient>
</defs>
<rect fill="url(#gradient1)" width="699" height="200" />
</svg>
```
```svg
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="700" version="1.1">
<defs>
<linearGradient id="gradient1" x2="0%" y2="100%">
<stop offset="0" stop-opacity="0" />
<stop offset="1" stop-opacity="1" />
</linearGradient>
</defs>
<rect fill="url(#gradient1)" width="200" height="699" />
</svg>
```

**simple**
```svg
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" width="699" height="200" version="1.1">
<defs>
<linearGradient id="gradient1">
<stop               stop-opacity="0" />
<stop offset="0.15" stop-opacity="0.3" />
<stop offset="0.85" stop-opacity="0.3" />
<stop offset="1"    stop-opacity="0" />
</linearGradient>
</defs>
<rect fill="url(#gradient1)" width="699" height="200" />
</svg>
```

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