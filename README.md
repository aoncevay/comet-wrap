# comet-wrap

Mirror of the COMET model `wmt22-comet-da`, with the `xlm-roberta-large` tokenizer and config.

## Rebuild the checkpoint first

GitHub does not accept files over 100 MB, so the zipped checkpoint is stored as pieces in `checkpoints/model.ckpt.zip/`. No Git LFS is needed. After cloning, run (needs `unzip`):

```bash
sh rebuild.sh
```

It joins the pieces, unzips `checkpoints/model.ckpt` (2,323,649,073 bytes), and checks both files against `SHA256SUMS`.
