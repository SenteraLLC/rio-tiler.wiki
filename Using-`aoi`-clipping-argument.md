To query for a tile clipped by an area of interest:

```python
import io
from rio_tiler.io import Reader

feature = {
  "type": "Polygon",
  "coordinates": ...
}

with Reader("cog.tif") as image:
    tile = image.tile(..., aoi=feature)

buf = tile.render(img_format="png")
with open("clipped.png", "wb") as output_file:
    output_file.write(buf)
```