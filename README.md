# minilm-bo

Training and evaluation notebooks for `minilm-bo`, a Tibetan sentence-embedding model: MiniLM
(`sentence-transformers/all-MiniLM-L6-v2`, 33M parameters) with a custom Tibetan tokenizer, finetuned
via knowledge distillation to reproduce a teacher model's English sentence embeddings from Tibetan
input. It maps Tibetan (and English) sentences/paragraphs to a 384-dimensional dense vector space,
usable for semantic textual similarity, semantic search, paraphrase mining, text classification, and
clustering.

- `TrainEmbeddingModel.ipynb` — trains the custom Tibetan tokenizer and distills the embedding model
  from the `sentence-transformers/all-MiniLM-L6-v2` teacher, using the
  [`billingsmoore/Aggregated-bo-en`](https://huggingface.co/datasets/billingsmoore/Aggregated-bo-en)
  parallel sentence dataset
- `ClusteringPipeline.ipynb` / `ClusteringTests.ipynb` / `test.ipynb` — use the resulting embeddings
  for unsupervised topic clustering of Tibetan text (via `easy-text-clustering` / `bocluster`)
- `ModelCard.md` — the model card for the published model
- `DDC_Uchen.ttf` — Tibetan Uchen font used for rendering cluster visualizations

The trained model is published on the Hugging Face Hub as
[billingsmoore/minilm-bo](https://huggingface.co/billingsmoore/minilm-bo), evaluated with a final
Mean Squared Error of 0.174 against the teacher embeddings.

**Status:** superseded. This model was further finetuned into a sentence-similarity model,
[khyentsevision/minilm-bo-en-sim](https://huggingface.co/khyentsevision/minilm-bo-en-sim), which is
used as an automated translation quality metric in downstream work. Prefer that model over training
directly from this repo for new work; this repo is kept for the original training/clustering
notebooks and history.
