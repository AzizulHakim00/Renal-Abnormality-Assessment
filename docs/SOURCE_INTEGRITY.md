# Source integrity

The public source deposit preserves the uploaded original V4.1 notebook byte-for-byte and the supplementary notebook's 51 code cells in their original order. The supplementary notebook is reserialized with cleared outputs, execution counts and metadata; minimal Python kernel metadata is supplied.

| Item | Verified digest |
| --- | --- |
| V4.1 original notebook SHA-256 | `6e4c9a86a79b4e8f1eaceabea5ced32cbbd34bde4c60132fd6b5eb458d0ff683` |
| V4.1 concatenated cell source SHA-256 | `7b58a84f77261ab8d6686a41907d4dc7a8946e8c58abc6ce66ff6c111ce9d4a0` |
| Supplementary concatenated cell sources SHA-256 | `3f122c3a5ee143fa17aa368462797379dced66cf1d0eaf330fbe340bed655f3b` |
| V4.1 Git blob SHA-1 | `5c3912b603f923d81f0e35ec5d13edfbddcc093d` |
| Output-cleared supplementary Git blob SHA-1 | `bc3298a324fa67984e7f50a830847db574e9b222` |
| Full V4.1 scientific configuration SHA-256 | `fb6e95109ec05785812c27f36f4b7a2f4cbf71e420a40227fba3b2b5e5a822bd` |

The two Git blob identities were matched to GitHub's file listings after upload. The full configuration hash was recomputed from the original notebook's configuration code. All uploaded notebook code cells parsed successfully as Python; this is a static syntax check, not a runtime, data integrity, leakage or model-training certification.

To verify the concatenated cell source digests:

```python
import hashlib
import json
from pathlib import Path

for path in sorted(Path("notebooks").glob("*.ipynb")):
    notebook = json.loads(path.read_text(encoding="utf-8"))
    source = "".join("".join(cell["source"]) for cell in notebook["cells"])
    print(path.name, hashlib.sha256(source.encode("utf-8")).hexdigest())
```
