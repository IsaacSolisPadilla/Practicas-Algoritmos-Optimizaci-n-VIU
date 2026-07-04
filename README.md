# Generar PDFs desde los notebooks

## Requisitos
- Conda instalado (con Jupyter en el entorno `base`)
- Brave Browser instalado en `/Applications/`

---

## Pasos

### 1. Abrir terminal y situarse en la carpeta
```bash
cd "/Users/isaac/Desktop/VIU/Algoritmos de Optimización/Practicas/entrega-practicas-ag"
```

### 2. Convertir el notebook a HTML
```bash
conda run -n base jupyter nbconvert --to html "Practica - 01 - Entrega.ipynb"
```

### 3. Convertir el HTML a PDF con Brave
```bash
"/Applications/Brave Browser.app/Contents/MacOS/Brave Browser" \
  --headless \
  --print-to-pdf="Practica - 01 - Entrega.pdf" \
  --no-pdf-header-footer \
  "file://$(pwd)/Practica - 01 - Entrega.html"
```

### 4. Eliminar el HTML intermedio
```bash
rm "Practica - 01 - Entrega.html"
```

---

## Generar los tres PDFs de una vez

```bash
cd "/Users/isaac/Desktop/VIU/Algoritmos de Optimización/Practicas/entrega-practicas-ag"

for nb in "Practica - 01 - Entrega" "Practica - 02 - Entrega" "Practica - 03 - Entrega"; do
  conda run -n base jupyter nbconvert --to html "$nb.ipynb"
  "/Applications/Brave Browser.app/Contents/MacOS/Brave Browser" \
    --headless \
    --print-to-pdf="$nb.pdf" \
    --no-pdf-header-footer \
    "file://$(pwd)/$nb.html"
  rm "$nb.html"
  echo "✓ $nb.pdf generado"
done
```

cd "/Users/isaac/Desktop/VIU/Algoritmos de Optimización/Practicas/entrega-practicas-ag" && for nb in "Practica - 01 - Entrega" "Practica - 02 - Entrega" "Practica - 03 - Entrega"; do conda run -n base jupyter nbconvert --to html "$nb.ipynb"; "/Applications/Brave Browser.app/Contents/MacOS/Brave Browser" --headless --print-to-pdf="$nb.pdf" --no-pdf-header-footer "file://$(pwd)/$nb.html"; rm "$nb.html"; echo "✓ $nb.pdf generado"; done
