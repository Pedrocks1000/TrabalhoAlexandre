# Projeto de Classificação de Folhas

## Pastas do dataset
- `dataset/folhasVerdes/`: imagens de folhas saudáveis.
- `dataset/folhasDoente/`: imagens de folhas doentes.

Coloque as imagens nessas pastas antes de executar o notebook.

## Abrir no VS Code
1. Extraia o ZIP.
2. Abra a pasta `ProjetoClassificacaoFolhas` no VS Code.
3. Crie e ative um ambiente virtual:
   `python -m venv .venv`
   `.venv\\Scripts\\activate`
4. Instale as dependências:
   `python -m pip install -r requirements.txt`
5. Instale/ative as extensões Python e Jupyter no VS Code.
6. Abra `ClassificacaoFolhas.ipynb`, selecione o kernel `.venv` e execute as células em ordem.

## Observações
- O notebook foi adaptado para classificação binária.
- `folhasVerdes` recebe rótulo 0; `folhasDoente` recebe rótulo 1.
- Métricas com poucos exemplos por classe são instáveis.
- Não use imagens da mesma folha em treino e teste.
