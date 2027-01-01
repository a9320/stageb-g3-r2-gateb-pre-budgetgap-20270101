# CHUNKS_MANIFEST · givegpt.rar · base64 分块（5 块）

**目标文件**：`givegpt.rar`，24070 字节，SHA-256 `f3edbb45751d1ce69094c55159fe81fc3f3c3e43d07786c338642d3ad07c830d`。
**拼法**：按 part01 → part05 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 32096 个字符的 base64 串；`base64.b64decode(...)` 后应为 24070 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `7c0b8584f6cecc50c219c3d809e0e5532d3804c2666ea2cf6a7cf5e769ca67d5` | 6000 | `5da8b946c68a0dcb12b1858da5db037f6e1718c8feac6ae846112546891f05a1` |
| `part02.txt` | 8000 | `4788a0b27ea56c9e037c745716eec934931a0d4e1239c36488c12066929a7cb3` | 6000 | `8c4dba71931d08e1bdffceff9ce19551e6d2800773ab76c162293dfa29860557` |
| `part03.txt` | 8000 | `d6d67ccd6bbccc0b762417afa7773a0aae2c0527e8552f8e7b2f0364fc2b2946` | 6000 | `f2db79e397096501de0718a4d1afcaae15697d8c05661257ae63a69765beef56` |
| `part04.txt` | 8000 | `6858f07f28fa595b1fa1f8e7942bfae02693a1eeb86175f098ce253f2e4eee8c` | 6000 | `3576c084c476b130804da4a2a760b2817d51455ddbdc02b0d12c14216d9de2a5` |
| `part05.txt` | 96 | `88e0ded2e5c70c1e2a7bee5e7a3dc4162e5479b5f0fa41f4007d3f6832dbc105` | 70 | `1d16db80c46a44a56a5c1839dd6ba42b6610572cf96597b9484fec6e3b4d68c4` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "7c0b8584f6cecc50c219c3d809e0e5532d3804c2666ea2cf6a7cf5e769ca67d5", "decoded_bytes": 6000, "decoded_sha256": "5da8b946c68a0dcb12b1858da5db037f6e1718c8feac6ae846112546891f05a1"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "4788a0b27ea56c9e037c745716eec934931a0d4e1239c36488c12066929a7cb3", "decoded_bytes": 6000, "decoded_sha256": "8c4dba71931d08e1bdffceff9ce19551e6d2800773ab76c162293dfa29860557"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "d6d67ccd6bbccc0b762417afa7773a0aae2c0527e8552f8e7b2f0364fc2b2946", "decoded_bytes": 6000, "decoded_sha256": "f2db79e397096501de0718a4d1afcaae15697d8c05661257ae63a69765beef56"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "6858f07f28fa595b1fa1f8e7942bfae02693a1eeb86175f098ce253f2e4eee8c", "decoded_bytes": 6000, "decoded_sha256": "3576c084c476b130804da4a2a760b2817d51455ddbdc02b0d12c14216d9de2a5"}, {"part": "part05.txt", "chars": 96, "text_sha256": "88e0ded2e5c70c1e2a7bee5e7a3dc4162e5479b5f0fa41f4007d3f6832dbc105", "decoded_bytes": 70, "decoded_sha256": "1d16db80c46a44a56a5c1839dd6ba42b6610572cf96597b9484fec6e3b4d68c4"}]
```

