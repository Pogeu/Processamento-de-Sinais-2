# Processamento de Sinais II

Soluções das listas práticas de **Processamento de Sinais II (GELE7320)**, do curso de Engenharia Eletrônica do CEFET/RJ, ministrada pelo professor Gabriel Matos Araujo. Os notebooks reúnem código, figuras e comentários sobre os resultados dos exercícios.

## Listas

| Lista | Conteúdo | Enunciado | Notebooks |
| --- | --- | --- | --- |
| **1 · Questões 1 a 14** | Amostragem, quantização, brilho e contraste, redução de ruído, histogramas, canais de cor e binarização. | [PDF](lista_1/lista_1.pdf) | [Versão revisada](lista_1/2026_2_pedro_batsos_l1_v2.ipynb) · [Versão inicial](lista_1/2026_2_pedro_batsos_l1_v1.ipynb) |
| **2 · Questões 15 a 24** | Morfologia matemática, filtragem gaussiana e realce, detecção de bordas, transformada de Hough e comparação de pontos de interesse. | [PDF](lista_2/lista_2.pdf) | [Versão revisada](lista_2/2026_2_pedro_batsos_l2_v2.ipynb) · [Versão inicial](lista_2/2026_2_pedro_batsos_l2_v1.ipynb) |

Na Lista 2, a versão revisada inclui a contagem de componentes nas moedas, a comparação de tempos e erros dos filtros e a busca de limiares por IoU. Na Q24, o SIFT é executado com OpenCV e o SURF com `mahotas`.

## Como executar

Na raiz do repositório, com Python 3.10 ou 3.11:

```bash
python -m pip install -r requirements.txt
python -m notebook
```

Abra a versão revisada de cada lista e execute as células em ordem. As duas listas leem as imagens da pasta compartilhada `data/dataset/`. Se ela estiver ausente, extraia [`data/dataset.zip`](data/dataset.zip) em `data/` e confira que os arquivos de imagem ficaram diretamente em `data/dataset/`.
