# Koha Plugin: Bibframe Manager

Bibframe Manager is a Koha plugin for managing Bibframe metadata. It converts
MARC21 bibliographic records to Bibframe, stores them in a **format-agnostic
semantic store** backed by plugin-owned database tables, and provides retrieval,
export and Elasticsearch indexing.

The canonical stored form is the **LoC BIBFRAME 3-level model**
(Work → Instance → Item). The Finnish BFFI **4-level WEMI** model
(Work → Expression → Manifestation → Item) is **derived on demand** at export /
index time and is never persisted.

## Documentation

- [Tool instructions (English)](Tool-Instructions)
- [Työkaluohjeet (suomeksi)](Tool-Instructions-FI)

## More information

- Repository: https://github.com/KohaSuomi/koha-plugin-bibframe-manager
- Installation, configuration and usage: see the repository `README.md`.
