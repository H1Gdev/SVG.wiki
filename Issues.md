https://github.com/vvvv/SVG/issues/114
```svg
  <path style="fill:url(#linearGradient18591);fill-opacity:1;stroke:#080602;stroke-width:2.82569265;marker-start:none;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:0.51851849" id="path17813" d="M 545.46429,351.50916 A 45.607384,42.414864 0 1 1 454.24952,351.50916 A 45.607384,42.414864 0 1 1 545.46429,351.50916 z" transform="matrix(0.003,-0.891,0.951,0.003,83.669,798.009)" />
```

`url(#linearGradient18591)` is not exists.

* `IsInheritValue` remove `value == null ||`.
* `SvgPaintServerFactory` return `SvgPaintServer.None`.

```svg
<?xml version="1.0" encoding="utf-8"?>
<svg version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" xml:space="default" width="400" height="560" fill="lightgray">
<defs>
<linearGradient id="mycolor">
<stop stop-color="red"/>
</linearGradient>
</defs>

<rect x="10"  y="10"  width="60" height="60" fill="none" /><!-- none -->
<rect x="10"  y="90"  width="60" height="60" fill="currentColor" /><!-- currentColor -->
<rect x="10"  y="170" width="60" height="60" fill="blue" /><!-- color -->
<rect x="10"  y="250" width="60" height="60" fill="url(#mycolor)" /><!-- funciri -->
<rect x="10"  y="330" width="60" height="60" fill="inherit" /><!-- inherit -->

<rect x="90"  y="10"  width="60" height="60" fill="NONE" /><!-- none -->
<rect x="90"  y="90"  width="60" height="60" fill="CURRENTCOLOR" /><!-- currentColor -->
<rect x="90"  y="170" width="60" height="60" fill="BLUE" /><!-- color -->
<rect x="90"  y="250" width="60" height="60" fill="URL(#mycolor)" /><!-- funciri -->
<rect x="90"  y="330" width="60" height="60" fill="INHERIT" /><!-- inherit -->

<rect x="170" y="10"  width="60" height="60" fill="url(#mycolor) none" /><!-- none -->
<rect x="170" y="90"  width="60" height="60" fill="url(#mycolor) currentColor" /><!-- currentColor -->
<rect x="170" y="170" width="60" height="60" fill="url(#mycolor) blue" /><!-- color -->

<rect x="250" y="10"  width="60" height="60" fill="url(#nothing) none" /><!-- none -->
<rect x="250" y="90"  width="60" height="60" fill="url(#nothing) currentColor" /><!-- currentColor -->
<rect x="250" y="170" width="60" height="60" fill="url(#nothing) blue" /><!-- color -->

<rect x="330" y="10"  width="60" height="60" fill="url(#nothing)" /><!-- error(none) -->
<rect x="330" y="90"  width="60" height="60" fill="url(#nothing) inherit" /><!-- inherit -->
<rect x="330" y="170" width="60" height="60" fill="url(#nothing) url(#mycolor)" /><!-- inherit -->
<rect x="330" y="250" width="60" height="60" fill="url(#nothing) url(#mycolor) green" /><!-- inherit -->
<rect x="330" y="330" width="60" height="60" fill="" /><!-- inherit -->
</svg>
```

https://www.w3.org/TR/SVG11/painting.html#SpecifyingPaint

https://github.com/vvvv/SVG/issues/252

```svg
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" width="699" height="200" version="1.1">
<defs>
<linearGradient id="gradient1">
<stop offset="0"    stop-color="#000" stop-opacity="0" />
<stop offset="0.15" stop-color="#000" stop-opacity="0.3" />
<stop offset="0.85" stop-color="#000" stop-opacity="0.3" />
<stop offset="1"    stop-color="#000" stop-opacity="0" />
</linearGradient>
</defs>
<rect fill="url(#gradient1)" width="699" height="200" />
</svg>
```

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