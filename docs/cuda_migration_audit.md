# Audit migrazione CUDA 12.7 / CUDA 13

Questo repository **non contiene codice CUDA diretto** (`.cu`, invocazioni `nvcc`, binding C/C++ GPU).
OrcaSong è un preprocessore Python che dipende soprattutto da `numpy`, `h5py` e `km3pipe`.

Di conseguenza, la migrazione a CUDA 12.7/13 è principalmente una migrazione di:

1. **ambiente runtime/build** (container e CI),
2. **versioni Python e dipendenze native**,
3. **toolchain esterna** (`km3pipe`, ROOT/hdf5 stack) che può usare GPU in altri layer.

## Punti da aggiornare (priorità alta)

### 1) Base image Docker troppo vecchia
- File: `Dockerfile`
- Stato attuale: `FROM python:3.6`
- Impatto: Python 3.6 è EOL e incompatibile con stack moderni necessari in ambienti CUDA 12/13.

**Azione consigliata**
- Passare a una base moderna supportata dalle librerie target (es. Python 3.10/3.11).
- Se serve GPU nel container: usare immagini NVIDIA CUDA runtime/devel compatibili 12.7 o 13, poi installare Python e dipendenze.

### 2) Pipeline CI bloccata su Python 3.6
- File: `.gitlab-ci.yml`
- Stato attuale: job `test`, `coverage`, `pages`, `pypi` su `docker.km3net.de/base/python:3.6`.
- Impatto: non valida compatibilità con stack moderni e impedisce test realistici post-migrazione.

**Azione consigliata**
- Aggiornare tutte le immagini CI a Python moderno.
- Aggiungere matrice test (es. 3.10 e 3.11) per ridurre regressioni.
- Se previsto uso GPU: aggiungere stage opzionale con runner GPU e test smoke CUDA.

### 3) Build Singularity datata e senza target CUDA esplicito
- File: `Singularity`, `.gitlab-ci.yml`
- Stato attuale: recipe minimale da `docker.km3net.de/orcasong:latest`, CI con `singularity:3.1`.
- Impatto: difficile garantire riproducibilità e compatibilità con CUDA 12.7/13.

**Azione consigliata**
- Versionare una recipe esplicita con base CUDA dichiarata.
- Aggiornare versione Singularity/Apptainer in CI.
- Validare caricamento librerie CUDA nel container (es. `nvidia-smi`, `ldd` librerie critiche).

## Punti da verificare (priorità media)

### 4) Dipendenze Python senza pinning/version constraints
- File: `requirements.txt`, `setup.py`
- Stato attuale: dipendenze non vincolate (`numpy`, `h5py`, `km3pipe`, ...).
- Impatto: upgrade non deterministico, rischio incompatibilità ABI/ruote binarie.

**Azione consigliata**
- Introdurre vincoli min/max compatibili con Python target e toolchain CUDA.
- Fare lockfile ambiente CI/produzione.

### 5) Tooling locale legacy
- File: `Makefile`
- Stato attuale: uso `py.test`, workflow legacy.
- Impatto: non bloccante per CUDA, ma utile modernizzare durante la migrazione piattaforma.

**Azione consigliata**
- Passare a `pytest` esplicito e aggiornare strumenti lint/test.

### 6) Compatibilità transitive (`km3pipe` e stack ROOT/HDF5)
- File rilevanti: `requirements.txt`, `docs/getting_started.rst`
- Stato attuale: OrcaSong delega parte del flusso a `km3pipe` e conversione ROOT->HDF5.
- Impatto: eventuali componenti GPU/C++ vivono probabilmente qui, non in OrcaSong.

**Azione consigliata**
- Verificare support matrix di `km3pipe` e dipendenze native su CUDA 12.7/13.
- Test end-to-end con dataset reale dopo aggiornamento container.

## Gap importante

Nel repository non ci sono riferimenti diretti a CUDA, quindi i punti critici non sono nel codice applicativo OrcaSong ma nell'ecosistema di esecuzione.

Per una migrazione reale servono informazioni aggiuntive esterne a questo repo:
- quale componente della pipeline usa davvero GPU,
- framework GPU coinvolto (PyTorch/TensorFlow/cuDF/custom CUDA),
- target driver NVIDIA dei nodi di produzione.

## Piano sintetico suggerito

1. Aggiornare Python baseline (Docker + CI) e fissare dipendenze.
2. Introdurre immagine CUDA esplicita (12.7 o 13) per i job GPU.
3. Eseguire test unitari + smoke test end-to-end con file campione.
4. Congelare immagini/tag e documentare la matrix supportata (driver/CUDA/Python).


## Risposta al vincolo operativo: migrazione **senza Docker** (venv-first)

Sì: **potete aggiornare OrcaSong in un `python venv` senza creare subito il Dockerfile**.
È una strategia consigliabile per ridurre complessità iniziale.

### Sequenza consigliata (fase 1 senza container)

1. Installare Python moderno locale (consigliato 3.10 o 3.11).
2. Creare venv pulito.
3. Installare dipendenze e OrcaSong in editable mode.
4. Eseguire test (`make test`, `make test-cov`) e uno smoke test reale con file di esempio.
5. Fissare vincoli/versioni funzionanti in requirements (o constraints file).

Esempio operativo:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip setuptools wheel
make install-dev
make test
make test-cov
```

### Fase 2 (successiva): containerizzazione

Solo dopo che il flusso venv è stabile:
- aggiornare `Dockerfile` alla stessa versione Python validata,
- riallineare `.gitlab-ci.yml` alla stessa baseline,
- opzionalmente creare immagine CUDA esplicita per i job GPU.

In questo modo Docker diventa un passaggio di **replicazione** dell'ambiente già validato, non di discovery/debug.
