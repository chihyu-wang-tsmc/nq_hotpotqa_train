# nq_hotpotqa_train（NQ＋HotpotQA）

Hugging Face 資料集 [PeterJinGo/nq_hotpotqa_train](https://huggingface.co/datasets/PeterJinGo/nq_hotpotqa_train) 的完整複本。整份 426.0 MB，一個 repo 放得下，沒有分 part。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 需要搜尋的問答（Search-R1） |
| 訓練步驟 | 文字 RL |
| 規模 | 訓練 169,615 題 |
| 用到的訓練框架 | verl 的前處理腳本 |
| 授權 | 頁面沒標示 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `nq_hotpotqa_train/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[PeterJinGo/nq_hotpotqa_train](https://huggingface.co/datasets/PeterJinGo/nq_hotpotqa_train)，revision `b7d80abfee334a7a91cb377544f09180d58b34f6`，2026-12-18 下載，收錄 2 個檔案、426,034,228 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`nq_hotpotqa_train/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `test.parquet` | 70,370,337 | nq_hotpotqa_train |
| `train.parquet` | 355,663,891 | nq_hotpotqa_train |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。另外有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 還原

下載後合併分割檔：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/nq_hotpotqa_train.git
cd nq_hotpotqa_train
for p in $(find nq_hotpotqa_train -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `nq_hotpotqa_train/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./nq_hotpotqa_train")` 讀，或直接讀裡面的檔案。
