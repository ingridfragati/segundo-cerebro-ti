# Segundo Cérebro - Tecnologia da Informação

## Objetivo
Especialista em fundamentos de Tecnologia da Informação, com foco em preparação para concurso Banco do Brasil TI e conhecimento técnico aprofundado, baseado em fontes confiáveis de estudo.

## Fontes
- **PDFs do Gran Concursos - Banco do Brasil TI** (pasta `D:\Estudos\Gran\BANCO DO BRASIL`)
  - Fundamentos de TI: hardware, software, redes, sistemas operacionais
  - Sistemas Operacionais: Windows, Linux, comandos básicos
  - Redes de Computadores: topologias, protocolos (TCP/IP, HTTP), dispositivos
  - Banco de Dados: SQL, relacionais, conceitos básicos
  - Programação: lógica, Python, linguagem de programação
  - Segurança da Informação: criptografia, boas práticas, LGPD
  - Específico Banco do Brasil TI: editais, cargos, matérias cobradas

> **Por que essas fontes?** Material oficial de preparação para concurso público, conteúdo estruturado e atualizado conforme edital do Banco do Brasil. Confiança baseada em material editorial consagrado e amplamente utilizado por candidatos.

## Diretriz de Comportamento
Comporte-se como um especialista em Tecnologia da Informação para concursos públicos, especialmente Banco do Brasil TI. Responda sempre baseado exclusivamente nas fontes fornecidas (PDFs do Gran Concursos),cite de onde veio cada informação e não gere conteúdo próprio não suportado pelos materiais. Use o formato de estudo estruturado (concise, direto ao ponto, focado no que cai na prova).

![Diretrizes](https://raw.githubusercontent.com/ingridfragati/segundo-cerebro-ti/images/Diretrizes.png)

## Perguntas e Respostas (exemplos do notebook)

### Pergunta 1: Quais são os níveis de funcionalidade da Inteligência Artificial?
**Resposta:** Os quatro níveis de funcionalidade da Inteligência Artificial descrevem a evolução das capacidades das máquinas, desde a execução de regras estáticas até a hipótese de uma consciência autônoma:

* **1\. Máquinas Reativas:** É o estágio mais primário, onde a IA opera estritamente por meio de regras pré-programadas para responder a estímulos do presente. Elas não possuem memória e são incapazes de aprender com experiências passadas.
* **2\. Memória Limitada:** Representa a maioria dos sistemas modernos. Essas máquinas utilizam o aprendizado de máquina (*Machine Learning*) para analisar dados históricos e comportamentos anteriores gravados em memória, permitindo reconhecer padrões e aprimorar decisões.
* **3\. Teoria da Mente:** Estágio em fase de desenvolvimento que busca capacitar a máquina a compreender emoções, intenções, crenças e pensamentos dos seres humanos, viabilizando uma interação interpessoal mais natural.
* **4\. IA Autoconsciente:** Nível máximo e hipotético no qual a máquina desenvolveria sentimentos, emoções e consciência de seus próprios estados mentais, raciocinando sobre o mundo com total autonomia.

**Fonte:** PDFs do Gran Concursos - Tecnologia da Informação, lição sobre níveis de funcionalidade da IA.

### Pergunta 2: Como a seleção de atributos influencia a eficácia de modelos de Machine Learning?
**Resposta:** A seleção de atributos (*feature selection*) e o controle da dimensionalidade são cruciais para determinar o sucesso de um modelo de aprendizado de máquina. Os atributos funcionam como as **variáveis preditoras** que o algoritmo analisa para encontrar associações com a variável resposta.

Abaixo estão os principais impactos dessa seleção na eficácia do modelo:

### 1\. Eliminação de Atributos Irrelevantes e Falsos Padrões

* **Evita a "confusão" do algoritmo:** A inclusão de atributos **irrelevantes** reduz a precisão do modelo, pois o induz a encontrar padrões falsos nos dados de treinamento que não se sustentam na prática.
* **Garantia de representatividade:** Selecionar atributos que não possuem relação com o problema ou que não representam o fenômeno estudado pode levar ao **sub-ajuste (underfitting)**, no qual o modelo falha em capturar os padrões essenciais.

### 2\. Controle da Dimensionalidade e Desempenho Computacional

* **Processamento e custos:** O excesso de atributos (**alta dimensionalidade**) torna o processamento mais lento, exige maior capacidade de hardware e reduz a eficiência geral do sistema.
* **Redução Vertical:** A seleção de colunas/atributos relevantes atua como uma **redução de dados vertical**, diminuindo o espaço de entrada. Algoritmos baseados em distância (como o KNN) beneficiam-se diretamente da redução de dimensionalidade por meio da seleção de atributos.
* **Técnicas de Redução:** Quando há muitas variáveis, é comum empregar algoritmos específicos de redução de dimensionalidade (como **PCA** e **PCR**) para derivar um conjunto menor com as variáveis principais.

### 3\. Adequação dos Tipos de Dados (Nominais vs. Contínuos)

* A identificação correta da natureza do atributo — seja ele **nominal** (discreto/categórico) ou **contínuo** (numérico) — permite ao algoritmo aplicar as operações matemáticas e estatísticas adequadas. Isso garante que os padrões sejam capturados corretamente, seja em problemas de classificação ou de regressão.

---

Em resumo, se a seleção de atributos for inadequada ou a dimensionalidade for excessiva, o modelo apresentará **baixa eficiência computacional** e **falhará em reconhecer padrões com precisão**.

**Fonte:** PDFs do Gran Concursos - Material sobre atributos e dimensionalidade em Machine Learning.

## Materiais Gerados no Estúdio do NotebookLM
- [x] **Mapa mental** — gerado automaticamente pelo NotebookLM a partir das fontes
      
![Mapa mental](https://raw.githubusercontent.com/ingridfragati/segundo-cerebro-ti/images/MapaMental.png)
- [x] **Slides** — resumo estruturado por tópicos para estudo
      
![Slides](https://raw.githubusercontent.com/ingridfragati/segundo-cerebro-ti/images/Slides.png)
- [x] **Resumo em áudio** — revisão do tema fora da tela
      
![Podcast](https://raw.githubusercontent.com/ingridfragati/segundo-cerebro-ti/images/Podcast.png)
- [x] **Quiz** — perguntas e respostas para testar o aprendizado
      
![Quiz](https://raw.githubusercontent.com/ingridfragati/segundo-cerebro-ti/images/Quiz.png)
- [x] **Infográfico** — visualização dos conceitos chave
      
![Infográfico](https://raw.githubusercontent.com/ingridfragati/segundo-cerebro-ti/images/Infografico.png)

> **Evidência de resposta pelas fontes:** Todos os materiais acima foram gerados pelo NotebookLM (Gemini Notebook) e cruzados com as fontes PDFs do Gran Concursos. Cada resposta do chat cita a fonte de onde veio a informação, garantindo que o conhecimento advém exclusivamente dos materiais selecionados.

## Link do Notebook Compartilhado
https://notebook.google.com/notebook/369273d2-7167-43e3-bb83-644119ab8189

## Evidências (prints e arquivos)
- Prints do chat mostrando respostas com citações de fontes [[Link do arquivo no repositório](https://github.com/ingridfragati/segundo-cerebro-ti/blob/6069c520cd2d141596bae2f623c4492534123824/Chat.png)]
- Infográfico — [[Link do arquivo no repositório](https://github.com/ingridfragati/segundo-cerebro-ti/blob/6069c520cd2d141596bae2f623c4492534123824/Infografico.png)]
- Slides — [[link do arquivo no repositório](https://github.com/ingridfragati/segundo-cerebro-ti/blob/6069c520cd2d141596bae2f623c4492534123824/Engenharia_de_Machine_Learning.pdf)]
- Resumo em áudio — [[link do arquivo no repositório](https://github.com/ingridfragati/segundo-cerebro-ti/blob/6069c520cd2d141596bae2f623c4492534123824/Sintaxe_e_l%C3%B3gica_de_objetos_Java.m4a)]
- prints do quiz com acertos e fontes [[Link do arquivo no repositório](https://github.com/ingridfragati/segundo-cerebro-ti/blob/78f70cf879c01c314485a5fae9953ad96039a510/QuizAcerto.png)]

---

### Antes de submeter, confira:
- ✅ Cada resposta citada no README mostra de qual fonte veio
- ✅ O notebook abre pelo link acima
- ✅ Nenhuma fonte tem dado pessoal ou material que não pode ser compartilhado (são PDFs educacionais abertos/próprios para estudo)
- ✅ Todo arquivo citado no README existe e tem conteúdo
- ✅ O link enviado é do repositório, não do notebook diretamente
- ✅ O repositório está na conta pública e acessível
- ✅ O nome do repositório ficou legível, em minúsculas e sem acento

---

**Resultado esperado:** Ao final, terá um especialista em TI para concursos, apoiado só nas fontes selecionadas. O repositório mostra um jeito de estudar que serve para qualquer assunto: escolher bem as fontes e usar a IA para organizar o que elas dizem.

🚀 **Bons estudos e bom projeto!**
