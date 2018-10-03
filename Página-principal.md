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

- Cole o arquivo `.CSV` na raiz do seu repositório.
- Vá para o terminal, entre na pasta do projeto e execute o comando abaixo.
```SH
docker run --rm -it -v `pwd`:/home/jovyan/work -p 8888:8888 jupyter/datascience-notebook jupyter notebook
```
- Será gerado uma mensagem como no exemplo abaixo, substitua os valores `http://(b41990cc3348 or 127.0.0.1)` por `localhost` e cole no navegador para abrir o jupter.
```SH
Copy/paste this URL into your browser when you connect for the first time,
to login with a token:
http://(b41990cc3348 or 127.0.0.1):8888/?token=154899aebefe13fddac3d9f63f2943b030fcfbc00db5d7fc
```
- Na imagem abaixo vá em `new -> Python 3` e inicie suas análises com o Jupyter.
![Imagem do Jupyter](https://drive.google.com/drive/folders/1iljkvoWUoEKiupGMvUyfYRvaHfPOToqg)
