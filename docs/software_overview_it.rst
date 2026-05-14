OrcaSong: scopo del software e guida rapida d'uso
================================================

1) Scopo del software
---------------------

**OrcaSong** è un tool Python di preprocessing per i dati del rivelatore di neutrini **KM3NeT**.
Il suo obiettivo è trasformare dati grezzi/simulati (principalmente in formato HDF5) in rappresentazioni utili per workflow di Deep Learning.

In pratica, OrcaSong supporta due macro-modalità:

- produzione di input tipo **immagine/istogramma** per reti convoluzionali;
- produzione di input strutturati per workflow alternativi (es. hit-level / dataset tabellari) tramite pipeline configurabile.

Il tool è pensato per essere usato da riga di comando (``orcasong ...``) e si appoggia a dipendenze scientifiche come ``numpy``, ``h5py``, ``matplotlib``, ``km3pipe``.

2) Istruzioni base per usarlo
-----------------------------

Prerequisiti
^^^^^^^^^^^^

- Python 3.x
- pip
- (consigliato) ambiente virtuale

Installazione rapida
^^^^^^^^^^^^^^^^^^^^

::

   python -m venv .venv
   source .venv/bin/activate
   python -m pip install -U pip
   pip install -e .

In alternativa installazione utente:

::

   pip install orcasong

Verifica installazione
^^^^^^^^^^^^^^^^^^^^^^

::

   orcasong --help
   orcasong version

Comandi principali
^^^^^^^^^^^^^^^^^^

- ``orcasong run ...`` (esecuzione pipeline da configurazione TOML)
- ``orcasong concatenate ...`` (concatena più file ``.h5``)
- ``orcasong h5shuffle ...`` / ``orcasong h5shuffle2 ...`` (shuffle dataset HDF5)
- ``orcasong plot_binstats ...`` (plot statistiche dei bin)
- ``orcasong make_dsplit ...`` (utility split dataset)

Nota: i dettagli dei parametri sono disponibili con ``orcasong <comando> --help``.

Esecuzione test
^^^^^^^^^^^^^^^

::

   make test
   make test-cov

3) Struttura sorgenti e relazioni (schema)
-------------------------------------------

Di seguito uno schema sintetico delle relazioni principali tra i file:

::

   orcasong/parser.py
     ├─ orcasong/from_toml.py              entrypoint "run" da file TOML
     ├─ orcasong/tools/concatenate.py      comando concatenate
     ├─ orcasong/tools/postproc.py         comando h5shuffle
     ├─ orcasong/tools/shuffle2.py         comando h5shuffle2
     ├─ orcasong/plotting/plot_binstats.py comando plot_binstats
     └─ orcasong/tools/make_data_split.py  comando make_dsplit

   orcasong/from_toml.py
     └─ orcasong/core.py                   logica centrale di preprocessing
          ├─ orcasong/modules.py           moduli/trasformazioni
          ├─ orcasong/extractors.py        estrazione feature/variabili
          └─ orcasong/bin_edges.py         gestione binning

Componenti di supporto:

- ``tests/``: suite di test unitari/integrazione;
- ``examples/``: file TOML di esempio;
- ``docs/``: documentazione Sphinx;
- ``requirements.txt``, ``setup.py``: packaging e dipendenze;
- ``Dockerfile``, ``Singularity``, ``.gitlab-ci.yml``: infrastruttura esecuzione/CI.

4) Flusso operativo minimo consigliato
--------------------------------------

1. Preparare ambiente virtuale e installare dipendenze.
2. Validare CLI (``orcasong --help``).
3. Eseguire un test rapido con configurazione in ``examples/``.
4. Eseguire ``make test`` prima di modifiche o release.
5. Usare strumenti ``concatenate``/``h5shuffle2`` per preparazione dataset su file reali.
