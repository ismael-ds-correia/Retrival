## Sobre o projeto

As decisões de projeto deste pipeline foram pensadas para construir um sistema de **retrieval robusto**, capaz de lidar tanto com **perguntas factuais** quanto com **consultas mais gerais e semânticas**. Além disso, a estrutura foi desenhada já considerando um uso futuro em conjunto com LLMs, priorizando a recuperação de trechos com **bom contexto e coesão**, e não apenas matches superficiais.

As explicações detalhadas dessas decisões não estão centralizadas neste README, mas sim diretamente no notebook (`.ipynb`), onde cada etapa do pipeline é acompanhada por células em Markdown que justificam as escolhas adotadas.



## Estratégias de Retrieval

O sistema utiliza uma combinação de técnicas para melhorar a qualidade dos resultados:

- **Busca densa (embeddings)**: garante cobertura semântica ampla, permitindo recuperar trechos relevantes mesmo sem correspondência lexical direta.

- **Deduplicação**: remove chunks muito similares entre si, aumentando a diversidade dos resultados e evitando redundância no contexto retornado.

- **Reranker (Cross-Encoder)**: refina a ordenação dos candidatos ao avaliar diretamente o par *(query, texto)*, capturando melhor a relevância contextual.

- **Reciprocal Rank Fusion (RRF)**: combina o ranking da busca densa com o reranker, equilibrando **recall** e **precisão**, além de tornar o sistema mais estável a erros individuais de cada componente.



## Processamento e Performance

A etapa de geração dos embeddings e construção do arquivo `.pkl` foi realizada utilizando a **GPU do Google Colab**, o que reduziu significativamente o tempo de processamento em comparação com execução local.

O arquivo `.pkl` armazena os chunks e a matriz de embeddings já prontos, permitindo que as consultas sejam executadas de forma rápida sem necessidade de reprocessamento.