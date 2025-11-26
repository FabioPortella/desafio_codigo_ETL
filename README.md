# Ciência de Dados com Python - Santander 2025 - DIO

### **Desafio de Projeto** - Explorando IA Generativa em um Pipeline de ETL com Python

Projeto proposto: um sistema que busca noticias na Internet sobre desastres climáticos, capturando as noticias em um arquivo CSV. 

O arquivo é tratado e a partir da noticia, usa a IA para gerar um resumo, facilitando a analise do usuário, que não precisará ler todas as noticias, bastando ler somente os resumos e caso tenha interesse, poderá acessar o link para leitura completa da noticia.

Para execução do projeto será usado o Colab do Google.

Usei a IA Copilot do Windows e foi gerado um arquivo CSV no qual existem 10 artigos sobre desastres climaticos, com
- Titulo
- Subtítulo
- link do artigo
- Data da publicação
- Conteúdo da notícia
- Autor

Usando ETL ocorrerá as seguintes fases:
1) Extraido os dados - ***"Extract"*** - Usando a biblioteca Pandas, serão estraidos os dados do arquivo NOTICIAS.csv, com interesse para o Titulo, Link, Data da Notícia e Conteúdo.
2) Transformação dos dados - ***"Transform"*** - Utilizando a API do OpenIA GPT-4, será gerado um resumo para casa noticia. Em caso de erro na chamada do ChatGPT, será usado localmente o Hugging Face Transformes.
3) Carregamento dos dados - ***"Load"*** - Os resumos gerados serão carregados em um arquivo de saida em CSV, - NOTICIAS_RESUMIDAS.csv contendo: 
