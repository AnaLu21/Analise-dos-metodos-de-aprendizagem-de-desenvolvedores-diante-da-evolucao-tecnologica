# Análise Exploratória: Stack Overflow 2024 Developer Survey 

**Disciplina:** Análises de Negócios com Uso de Big Data (AV3)

**Instituição:** Centro Universitário Jorge Amado

**Integrantes do Grupo**
  - ANA LUÍSA ANDRADE VASCONCELOS
  - ANDRESSA RIBEIRO ANDRADE DE SOUZA
  - BEATRIZ BISPO GONÇALVES DA SILVA
  - LETICIA PINHEIRO DA SILVA

## Objetivo do Projeto

O objetivo deste trabalho é realizar uma análise exploratória sobre a adoção de ferramentas de Inteligência Artificial (IA) por desenvolvedores de software. Busca-se compreender como a IA impacta os métodos de aprendizagem, a produtividade e quais são as percepções de benefícios, riscos e desafios técnicos associados a essas ferramentas.

## Fonte dos Dados

    Base: Stack Overflow 2024 Developer Survey

    Link do Dataset Original: https://github.com/StackExchange/Survey/blob/main/packages/archive/2024

    Data de Acesso: 30/11/2026

    **Arquivos Utilizados e Tamanho Total (164,2 MB):**
  * `Results.csv` (**152 MB**): 65.437 registros e 87 variáveis originais.
  * `Schema.csv` (**12,2 MB**): dicionário de perguntas e estrutura das variáveis.
* **Recorte Analítico:** 22 variáveis selecionadas (`11,0+ MB` em memória no `DataFrame`).
## Ambiente de Execução e Ferramentas

O projeto foi desenvolvido em Python.

    Versão do Python: 3.10

    Bibliotecas principais: pandas, matplotlib, seaborn, numpy.

    Como reproduzir:

        Clone este repositório.

        Instale as dependências executando: pip install -r requirements.txt

        Baixe o arquivo de dados original no link acima e coloque na pasta data/.

        Execute o notebook 01_preparacao_e_analise.ipynb de cima para baixo.
