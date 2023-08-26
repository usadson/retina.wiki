## Table of Contents
1. [Legend](#legend)
2. [Font Formats](#font-formats)
3. [Image Formats - Bitmap](#image-formats---bitmap)
4. [Image Formats - Vector](#image-formats---vector)
5. [References](#references)


## Legend
Fully supported: ✔️ \
Partial support: ⚠️ \
Broken: ⛑️ \
Not supported: ❌ \
Won't be implemented in the near future: ⛔ \
Legal connotations: ⚖️ \

## Font Formats
| Name          | Supported | Notes 
|---------------|-----------|-------
| Collection    | ❌        |
| CFF           | ⛔        |
| OpenType      | ✔️        |
| SFNT          | ⛔        |
| SVG           | ❌        | 
| TrueType      | ✔️        |
| WOFF          | ✔️        | 
| WOFF2         | ✔️        | 


## Image Formats - Bitmap
| Name      | Still Support | Animation Support   | Provider      | Notes 
|-----------|---------------|---------------------|---------------|-------
| AVIF      | ✔️            | ❌                  | [image-rs]    |
| APNG      | ✔️            | ❌                  | [image-rs]    | Not animated, and treated like regular PNG
| BMP       | ✔️            |                     | [image-rs]    |
| DDS       | ✔️            |                     | [image-rs]    |
| Exif      | ⛔            |                     |               | Doesn't seem needed, might be fun
| FARBFELD  | ✔️            |                     | [image-rs]    |
| GIF       | ✔️            | ✔️                  | [image-rs]    |
| HDR       | ✔️            |                     | [image-rs]    |
| ICO       | ✔️            |                     | [image-rs]    | Favicons aren't supported
| HEIC      | ⛔ ⚖️         |                     |               | Can't be implemented due to non-free licensing by MPEG LA. AVIF and JPEG XL are alternatives for this format.
| JPEG      | ✔️            |                     | [image-rs]    |
| JPEG 2000 | ❌            |                     |               | Not supported
| JPEG XL   | ❌            |                     |               | Not supported yet
| JPEG XR   | ❌            |                     |               | Not supported
| JPEG XT   | ❌            |                     |               | Not supported
| JPEG XS   | ❌            |                     |               | Not supported
| OpenEXR   | ✔️            |                     | [image-rs]    |
| PNG       | ✔️            |                     | [image-rs]    | See APNG
| PNM       | ✔️            |                     | [image-rs]    |
| QOI       | ✔️            |                     | [image-rs]    |
| TGA       | ✔️            |                     | [image-rs]    |
| TIFF      | ✔️            |                     | [image-rs]    |
| WebP      | ✔️            | ❌                  | [image-rs]    | Can be animated, but only the first frame will be displayed



## Image Formats - Vector
| Name      | Supported | Provider      | Notes 
|-----------|-----------|---------------|-------
| SVG       | ❌        |               | Not supported yet
| TinyVG    | ❌        |               | Not supported yet


## References
* [image-rs]


[image-rs]: https://github.com/image-rs/image
