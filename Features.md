
## Features ##

  * Create high-quality thumbnails from existing images.
  
| Large | Medium | Small | Method |
|-------|--------|-------|--------|
| ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/coobird-thumbnailator-75.png) | ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/coobird-thumbnailator-50.png) | ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/coobird-thumbnailator-32.png) | Thumbnailator |
| ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/coobird-manual-75.png) | ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/coobird-manual-50.png) | ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/coobird-manual-32.png) | Graphics.drawImage |
  
  * Option to embed a watermark (such as a logo) in the thumbnails.
  * Transparency of the watermark is adjustable from transparent (0%) to opaque (100%).
  
| 20% opacity | 50% opacity | 80% opacity | 100% opacity |
|-------------|-------------|-------------|--------------|
| ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/image-with-watermark-0.2f.jpg) | ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/image-with-watermark-0.5f.jpg) | ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/image-with-watermark-0.8f.jpg) | ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/image-with-watermark-1.0f.jpg) |
  
  * Supports rotation of thumbnail.
  
| 0 deg. rotation | 90 deg. rotation | 180 deg. rotation | 270 deg. rotation | 45 deg. rotation |
|-----------------|------------------|-------------------|-------------------|------------------|
| ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/image-rotated-0.png) | ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/image-rotated-90.png) | ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/image-rotated-180.png) | ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/image-rotated-270.png) | ![](https://raw.githubusercontent.com/wiki/coobird/thumbnailator/img/features/image-rotated-45.png) |

  * A fluent interface to simplify the process of making thumbnails programmatically.
    
    For example, the code in the previous example for rotating thumbnails was written as follows:
```
for (int i : new int[] {0, 90, 180, 270, 45}) {
    Thumbnails.of(new File("coobird.png"))
            .size(100, 100)
            .rotate(i)
            .toFile(new File("image-rotated-" + i + ".png"));
}
```

  * Multiple quality modes for thumbnail generation.
  * Preserves the aspect ratio of resulting thumbnail, if desired.
