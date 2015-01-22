Parent page: [[CoreGraphics]]

* UIImage is CGImage wrapper, CGImage is bitmap data array wrapper. To display the image you need to put the bitmap data into [[Cairo Surface]] which needs to be transformed into a window context surface to be displayed on screen.
* libpng is zlib wrapper. CGDataProvider is FILE wrapper.

##External links
* [CGImageCreate](https://developer.apple.com/library/mac/#documentation/graphicsimaging/Reference/CGImage/Reference/reference.html#//apple_ref/doc/c_ref/CGImageCreate)
* [Bitmap Image Information](https://developer.apple.com/library/mac/#documentation/graphicsimaging/conceptual/drawingwithquartz2d/dq_images/dq_images.html#//apple_ref/doc/uid/TP30001066-CH212-BBCJBICF)
* [Data Management in Quartz 2D](https://developer.apple.com/library/mac/#documentation/graphicsimaging/conceptual/drawingwithquartz2d/dq_data_mgr/dq_data_mgr.html#//apple_ref/doc/uid/TP30001066-CH216-TPXREF101)
* [libpng](http://www.libpng.org/pub/png/libpng.html)
* [libpng-manual.txt](http://www.libpng.org/pub/png/libpng-manual.txt)
* [libpng-1.4.0-manual.pdf](http://www.libpng.org/pub/png/libpng-1.4.0-manual.pdf)
* [libpng example.c](http://cr.yp.to/2004-494/libpng/libpng-1.2.5/example.c)
* [lodepng](http://lodev.org/lodepng/)

