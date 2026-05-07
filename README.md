# CP5 — Análise do Dataset MNIST com Redes Neurais MLP

## Integrantes

- RM553377 — Enzo Rodrigues
- RM552632 — Gabriel Mediotti
- RM553266 — Hugo Santos
- RM553384 — Maria Júlia
- RM553521 — Rafael Cristofali

## Sobre o projeto

Atividade de exploração do dataset MNIST utilizando redes neurais do tipo MLP (Multi-Layer Perceptron). O objetivo é avaliar o impacto de diferentes escolhas de arquitetura, hiperparâmetros e técnicas de regularização sobre o desempenho do modelo.

A análise é feita por uma seleção representativa de experimentos, organizados em seis blocos: baseline, variação de arquitetura, learning rate, batch size, regularização (Dropout e L2) e avaliação final com matriz de confusão. Cada experimento roda por 10 épocas, com justificativa e interpretação dos resultados em cada etapa.

## Estrutura

- `mnist_mlp.ipynb` — notebook principal com todo o desenvolvimento, execução dos experimentos e análise crítica.
- `atividade_mnist_mlp.pdf` — enunciado original da atividade.

## Como executar

A primeira célula do notebook instala as dependências necessárias. Para rodar localmente fora do notebook, basta executar:

```bash
pip install torch torchvision pandas matplotlib seaborn scikit-learn
```

Em seguida, abrir `mnist_mlp.ipynb` e executar as células na ordem. O dataset MNIST é baixado automaticamente na primeira execução.

A detecção de device é automática, com prioridade para CUDA, depois MPS (Apple Silicon) e por fim CPU.
