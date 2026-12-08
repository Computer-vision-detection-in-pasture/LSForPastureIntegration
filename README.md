# LSForPastureIntegration

# Descrição

Este projeto tem o objetivo de facilitar a manipulação de arquivos classificados na ferramenta de [labelStudio](https://labelstud.io/guide), na qual foi utilizada para realizar marcações em imagens de pastagens degradadas.

<img width="922" height="691" alt="exemplo_tcc" src="https://github.com/user-attachments/assets/daf4334f-413e-4564-b408-1db304bbf823" />

> Fonte: do autor. Imagem obtida pelo [LAPIG](https://lapig.iesa.ufg.br/)

Neste projeto existem métodos responsáveis por:

- Realizar o download das imagens já previamente classificadas.
- Organizar os arquivos baixados em pastas especificas.
- Remover os labels que não vão mais ser utilizadas.
- Realizar o ajustes nas labels, trocar uma classificação por outro tipo.

# Bibliotecas necessárias 

- Python 3.8.0
> [!WARNING]
> **OBS:** Para conseguir fazer as manipulações com as imagens é necessário realizar a subida de um projeto do label-studio com o auxilio do docker. [Como configurar e rodar o LabelStudio](https://labelstud.io/guide/quick_start)

# Como executar

Escolher qual método deseja executar e ajustar o método **main()** do arquivo **main.py** através do comando no terminal:
```
python main.py
```
