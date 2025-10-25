# 💬 Desafio Azure AI — Speech Studio e Language Studio

Este repositório foi criado como parte do desafio prático proposto no laboratório de **IA Generativa com Azure OpenAI**, com foco nas ferramentas **Azure Speech Studio** e **Azure Language Studio**.  
O objetivo deste exercício é explorar, na prática, os recursos de **análise de fala e linguagem natural**, entendendo como essas ferramentas podem ser aplicadas em soluções reais baseadas em inteligência artificial.

---

## 🎯 Objetivos do Desafio

- Aplicar conceitos de **IA de voz e linguagem** no Azure;
- Praticar o uso do **Speech Studio** (transcrição e síntese de fala);
- Praticar o uso do **Language Studio** (análise de texto e sentimento);
- Documentar o processo técnico e os resultados obtidos;
- Utilizar o **GitHub** para registrar e compartilhar o aprendizado.

---

## 🧩 Ferramentas Utilizadas

- **Azure Speech Studio** → Conversão de fala em texto, tradução e síntese de voz.  
- **Azure Language Studio** → Análise de sentimentos, extração de palavras-chave e classificação de texto.  
- **GitHub** → Organização e documentação do projeto.  
- **Markdown (.md)** → Linguagem usada para formatar este README.  

---

## 🗣️ Etapas Realizadas no Speech Studio

### 1. Criação do recurso Speech
No portal do Azure, foi criado um **recurso de Fala (Speech)**, configurado com:
- Região: *Brazil South (São Paulo)*  
- Nível de preço: *Free (F0)*  

### 2. Conversão de Fala em Texto (Speech to Text)
Utilizando o **Speech Studio**, foi feito o upload de um pequeno áudio de teste.  
O serviço transcreveu a fala automaticamente, demonstrando o uso de modelos de reconhecimento de voz.

**Resultado observado:**
- O modelo foi capaz de identificar pausas e entonações;
- A precisão foi alta, mesmo com pequenas variações na voz.

### 3. Síntese de Texto em Fala (Text to Speech)
Foi testada a conversão de um texto curto em áudio, escolhendo uma voz neural em português.

**Resultado observado:**
- A voz neural gerada tem entonação natural e pausas adequadas;
- É possível ajustar velocidade, gênero e idioma da voz.

---

## 🧠 Etapas Realizadas no Language Studio

### 1. Criação do recurso Language
No portal do Azure, foi criado um **recurso Language** com as seguintes configurações:
- Região: *Brazil South*  
- Nível de preço: *Free (F0)*  

### 2. Análise de Sentimentos e Opiniões
Um texto foi submetido ao **Language Studio** para análise de sentimentos.

**Exemplo de texto:**
> "O serviço foi excelente, mas o atendimento demorou um pouco."

**Resultado:**
- Sentimento geral: *Neutro / Positivo*  
- Análise detalhada:
  - Frase 1: positiva (elogio ao serviço)
  - Frase 2: negativa (crítica à demora)

### 3. Extração de Palavras-Chave
O mesmo texto foi usado para testar a extração automática de **palavras-chave**.

**Resultado:**
- Palavras destacadas: *serviço*, *atendimento*, *demorou*  
- O modelo identifica termos relevantes de forma contextual.

---

## 📊 Insights e Aprendizados

Durante a prática com as ferramentas, foi possível perceber que:

- A **IA de fala** do Azure é altamente precisa, mesmo com sotaques regionais;
- O **Language Studio** é uma ferramenta poderosa para **análise de sentimentos e classificação de texto**;
- É possível integrar essas APIs em aplicações reais com poucos passos, usando SDKs do Azure (C#, Python, Node.js);
- A documentação oficial do Azure facilita a **reprodução e automação** desses testes via código.

---

## 📁 Estrutura do Repositório


---

## 🔗 Recursos Oficiais

- [Speech Studio - Documentação Oficial](https://learn.microsoft.com/azure/ai-services/speech-service/)
- [Language Studio - Documentação Oficial](https://learn.microsoft.com/azure/ai-services/language-service/)
- [Laboratório: Explore Speech Studio (Microsoft Learn)](https://learn.microsoft.com/training/modules/explore-azure-ai-speech/)
- [Laboratório: Analyze text with Language Studio (Microsoft Learn)](https://learn.microsoft.com/training/modules/analyze-text-with-language-studio/)
- [Guia de Markdown no GitHub](https://guides.github.com/features/mastering-markdown/)

---

## 👨‍💻 Autor

**Marcelo Augusto**  
📍 Estudante e entusiasta de tecnologia e inteligência artificial  
🔗 [GitHub](https://github.com/Marcelo-A-O-S) | [LinkedIn](https://www.linkedin.com/in/marcelo-augusto) | [Instagram](https://www.instagram.com/marceloaugusto.dev)

---

🧩 *Este repositório foi desenvolvido com o objetivo de documentar a prática do uso das ferramentas de IA de fala e linguagem do Microsoft Azure, conforme proposto no laboratório de IA generativa.*