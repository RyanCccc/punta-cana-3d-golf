# Surface PBR Texture Sources & Licenses

All bundled `.webp` PBR textures in `web/public/textures/` were sourced from verified public-domain (CC0) / permissive MIT upstream repositories, downsampled via Lanczos3, and WebP-encoded (`789.9 KB` total across 10 maps) for fast offline PWA precaching.

| Surface | Output Files | Resolution | Upstream Asset ID | Source URL | License |
| --- | --- | --- | --- | --- | --- |
| **Fairway** (short manicured turf) | `fairway-albedo.webp` (140.7 KB)<br>`fairway-normal.webp` (71.6 KB, OpenGL)<br>`fairway-roughness.webp` (66.2 KB) | 768×768 (albedo)<br>512×512 (normal, roughness) | ambientCG `Grass005` (`Grass005_1K-PNG`) | https://ambientcg.com/a/Grass005<br>https://ambientcg.com/get?file=Grass005_1K-PNG.zip | CC0 1.0 Universal (Public Domain) |
| **Rough** (coarse wild grass) | `rough-albedo.webp` (173.1 KB)<br>`rough-normal.webp` (104.3 KB, OpenGL)<br>`rough-roughness.webp` (67.2 KB) | 768×768 (albedo)<br>512×512 (normal, roughness) | ambientCG `Grass004` (`Grass004_1K-PNG`) | https://ambientcg.com/a/Grass004<br>https://ambientcg.com/get?file=Grass004_1K-PNG.zip | CC0 1.0 Universal (Public Domain) |
| **Sand** (fine bunker sand) | `sand-albedo.webp` (5.7 KB)<br>`sand-normal.webp` (20.5 KB, OpenGL)<br>`sand-roughness.webp` (12.0 KB) | 512×512 (albedo, normal, roughness) | ambientCG `Ground093C` (`Ground093C_1K-PNG`) | https://ambientcg.com/a/Ground093C<br>https://ambientcg.com/get?file=Ground093C_1K-PNG.zip | CC0 1.0 Universal (Public Domain) |
| **Water** (seamless tileable ripple normal) | `water-normal.webp` (128.6 KB) | 1024×1024 | Three.js `examples/textures/waternormals.jpg` | https://github.com/mrdoob/three.js/blob/dev/examples/textures/waternormals.jpg | MIT License (Three.js authors) |

## Color Space & Wrapping Conventions
- `*-albedo.webp`: `THREE.SRGBColorSpace`, `THREE.RepeatWrapping`, mipmaps + trilinear filtering (`LinearMipmapLinearFilter`).
- `*-normal.webp` & `*-roughness.webp`: `THREE.NoColorSpace` (linear data), `THREE.RepeatWrapping`, mipmaps + trilinear filtering (`LinearMipmapLinearFilter`). All normal maps use OpenGL `+Y`-up tangent-space convention (`NormalGL`).
