# Audit migrazione verso stack CUDA moderno (12.7 / 13.x)

Data audit: **2026-05-14**.

## Executive summary

OrcaSong non include codice CUDA nativo (`.cu`, `nvcc`, binding C/C++ custom), quindi la migrazione a CUDA moderna è soprattutto un aggiornamento di:

1. **baseline Python e packaging**,
2. **CI/CD e immagini container**,
3. **toolchain esterna** (`km3pipe` + dipendenze scientifiche native).

Il repo oggi è ancorato a **Python 3.6** in Docker e CI, elemento principale da modernizzare prima di parlare di supporto CUDA 12.7/13.x.

---

## Evidenze rilevate nel repository

- `Dockerfile` usa `FROM python:3.6`.  
- `.gitlab-ci.yml` esegue test/coverage/docs/release su immagini `python:3.6` e usa Singularity `3.1`.  
- `setup.py` non dichiara `python_requires` e usa `setup_requires` legacy.  
- `requirements.txt` ha dependency quasi del tutto non vincolate.  
- `Makefile` usa comandi legacy `py.test`.

---

## Modifiche da fare (priorità e ordine consigliato)

## P0 — Portare il progetto a Python moderno

### 1) Packaging: dichiarare compatibilità Python

**File:** `setup.py`  
**Modifica richiesta:**
- aggiungere `python_requires='>=3.10'` (o `>=3.11` se allineato con infrastruttura),
- rimuovere `setup_requires=['setuptools_scm']` in favore di build backend moderno (`pyproject.toml`) in una fase successiva,
- mantenere `setuptools_scm` ma con toolchain aggiornata.

### 2) Docker: base image aggiornata

**File:** `Dockerfile`  
**Modifica richiesta minima (CPU-first):**
- passare da `python:3.6` a `python:3.11-slim`.

**Modifica richiesta (GPU runtime):**
- introdurre Dockerfile GPU dedicato (es. `Dockerfile.cuda`) basato su immagine NVIDIA CUDA 12.7 o 13 runtime/devel,
- installare Python 3.11 e dipendenze da requirements vincolati.

### 3) CI: test matrix moderna

**File:** `.gitlab-ci.yml`  
**Modifica richiesta:**
- sostituire immagini Python 3.6 con 3.10/3.11,
- separare job smoke CPU vs eventuale smoke GPU,
- aggiornare job Singularity da 3.1 ad Apptainer/Singularity recente.

---

## P1 — Stabilizzare dipendenze per evitare regressioni ABI

### 4) Vincolare versioni in `requirements.txt`

**File:** `requirements.txt`  
**Modifica richiesta:**
- introdurre bound minimi/massimi iniziali, poi rifinirli con CI:
  - `numpy>=1.26,<3`
  - `h5py>=3.10,<4`
  - `matplotlib>=3.8,<4`
  - `toml>=0.10,<1`
  - `km3pipe>=9`
  - `psutil>=5.9,<8`
- valutare `constraints.txt` per lock in CI.

### 5) Aggiornare workflow test locale

**File:** `Makefile`  
**Modifica richiesta:**
- sostituire `py.test` con `pytest`.

---

## P2 — Rendere esplicito il percorso CUDA nel progetto

### 6) Documentazione support matrix

**File suggeriti:** `docs/getting_started.rst` + nuovo `docs/cuda_support_matrix.rst`  
**Modifica richiesta:**
- documentare combinazioni supportate:
  - Driver NVIDIA (host),
  - CUDA runtime/container,
  - Python,
  - dipendenze chiave (`numpy`, `h5py`, `km3pipe`).

### 7) Smoke test GPU in CI (se disponibile runner GPU)

**File:** `.gitlab-ci.yml`  
**Modifica richiesta:**
- aggiungere job opzionale con tag runner GPU che esegua:
  - check librerie CUDA disponibili,
  - `orcasong --help`,
  - test rapido su file campione.

---

## Proposta concreta di roadmap (2 sprint)

### Sprint 1 (hardening piattaforma, nessun coupling CUDA)

1. Aggiornare Python a 3.11 in Docker/CI.  
2. Aggiornare `setup.py` (`python_requires`).  
3. Aggiornare Makefile a `pytest`.  
4. Introdurre vincoli iniziali dependencies.  
5. Validare test suite e build docs.

**Exit criteria sprint 1:** CI verde su Python 3.11, build riproducibile, zero uso di Python 3.6.

### Sprint 2 (abilitazione CUDA esplicita)

1. Aggiungere immagine container CUDA dedicata.  
2. Aggiungere smoke test GPU in CI (dove disponibile).  
3. Pubblicare support matrix e note operative host-driver.

**Exit criteria sprint 2:** smoke GPU verde, documentazione matrix disponibile, processo release coerente CPU/GPU.

---

## Nota importante di perimetro

In assenza di codice CUDA nel repo, l'upgrade a CUDA 12.7/13.x non è un refactor del codice OrcaSong ma un aggiornamento dell'ecosistema (container, CI, dipendenze native, cluster/runtime).  
Di conseguenza, il rischio principale è di **compatibilità ambiente**, non di logica applicativa Python.
