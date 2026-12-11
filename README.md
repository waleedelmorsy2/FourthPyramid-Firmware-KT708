# FourthPyramid KT708 firmware

Verified firmware files for this module. Every file below was checked with SHA-256
against the pin embedded in the vendor tool for this module before inclusion.

## Files

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `BASEM-kernel.bin` | 4194304 | `b9294af641de109c85bbf8aaa38dae7408491ec0b5cbdf71b3f899092c35615d` |
| `BASEM-legacy-kernel.bin` | 4194304 | `b9294af641de109c85bbf8aaa38dae7408491ec0b5cbdf71b3f899092c35615d` |
| `BASEM-with-settings.ubi` | 9043968 | `fb3488d8a3f735a8f4b3416ea345a1aaca7befc2609d4d7a70e4ab3d0eca9182` |
| `HORUS-kernel.bin` | 4194304 | `ffacbf97e86c23b21033dd577af5263189892085a6225150d9e7306435693388` |
| `ABU-kernel.bin` | 4194304 | `fc53b86874434ba08803f41923d462baae7fca84d3feede1da559706a39dcf54` |
| `ABU-with-settings.ubi` | 9699328 | `866a3435b6cc647f097ddbd8fa7c4eb37a27c8d36ebcd9f016d449b8cc6d76a4` |
| `ELM-kernel.bin` | 4194304 | `a7135cc3d74692be5a71ed61d3d54917fb4ae76b9049caba027b73d80227a23e` |
| `ELM-with-settings.ubi` | 7733248 | `b67af791bcc70548302919af64822ba48def31a7a65784261ebaf25f50ae1d4e` |
| `BREED-KT708-UNIFIED.bin` | 524288 | `67472b65cde38743659efae1b38c515c7fa32c61384aa8b282c12dc061a5e47b` |
| `ABORAGHDA-kernel.bin` | 4194304 | `df18165025fec9b212a3408871fd992d48f9eff904f7941f52d8608390e27d0b` |
| `ABORAGHDA-with-settings.ubi` | 6815744 | `184068cd90e8c7a7319ceec7e0aa46669663d3cb547578c93e1d6c4fe167aa5f` |

## Provenance & notes

Source: secure transport, revision server-only-20261102, assets 708-<id>, UA FourthPyramid-KT708-Secure/1.
Pins: payload-manifest.json, EXCEPT BASEM files where the operative lg7200_writer.FILES pins
(used by offline_package708/conversion_engine in KT708.exe) differ from the manifest:
  BASEM-kernel.bin / BASEM-legacy-kernel.bin  b9294af641de109c85bbf8aaa38dae7408491ec0b5cbdf71b3f899092c35615d
  BASEM-with-settings.ubi                     fb3488d8a3f735a8f4b3416ea345a1aaca7befc2609d4d7a70e4ab3d0eca9182
Files here match the lg7200_writer.FILES pins (verified).

MISSING (not included): HORUS-with-settings.ubi pinned build
(10354688 bytes, SHA256 948e89373d4fda4df74581e4239e901b79f1774c2e016acd7a7a773e033f0314)
is no longer served by either server transport (secure serves a 9699328-byte build
2bcfb7e30d6d8623dbe007e6a244041c6e5c2a2091ae690c5e173b0870128a76; plain serves 48d6ce0d...).
See Modules/kt708/firmware/server-current/README.txt in the working copy.

Manifest/pins reference: `payload-manifest.json` in this folder.

Total size: 58982400 bytes. Largest file: 9699328 bytes.
Verify with: `sha256sum -c SHA256SUMS.txt`
