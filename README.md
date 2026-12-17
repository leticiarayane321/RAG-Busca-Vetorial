# RAG e Busca Vetorial

Projeto desenvolvido na disciplina de Inteligência Artificial
do curso de Engenharia da Computação da UFRN.

## Objetivo

Implementar e avaliar um sistema de Retrieval-Augmented Generation
(RAG), comparando estratégias de busca vetorial e o desempenho de
um modelo de linguagem com e sem recuperação de contexto.

## Tecnologias utilizadas

- Python
- Google Colab
- FAISS
- PyTorch
- Hugging Face Transformers
- Sentence Transformers
- Pandas e NumPy
- Matplotlib e Seaborn

## Metodologia

- Utilização do dataset SQuAD v2.
- Pré-processamento e chunking de documentos.
- Geração de embeddings com all-MiniLM-L6-v2.
- Comparação dos índices FLAT, IVF e HNSW.
- Geração de respostas com Qwen2.5-3B-Instruct.
- Avaliação dos cenários sem RAG, com RAG e Oracle.
- Análise de Recall, Hit, Exact Match, F1 e latência.

## Execução

Abra o notebook no Google Colab, habilite a GPU
e execute as células em sequência.

[Executar no Google Colab](https://colab.research.google.com/drive/1IlVnoNa35mlsva1a422XxOtCPoJXv1jb?usp=sharing)

## Dataset

[SQuAD v2](https://huggingface.co/datasets/rajpurkar/squad_v2)

## Resultados

As tabelas e os gráficos experimentais estão disponíveis
na pasta `resultados/`.

## Instituição

Universidade Federal do Rio Grande do Norte (UFRN) —
Engenharia da Computação — 2026.2.
