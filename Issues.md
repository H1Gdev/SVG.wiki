[current](https://github.com/vvvv/SVG/pull/471#pullrequestreview-242359019)

## input.svg
```svg
<?xml version="1.0" encoding="utf-8"?>
<svg version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" xml:space="preserve" width="100" height="80">
<text fill="blue"  font-size="12" font-family="Verdana"                      x="10" y="20"> SVG  is  XML. </text>
<text fill="red"   font-size="12" font-family="Verdana" xml:space="default"  x="10" y="40"> SVG  is  XML. </text>
<text fill="green" font-size="12" font-family="Verdana" xml:space="preserve" x="10" y="60"> SVG  is  XML. </text>
</svg>
```
## output.svg
```svg
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
<svg x="0" y="0" width="100" height="80" preserveAspectRatio="xMidYMid" font-size="0" xml:space="preserve" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xml="http://www.w3.org/XML/1998/namespace" version="1.1">
  <text xml:space="preserve" x="10" y="20" font-family="Verdana" font-size="12" style="fill:blue;"> SVG  is  XML. </text>
  <text xml:space="default" x="10" y="40" font-family="Verdana" font-size="12" style="fill:red;"> SVG  is  XML. </text>
  <text xml:space="preserve" x="10" y="60" font-family="Verdana" font-size="12" style="fill:green;"> SVG  is  XML. </text>
</svg>
```

ommit `<svg>` xml:space.
```svg
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
<svg x="0" y="0" width="100" height="80" preserveAspectRatio="xMidYMid" font-size="0" xml:space="default" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xml="http://www.w3.org/XML/1998/namespace" version="1.1">
  <text xml:space="default" x="10" y="20" font-family="Verdana" font-size="12" style="fill:blue;"> SVG  is  XML. </text>
  <text xml:space="default" x="10" y="40" font-family="Verdana" font-size="12" style="fill:red;"> SVG  is  XML. </text>
  <text xml:space="preserve" x="10" y="60" font-family="Verdana" font-size="12" style="fill:green;"> SVG  is  XML. </text>
</svg>
```


default value
```
<svg> -> default
other -> inherit
```