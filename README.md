# Reconhecimento Facial com The Big Bang Theory

Um sistema de Visão Computacional desenvolvido em Python para detectar e identificar os 7 personagens principais da série "The Big Bang Theory" em qualquer imagem.

> Sorry, this project is only in portuguese 

---

## 📖 Descrição

Este projeto utiliza técnicas de Deep Learning para construir um pipeline de reconhecimento facial. O sistema é capaz de processar uma imagem a partir de um URL, localizar todas as faces presentes e classificá-las, identificando qual dos 7 personagens (Sheldon, Leonard, Penny, Howard, Raj, Amy ou Bernadette) corresponde a cada face.

A metodologia é dividida em três etapas principais:
1.  **Detecção de Faces:** Um modelo DNN (Deep Neural Network) pré-treinado do OpenCV é utilizado para encontrar as coordenadas exatas de cada rosto na imagem.
2.  **Recorte do Dataset:** O mesmo detector é aplicado às imagens de treino, e apenas o rosto principal de cada uma é salvo. Assim o classificador é treinado com o mesmo tipo de entrada que recebe na inferência (um recorte de rosto), e não com cenas inteiras.
3.  **Classificação de Faces:** Uma Rede Neural Convolucional (CNN), baseada na arquitetura **MobileNetV2** com **Transfer Learning**, é treinada para classificar a face extraída como um dos sete personagens. Faces com baixa confiança são marcadas como **"Desconhecido"**.

---

## ⚠️ Status Atual e Limitações

O ponto mais crítico para a performance deste projeto é a **qualidade e a quantidade de dados de treinamento (dataset)**.

Atualmente, o dataset utilizado (vide pasta TBBT_Faces) para o treinamento contém apenas **50 imagens por personagem**. Este é um número considerado **muito baixo** para um problema de classificação de faces, o que resulta em um modelo com capacidade de generalização limitada.

**Consequências desta limitação:**
* O modelo pode confundir personagens com características semelhantes (ex: Leonard e Howard).
* Pode apresentar baixa confiança (valores de predição baixos) ao classificar uma face.
* Pode desenvolver um viés para um personagem cujas fotos de treino eram mais "fáceis" de aprender, classificando incorretamente outros personagens com esse rótulo (como visto em testes onde múltiplas faces foram classificadas como "Sheldon").

Para obter resultados robustos e consistentes, é **altamente recomendável aumentar o dataset** para, no mínimo, 150-200 imagens variadas por personagem.

### Efeito do recorte de rostos

A primeira versão do projeto treinava o classificador com as cenas completas (corpo, roupas, cenário), mas na inferência entregava a ele apenas o recorte do rosto. Corrigir esse descasamento foi a mudança de maior impacto. Comparação com a mesma divisão treino/validação (70 imagens de validação), média de 3 execuções, avaliando sempre em recortes de rosto, como acontece na inferência:

| Abordagem | Acurácia em rostos |
| --- | --- |
| Treino com cenas inteiras (versão original) | 61% ± 2 |
| Treino com rostos recortados (versão atual) | 74% ± 6 |

Com tão poucas imagens de validação, cada erro vale ~1,4 ponto percentual, então trate esses números como uma estimativa.

Na execução registrada no notebook (78% de acurácia), Amy foi reconhecida em 100% dos casos, enquanto **Sheldon** foi o personagem mais confundido (recall de 33%), seguido de Howard. Usar o limiar de "Desconhecido" em 0.6 aceita ~76% das faces com ~88% de acerto entre elas.

---

## 🛠️ Tecnologias Utilizadas

* **Plataforma:** Google Colab (com GPU)
* **Linguagem:** Python 3
* **Bibliotecas Principais:**
    * TensorFlow / Keras
    * OpenCV **4.x** (o OpenCV 5 removeu o suporte aos modelos Caffe usados pelo detector de faces)
    * Numpy
    * Matplotlib
    * Pillow
    * scikit-learn (matriz de confusão e relatório de classificação)

---

## 🚀 Como Executar

1.  **Configuração do Ambiente:**
    * Clone ou baixe este repositório.
    * Abra o `the_big_bang_theory_face_recognition.ipynb` no Google Colab.
    * No Colab, vá em `Ambiente de execução` -> `Alterar o tipo de ambiente de execução` e selecione `GPU`.

2.  **Estrutura de Pastas e Dados: 📁**
    * Crie a seguinte estrutura de pastas no seu Google Drive:
    ```
    /MyDrive/DEV/TBBT_Recognition/
    |-- TBBT_Faces/            # copie a pasta deste repositório
    |   |-- sheldon/
    |   |   |-- sheldon(1).jpeg
    |   |   |-- ...
    |   |-- penny/
    |   |-- leonard/
    |   |-- ... (outros 4 personagens)
    |
    |-- TBBT_Faces_cropped/    # criada automaticamente pelo notebook (só os rostos)
    |-- models/                # criada automaticamente (detector + classificador treinado)
    ```
    * Se preferir outro local, altere **apenas** a variável `project_path` na célula de configuração do Passo 0 — todas as outras etapas usam esse caminho.
    * Monte seu Google Drive no Colab executando a célula de código correspondente.

3.  **Execução do Notebook:**
    * Execute as células do notebook `the_big_bang_theory_face_recognition.ipynb` em sequência.
    * **Passo 0:** Monta o Drive e define os caminhos do projeto.
    * **Passo 1:** Baixa (se necessário) e carrega o detector de faces, e define as funções de detecção e recorte.
    * **Passo 2:** Recorta o rosto principal de cada imagem de `TBBT_Faces/` para `TBBT_Faces_cropped/` e mostra uma grade para revisão das imagens com mais de uma face. Se algum recorte estiver errado, apague o arquivo.
    * **Passo 3:** Prepara os dados (augmentation só no treino) e constrói o modelo de classificação.
    * **Passo 4:** Treina o classificador, mostra as curvas de aprendizado, a matriz de confusão e o efeito do limiar de confiança, e salva o modelo e a lista de classes em `models/`.
    * **Passo 5:** Carrega o modelo treinado e executa a função de reconhecimento em uma imagem de exemplo a partir de um URL.

---

## ✨ Melhorias Futuras

* **Aumentar o Dataset:** A prioridade número um para melhorar a precisão.
* **Aplicar Fine-Tuning:** Descongelar mais camadas da rede base (MobileNetV2) e continuar o treinamento com uma taxa de aprendizado baixa para especializar o modelo.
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