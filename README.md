# Classificador de Imagens de Gatos e Cachorros com Deep Learning

Projeto da disciplina de Aprendizado de Máquina e Reconhecimento de Padrões (UTFPR). Uma rede neural convolucional (CNN) recebe uma imagem e diz se é um gato ou um cachorro, com a probabilidade da classe prevista.

## Base de dados

[Microsoft Cats vs Dogs Dataset](https://www.kaggle.com/datasets/shaunthesheep/microsoft-catsvsdogs-dataset), no Kaggle: 25.000 imagens (12.500 de cada classe). Nove arquivos não puderam ser decodificados e foram removidos, restando 24.991. A divisão é estratificada: 19.992 imagens para treinamento (80%) e 4.999 para validação (20%).

## Modelo

- Entrada de 150 × 150 pixels, RGB, normalizada entre 0 e 1.
- *Data augmentation*: espelhamento horizontal, rotação e zoom.
- Três blocos `Conv2D` (32, 64 e 128 filtros) com `MaxPooling2D`, `Dropout(0.5)`, camada densa de 128 neurônios e saída sigmoide.
- Otimizador Adam, perda `binary_crossentropy`, lote de 32 e até 5 épocas, com `EarlyStopping` e `ModelCheckpoint` sobre a perda de validação.

## Resultados (conjunto de validação)

| Classe | Precisão | Revocação | F1-score | Imagens |
|---|---|---|---|---|
| Gato | 0,77 | 0,86 | 0,81 | 2.500 |
| Cachorro | 0,84 | 0,74 | 0,79 | 2.499 |

Acurácia de 0,8000 e perda de validação de 0,4294. Não foi separado um conjunto de teste.

![Curvas de treinamento](figuras/curvas-treinamento.png)

![Matriz de confusão](figuras/matriz-confusao.png)

## Demonstração com imagens externas

Duas fotos de cachorro fora da base, enviadas no notebook:

| Cane corso (87,66%) | Labrador (98,55%) |
|---|---|
| ![Cane corso](figuras/previsao-cane-corso.png) | ![Labrador](figuras/previsao-labrador.png) |

## Como executar

1. Abra `cats_vs_dogs.ipynb` no Google Colab, de preferência com GPU (Ambiente de execução > Alterar o tipo de ambiente de execução).
2. Na primeira célula, faça login no Kaggle com seu usuário e token de API (kaggle.com > Settings > API).
3. Execute as células em ordem. As células com `files.upload()` pedem uma imagem para testar o classificador.

Os números podem variar um pouco a cada execução, porque a inicialização dos pesos e o *data augmentation* são aleatórios.

## Equipe

- Eduardo Mateus Immig
- Everton Hiroyuki Moreira Neres Nagamini
- Gustavo dos Santos Guedes
- Otavio Augusto Viccini Bender

Professor: Dr. Luiz Fernando Puttow Southier.
