# Inteligência Artificial: Notebooks da Disciplina

Notebooks desenvolvidos na disciplina **PTBITAR - Inteligência Artificial** do curso de
Tecnologia em Análise e Desenvolvimento de Sistemas (TADS) do **IFSP Campus São Paulo Pirituba**,
com o professor Luiz Albano. São atividades práticas, aulas e o projeto final, todos feitos no Google Colab.

## Conteúdo

| Atividade | Notebook | Assunto | Abrir |
|-----------|----------|---------|-------|
| AT02-2 | [AT02-2 - Agente Inteligente de Recomendação.ipynb](AT02-2%20-%20Agente%20Inteligente%20de%20Recomenda%C3%A7%C3%A3o.ipynb) | Agente inteligente que recomenda filmes a partir de duração, classificação e avaliação | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luccarosaa/notebooks-inteligencia-artificial/blob/main/AT02-2%20-%20Agente%20Inteligente%20de%20Recomenda%C3%A7%C3%A3o.ipynb) |
| AT06-1 | [AT06-1 - Sistema_Fuzzy - Gorjeta.ipynb](AT06-1%20-%20Sistema_Fuzzy%20-%20Gorjeta.ipynb) | Sistema de lógica fuzzy para calcular gorjeta (scikit-fuzzy) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luccarosaa/notebooks-inteligencia-artificial/blob/main/AT06-1%20-%20Sistema_Fuzzy%20-%20Gorjeta.ipynb) |
| AT08-1 | [AT08-1 - Algoritmos Geneticos.ipynb](AT08-1%20-%20Algoritmos%20Geneticos.ipynb) | Algoritmo genético para maximizar genes 1 em cromossomos binários | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luccarosaa/notebooks-inteligencia-artificial/blob/main/AT08-1%20-%20Algoritmos%20Geneticos.ipynb) |
| AT09-1 | [AT09_1_Redes_Neurais.ipynb](AT09_1_Redes_Neurais.ipynb) | Redes neurais: do neurônio artificial ao perceptron e MLP (scikit-learn) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luccarosaa/notebooks-inteligencia-artificial/blob/main/AT09_1_Redes_Neurais.ipynb) |
| Demo | [Demonstracao_Sentimentos.ipynb](Demonstracao_Sentimentos.ipynb) | Rede neural que classifica opiniões como positivas ou negativas | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luccarosaa/notebooks-inteligencia-artificial/blob/main/Demonstracao_Sentimentos.ipynb) |
| AT12-1 | [AT12-1 - PLN.ipynb](AT12-1%20-%20PLN.ipynb) | Processamento de Linguagem Natural: do texto ao vetor (tokens, types, vetorização) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luccarosaa/notebooks-inteligencia-artificial/blob/main/AT12-1%20-%20PLN.ipynb) |
| Aula 15 | [15-Aula_LLM.ipynb](15-Aula_LLM.ipynb) | LLM na prática: alucinação e RAG com Qwen2.5 e embeddings | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luccarosaa/notebooks-inteligencia-artificial/blob/main/15-Aula_LLM.ipynb) |
| Projeto | [Projeto - Bot Pega Golpe - Avaliacao.ipynb](Projeto%20-%20Bot%20Pega%20Golpe%20-%20Avaliacao.ipynb) | Avaliação do Bot Pega Golpe: detecção de mensagens de golpe com LLM e lógica fuzzy | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luccarosaa/notebooks-inteligencia-artificial/blob/main/Projeto%20-%20Bot%20Pega%20Golpe%20-%20Avaliacao.ipynb) |

## Como executar

Clique no botão **Open in Colab** do notebook desejado e execute as células em ordem
(**Ambiente de execução → Executar tudo**). Os notebooks de LLM e de redes neurais rodam
mais rápido com GPU (**Ambiente de execução → Alterar o tipo de ambiente de execução**).

O notebook do projeto **Bot Pega Golpe** precisa de duas chaves cadastradas nos *secrets* do Colab
(ícone de chave 🔑 na barra lateral): `EVAL_API_SECRET` e `GEMINI_API_KEY`. Nenhuma chave está
salva neste repositório.

## Tecnologias

Python, Google Colab, NumPy, Matplotlib, scikit-learn, scikit-fuzzy, Hugging Face Transformers,
Sentence Transformers e Google Gemini.

## Autor

Lucca Rosa
