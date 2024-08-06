# Classificação de Emails Spam usando Redes Neurais

**Nicolas Costa**

**Instituto Federal de Educação, Ciência e Tecnologia Sul-rio-grandense**

**RS -- Brasil**

---

## Resumo

Este artigo apresenta a aplicação de redes neurais para a classificação de emails como spam ou não spam, utilizando o dataset Spambase da UCI. Foram implementados e avaliados diferentes modelos, e os resultados mostram a eficácia das redes neurais na resolução deste problema.

---

## Introdução

A classificação de emails em spam ou não spam é um problema relevante na atualidade, dado o grande volume de emails indesejados. Este trabalho tem como objetivo implementar e avaliar um modelo de rede neural capaz de realizar esta tarefa com alta acurácia.

### Descrição do Problema

O problema abordado é a classificação de emails utilizando o dataset Spambase (ID 94) da UCI. Este dataset contém diversas características extraídas de emails, que são usadas para treinar o modelo de rede neural.

#### Inteligência Artificial

A Inteligência Artificial (IA) tem sido aplicada em diversos domínios, incluindo a classificação de textos e a detecção de spam, com técnicas que vão desde algoritmos de aprendizado supervisionado até redes neurais profundas.

#### Redes Neurais

As redes neurais são modelos computacionais inspirados no cérebro humano, capazes de aprender padrões complexos a partir de dados. Elas têm se mostrado particularmente eficazes em tarefas de classificação e reconhecimento de padrões.

---

## Materiais e Métodos

### Descrição do Modelo Implementado

Para este trabalho, foi implementado um modelo de rede neural multicamada utilizando a biblioteca TensorFlow em Python. O modelo foi treinado com as funções de ativação ReLU e sigmoide, e os resultados foram comparados. O código completo está disponível no repositório GitHub: [GitHub Repository](https://github.com/Nicolasfmc/spambase_nn).

#### Diferenças no Código entre ReLU e Sigmoide

A principal diferença entre os modelos está na função de ativação utilizada nas camadas ocultas. Para o modelo com ReLU, a ativação foi feita da seguinte forma:

```python
treino1 = tf.nn.relu(neuronio(X_treino, pesos1, vies1))
treino2 = tf.nn.relu(neuronio(treino1, pesos2, vies2))
```

Já para o modelo com sigmoide, a ativação foi feita assim:

```python
treino1 = tf.sigmoid(neuronio(X_treino, pesos1, vies1))
treino2 = tf.sigmoid(neuronio(treino1, pesos2, vies2))
```

Os demais detalhes do código, incluindo a inicialização dos pesos e vieses, a função de perda, o otimizador e o loop de treinamento, permanecem os mesmos para ambas as implementações.

---

## Resultados

Os resultados mostram que a função de ativação ReLU apresentou uma melhor taxa de acerto em comparação com a função sigmoide, como pode ser observado nos gráficos de perda e acurácia por época.

### Resultados com Função de Ativação Sigmoide

Os resultados mostram que a função de ativação Sigmoide apresentou uma dificuldade em superar a taxa de perda, como pode ser observado nos gráficos de perda e acurácia por época. Mesmo aumentando a quantidade de épocas para o treinamento, a taxa de acerto nunca teve uma vantagem sobre a taxa de perda.

![spambase_3sigmoid_1000](https://github.com/user-attachments/assets/cb2638c0-073e-4798-8a33-935ac4a9842a)
![spambase_3sigmoid_2500](https://github.com/user-attachments/assets/c1699420-f51b-4ad7-945a-48fa968d33e8)

### Resultados com Função de Ativação ReLU

Em comparação com a função Sigmoide, a função de ativação ReLU apresentou uma melhor taxa de acerto, como pode ser observado nos gráficos. Mantendo uma alta taxa de acerto com 0.84 em paralelo ao custo de 0.41, tendo 1 como resultado máximo comparado.

![spambase_3relu_1000](https://github.com/user-attachments/assets/2b76370b-3a35-4b4c-ba53-a53911368cd2)
![spambase_3relu_2500](https://github.com/user-attachments/assets/36f65038-a6f6-4d8e-a872-2be4cdce0d41)

---

## Conclusão

A rede neural implementada mostrou-se eficaz na classificação de emails como spam ou não spam. Com 84% de acurácia, a função de ativação ReLU proporcionou melhores resultados em termos de acurácia em comparação com a função sigmoide, com 60,5%. Estes resultados são consistentes com a literatura, que aponta a função ReLU como mais adequada para a maioria dos problemas de classificação.

---

## Referências

- UCI Machine Learning Repository. (n.d.). *Spambase dataset*. University of California, Irvine. Retrieved August 6, 2024, from [UCI Spambase Dataset](https://archive.ics.uci.edu/dataset/94/spambase)