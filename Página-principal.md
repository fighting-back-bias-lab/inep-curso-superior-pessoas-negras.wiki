## Dataset

Dados disponibilizados no site do INEP em http://portal.inep.gov.br/web/guest/microdados

*Os dados sobre o Curso Superior começam a ter o campo raça/cor a partir de 2007.*
*Os dados referentes a Alunos só passam a existir a partir de 2009.*

[Mais informações sobre base de dados - 2016](https://github.com/fighting-back-bias-lab/inep-curso-superior-pessoas-negras/wiki/Informa%C3%A7%C3%B5es-sobre-a-base-de-dados)


Períodos:
> 2016 e ?


2016, após baixar os dados do período de 2016, você encontrará na pasta:

> ANEXOS/ANEXO 1 - Dicionario de dados e tabelas auxiliares/Dicionário de Dados.xls

> DADOS/DM_ALUNO.csv

> Tamanho: ~5GB


## Executar o Jupyter notebook

Com Docker:

`docker build -t inep-curso-superior`

`docker run --rm -it -p 8888:8888 -v "$(pwd):/notebooks" inep-curso-superior /bin/bash`
