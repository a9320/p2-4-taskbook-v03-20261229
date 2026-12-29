# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，12689 字节，SHA-256 `36b986ddd3a75d5e362389ce643f679d490b48c08b226e91f4afeab59ec9f61b`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 16920 个字符的 base64 串；`base64.b64decode(...)` 后应为 12689 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `5ba89682c96dbeb9cf3b733c6c8f191ac861e4adc5b8930634749ccfe24008bf` | 6000 | `cf1118ada1ddc3f8c30f5f1974d9bf0e69de24501f301ccbf767cb8015cb0ec7` |
| `part02.txt` | 8000 | `8e3e75a8ae1324166e327e96933d979bc06c661b5d53245ca10de4df6c4d29cf` | 6000 | `615c3af9b9fb127d732660c41fd05f32c8853bc3c929615048356fc90eaf4c75` |
| `part03.txt` | 920 | `a12e99e967eff5fc08a7150c436d0fc66d78c0d39a8df7fb9d893e8f2a668962` | 689 | `e5aee8f11bbf873415568b9237ea802fd1985f22a2a2445246d1c9cf08dbdbcf` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "5ba89682c96dbeb9cf3b733c6c8f191ac861e4adc5b8930634749ccfe24008bf", "decoded_bytes": 6000, "decoded_sha256": "cf1118ada1ddc3f8c30f5f1974d9bf0e69de24501f301ccbf767cb8015cb0ec7"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "8e3e75a8ae1324166e327e96933d979bc06c661b5d53245ca10de4df6c4d29cf", "decoded_bytes": 6000, "decoded_sha256": "615c3af9b9fb127d732660c41fd05f32c8853bc3c929615048356fc90eaf4c75"}, {"part": "part03.txt", "chars": 920, "text_sha256": "a12e99e967eff5fc08a7150c436d0fc66d78c0d39a8df7fb9d893e8f2a668962", "decoded_bytes": 689, "decoded_sha256": "e5aee8f11bbf873415568b9237ea802fd1985f22a2a2445246d1c9cf08dbdbcf"}]
```

