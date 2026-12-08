# Gráfico 5.31 — CO — Média Móvel (3 anos)

Gráfico interativo em Python + Plotly baseado no `Dd_grafico_5_31.csv`.

## Dados

O CSV possui:
- `serie`: períodos móveis de 3 anos, de 2000-2002 a 2023-2025;
- `med`: média móvel de 3 anos;
- `Per_90`: percentil 90;
- `Per_10`: percentil 10.

## Visual

- Eixo Y: 0–4 ppm.
- Intervalos: 0,5 ppm.
- Rótulos com **vírgula decimal**.
- Faixa sombreada: Percentis 10/90.
- Linha preta com marcadores: Média Móvel (3 anos).
- Fundo `#DDE9F4`.
- Grade horizontal pontilhada.
- Períodos no eixo X inclinados em 45°.
- Tooltip interativo.
- Zoom.
- HTML autocontido para GitHub Pages.

## Gerar

```bash
pip install pandas plotly
python gerar_grafico.py
```

## Publicar

```bash
git init
git add .
git commit -m "Adicionar grafico 5.31 CO"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
git push -u origin main
```

No GitHub:
**Settings → Pages → Build and deployment → Source → GitHub Actions**
