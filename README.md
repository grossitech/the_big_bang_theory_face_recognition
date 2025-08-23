# Reconhecimento Facial com The Big Bang Theory

Um sistema de Visão Computacional desenvolvido em Python para detectar e identificar os 7 personagens principais da série "The Big Bang Theory" em qualquer imagem.

> Sorry, this project is only in portuguese 

---

## 📖 Descrição

Este projeto utiliza técnicas de Deep Learning para construir um pipeline de reconhecimento facial. O sistema é capaz de processar uma imagem a partir de um URL, localizar todas as faces presentes e classificá-las, identificando qual dos 7 personagens (Sheldon, Leonard, Penny, Howard, Raj, Amy ou Bernadette) corresponde a cada face.

A metodologia é dividida em duas etapas principais:
1.  **Detecção de Faces:** Um modelo DNN (Deep Neural Network) pré-treinado do OpenCV é utilizado para encontrar as coordenadas exatas de cada rosto na imagem.
2.  **Classificação de Faces:** Uma Rede Neural Convolucional (CNN), baseada na arquitetura **MobileNetV2** com **Transfer Learning**, é treinada para classificar a face extraída como um dos sete personagens.

---

## ⚠️ Status Atual e Limitações

O ponto mais crítico para a performance deste projeto é a **qualidade e a quantidade de dados de treinamento (dataset)**.

Atualmente, o dataset utilizado (vide pasta TBBT_Faces) para o treinamento contém apenas **50 imagens por personagem**. Este é um número considerado **muito baixo** para um problema de classificação de faces, o que resulta em um modelo com capacidade de generalização limitada.

**Consequências desta limitação:**
* O modelo pode confundir personagens com características semelhantes (ex: Leonard e Howard).
* Pode apresentar baixa confiança (valores de predição baixos) ao classificar uma face.
* Pode desenvolver um viés para um personagem cujas fotos de treino eram mais "fáceis" de aprender, classificando incorretamente outros personagens com esse rótulo (como visto em testes onde múltiplas faces foram classificadas como "Sheldon").

Para obter resultados robustos e consistentes, é **altamente recomendável aumentar o dataset** para, no mínimo, 150-200 imagens variadas por personagem.

---

## 🛠️ Tecnologias Utilizadas

* **Plataforma:** Google Colab (com GPU)
* **Linguagem:** Python 3
* **Bibliotecas Principais:**
    * TensorFlow / Keras
    * OpenCV
    * Numpy
    * Matplotlib
    * Pillow

---

## 🚀 Como Executar

1.  **Configuração do Ambiente:**
    * Clone ou baixe este repositório.
    * Abra o `the_big_bang_theory_face_recognition.ipynb` no Google Colab.
    * No Colab, vá em `Ambiente de execução` -> `Alterar o tipo de ambiente de execução` e selecione `GPU`.

2.  **Estrutura de Pastas e Dados: 📁**
    * Crie a estrutura de pastas seu Google Drive tipo (adapte o código no notebook do Colab à sua realidade):
    ```
    /TBBT_Recognition/
    |-- TBBT_Faces/
    |   |-- sheldon/
    |   |   |-- 001.jpg
    |   |   |-- ...
    |   |-- penny/
    |   |-- leonard/
    |   |-- ... (outros 4 personagens)
    |
    |-- models/ # pasta onde os modelos serão salvos
    ```
    * Monte seu Google Drive no Colab executando a célula de código correspondente.
    * Popule a pasta `TBBT_Faces/` com as subpastas de cada personagem, contendo as respectivas imagens.

3.  **Execução do Notebook:**
    * Execute as células do notebook `the_big_bang_theory_face_recognition.ipynb` em sequência.
    * **Passo 1:** Fará o download dos modelos de detecção de face para a pasta `models/`.
    * **Passo 2:** Preparará os dados e construirá o modelo de classificação.
    * **Passo 3:** Treinará o classificador com os dados da pasta `TBBT_Faces/` e salvará o modelo treinado em `models/`.
    * **Passo 4:** Carregará o modelo treinado e executará a função de reconhecimento em uma imagem de exemplo a partir de um URL.

---

## ✨ Melhorias Futuras

* **Aumentar o Dataset:** A prioridade número um para melhorar a precisão.
* **Aplicar Fine-Tuning:** Descongelar mais camadas da rede base (MobileNetV2) e continuar o treinamento com uma taxa de aprendizado baixa para especializar o modelo.
* **Implementar um Limiar de Confiança:** Modificar a função final para rotular uma face como "Desconhecido" se a confiança da predição for abaixo de um certo limiar (ex: 75%).
* **Testar Outras Arquiteturas:** Experimentar com modelos base mais robustos, como `ResNet50` ou `InceptionV3`, em conjunto com um dataset maior.

---
## 👨‍💻 Author

<img 
  align=left 
  margin=10 
  width=80 
  src="https://avatars.githubusercontent.com/u/188269406"
/>
<p>&nbsp&nbsp&nbsp&nbspLuciano Grossi<br/><br/>
    &nbsp&nbsp&nbsp
    <a href="https://github.com/grossitech"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
    <a href="https://twitter.com/lucianogrossi"><img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white" alt="Twitter"></a>
    <a href="https://www.linkedin.com/in/lucianogrossi"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

## 📜 License

This project is under the MIT License. See the [LICENSE](LICENSE) file for more details.