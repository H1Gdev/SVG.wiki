```svg
<?xml version="1.0" encoding="utf-8"?>
<svg version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="800" height="880">

<!-- none == default -->
<text fill="blue"  font-size="20" font-family="Verdana"                      x="150" y="40"> SVG is XML . </text>
<text fill="blue"  font-size="20" font-family="Verdana"                      x="150" y="80">  SVG  is  XML  .  </text>
<text fill="blue"  font-size="20" font-family="Verdana"                      x="150" y="120">
SVG
is
XML
.
</text>
<text fill="blue"  font-size="20" font-family="Verdana"                      x="150" y="160">

SVG

is

XML

.

</text>
<text fill="blue"  font-size="20" font-family="Verdana"                      x="150" y="200">	SVG	is	XML	.	</text>
<text fill="blue"  font-size="20" font-family="Verdana"                      x="150" y="240">		SVG		is		XML		.		</text>
<text fill="blue"  font-size="20" font-family="Verdana"                      x="150" y="280">
 SVG
	is
 XML
	.
 </text>

<!-- default -->
<text fill="red"   font-size="20" font-family="Verdana"                      x="150" y="320"> SVG is XML . </text>
<text fill="red"   font-size="20" font-family="Verdana" xml:space="default"  x="150" y="360">  SVG  is  XML  .  </text>
<text fill="red"   font-size="20" font-family="Verdana" xml:space="default"  x="150" y="400">
SVG
is
XML
.
</text>
<text fill="red"   font-size="20" font-family="Verdana"                      x="150" y="440">

SVG

is

XML

.

</text>
<text fill="red"   font-size="20" font-family="Verdana" xml:space="default"  x="150" y="480">	SVG	is	XML	.	</text>
<text fill="red"   font-size="20" font-family="Verdana"                      x="150" y="520">		SVG		is		XML		.		</text>
<text fill="red"   font-size="20" font-family="Verdana"                      x="150" y="560">
 SVG
	is
 XML
	.
 </text>


<!-- preserve -->
<text fill="green" font-size="20" font-family="Verdana"                      x="150" y="600"> SVG is XML . </text>
<text fill="green" font-size="20" font-family="Verdana" xml:space="preserve" x="150" y="640">  SVG  is  XML  .  </text>
<text fill="green" font-size="20" font-family="Verdana" xml:space="preserve" x="150" y="680">
SVG
is
XML
.
</text>
<text fill="green" font-size="20" font-family="Verdana"                      x="150" y="720">

SVG

is

XML

.

</text>
<text fill="green" font-size="20" font-family="Verdana" xml:space="preserve" x="150" y="760">	SVG	is	XML	.	</text>
<text fill="green" font-size="20" font-family="Verdana"                      x="150" y="800">		SVG		is		XML		.		</text>
<text fill="green" font-size="20" font-family="Verdana"                      x="150" y="840">
 SVG
	is
 XML
	.
 </text>


<line x1="150" y1="0" x2="150" y2="880" stroke="black" stroke-width="1" />
</svg>
```
```
				[Viewer]		[Edge]		[Firefox]		[Chorme]
none		1 space		 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .
		2 spaces	 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .
		1 LF		SVGisXML.		SVG is XML .	SVG is XML .		SVG is XML .
		2 LFs		SVGisXML.		SVG is XML .	SVG is XML .		SVG is XML .
		1 tab		 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .
		2 tabs		 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .
		hybrid		 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .
default		1 space		 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .
		2 spaces	 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .
		1 LF		SVGisXML.		SVG is XML .	SVG is XML .		SVG is XML .
		2 LFs		SVGisXML.		SVG is XML .	SVG is XML .		SVG is XML .
		1 tab		 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .
		2 tabs		 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .
		hybrid		 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .

preserve	1 space		 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .
		2 spaces	  SVG  is  XML  .	SVG is XML .	  SVG  is  XML  .	  SVG  is  XML  .  
		1 LF		 SVG is XML .		SVG is XML .	 SVG is XML .		 SVG is XML .
		2 LFs		SVGisXML.		SVG is XML .	SVG is XML .		SVG is XML .
		1 tab		 SVG is XML .		SVG is XML .	 SVG is XML .		 SVG is XML .
		2 tabs		 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .
		hybrid		 SVG is XML .		SVG is XML .	SVG is XML .		SVG is XML .
```
