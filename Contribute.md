iSparta now use [nw.js](https://nwjs.io/) to build. This can be run across Windows, macOS and Linux. Because it's a Web based technology, if you want to contribute, you should have an basic knowledge about JavaScript, HTML, CSS and some Node.js practice is better.

iSparta project architecture is here:

```
- src // source folder
	- app // nw.js entry
		- assets
			- js
				- libs // static js library
				main.js // application entry
				index.js // load after locale rendered
				locale.js // locale render and process
				iSparta.js // global tools and object
				iSparta.apng.js // png to apng converter
				iSparta.apng2webp.js // apng to webp converter
				iSparta.pngloss.js // png lossy compression
				iSparta.webp.js // image to webp converter
			- css
			- fonts
		- libs // binary cli dependence
		- locales // locale folder
		- views // doT template view
- script // some build script
- icon // icons
- screenshot // screenshot
```