# Publicar el adaptador del Lector en Hugging Face

La pauta pide que el link de Hugging Face sea de acceso abierto y que tenga **los mismos pesos que
produjeron los resultados**. `scripts/ft/subir_hf.py` se encarga de eso: compara cada archivo con
`ft/lector/SHA256SUMS` y no sube nada si alguno cambió. Lleva unos 15–20 minutos.

## 0. Conseguir los pesos (si no publicas desde el Mac de Carla)

Los pesos **no están en git** (pesan demasiado; ver `.gitignore`). Solo están en el Mac de Carla,
en `ft/lector/`. **No reentrenes**: un adaptador nuevo tendría otro sha256 y el script se negaría a
subirlo (y ya no serían los pesos del informe).

Carla te pasa estos dos archivos (≈ 70 MB, por Drive o similar):

- `ft/lector/lector-lora-f16.gguf` (23 MB, el que usa Ollama, el de los resultados)
- `ft/lector/adapters.safetensors` (46 MB, el mismo adaptador en formato MLX)

Ponlos en `ft/lector/` de tu copia del repositorio (`git pull` antes) y comprueba que son los
correctos:

```bash
shasum -a 256 -c ft/lector/SHA256SUMS     # en Linux: sha256sum -c ft/lector/SHA256SUMS
```

Las tres líneas deben decir `OK`.

## 1. Token y sesión

1. Crea un token de **escritura** en <https://huggingface.co/settings/tokens>
   (New token → tipo *Write*). No lo pegues en el repositorio ni en el chat.
2. Instala la librería e inicia sesión (pega el token cuando lo pida):

```bash
pip install huggingface_hub
huggingface-cli login
```

## 2. Subir y comprobar

Reemplaza `TU_USUARIO` por tu usuario de Hugging Face. El repositorio se crea **público**.

```bash
python3 scripts/ft/subir_hf.py TU_USUARIO/phi4-mini-lector-lora
python3 scripts/ft/subir_hf.py TU_USUARIO/phi4-mini-lector-lora --verificar
```

La segunda orden descarga lo publicado y debe terminar con
`Los pesos publicados son los del informe.` Abre
`https://huggingface.co/TU_USUARIO/phi4-mini-lector-lora` en una ventana de incógnito para
confirmar que se ve sin iniciar sesión.

## 3. Poner el link en el repositorio y el informe

Reemplaza el marcador `USUARIO_HF` en los cuatro archivos donde aparece (funciona en macOS y Linux):

```bash
perl -pi -e 's/USUARIO_HF/TU_USUARIO/g' README.md docs/e4_finetuning.md ft/lector/MODEL_CARD.md docs/informe_e4/informe_e4.tex
grep -n USUARIO_HF README.md docs/e4_finetuning.md ft/lector/MODEL_CARD.md docs/informe_e4/informe_e4.tex   # no debe imprimir nada
git add -A README.md docs ft/lector/MODEL_CARD.md
git commit -m "E4: link del adaptador publicado en Hugging Face"
git push
```

En Overleaf basta con cambiar la línea 38 del `.tex` (`\newcommand{\hf}{...}`) y recompilar.
