## Table of Contents
1. [Legend](#legend)
2. [Image Formats - Bitmap](#image-formats---bitmap)
3. [Image Formats - Vector](#image-formats---vector)
5. [References](#references)


## Legend
Fully supported: ✔️ \
Partial support: ⚠️ \
Broken: ⛑️ \
Not supported: ❌ \
Won't be implemented in the near future: ⛔ \


## Image Formats - Bitmap
| Name      | Supported | Provider      | Notes 
|-----------|-----------|---------------|-------
| AVIF      | ✔️        | [image-rs]    |
| APNG      | ❌        | [image-rs]    | Not animated, and treated like regular PNG
| BMP       | ✔️        | [image-rs]    |
| DDS       | ✔️        | [image-rs]    |
| FARBFELD  | ✔️        | [image-rs]    |
| GIF       | ✔️        | [image-rs]    |
| HDR       | ✔️        | [image-rs]    |
| ICO       | ✔️        | [image-rs]    | Favicons aren't supported
| JPEG      | ✔️        | [image-rs]    |
| JPEG XL   | ❌        | [image-rs]    | Not supported yet
| OpenEXR   | ✔️        | [image-rs]    |
| PNG       | ✔️        | [image-rs]    | See APNG
| PNM       | ✔️        | [image-rs]    |
| QOI       | ✔️        | [image-rs]    |
| TGA       | ✔️        | [image-rs]    |
| TIFF      | ✔️        | [image-rs]    |
| WebP      | ⚠️        | [image-rs]    | Can be animated, but only the first frame will be displayed



## Image Formats - Vector
| Name      | Supported | Provider      | Notes 
|-----------|-----------|---------------|-------
| SVG       | ❌        |               | Not supported yet
| TinyVG    | ❌        |               | Not supported yet


## References
* [image-rs]


[image-rs]: https://github.com/image-rs/image
