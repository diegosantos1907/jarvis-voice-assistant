# Jarvis Voice Assistant 🤖

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]
(https://colab.research.google.com/github/diegosantos1907/jarvis-voice-assistant/blob/main/jarvis_voice_assistant.ipynb)

![Python](https://img.shields.io/badge/Python-3.10-blue)
![OpenAI](https://img.shields.io/badge/OpenAI-API-green)
![Whisper](https://img.shields.io/badge/Whisper-SpeechToText-purple)
![gTTS](https://img.shields.io/badge/gTTS-TextToSpeech-orange)
![Google Colab](https://img.shields.io/badge/Google-Colab-yellow)

Assistente de voz desenvolvido em Python utilizando **Whisper**, **ChatGPT** e **Google Text-to-Speech (gTTS)**.

O projeto permite conversar com um assistente de inteligência artificial por voz diretamente no Google Colab.

---

## Tecnologias utilizadas

- Python
- OpenAI Whisper (Speech-to-Text)
- OpenAI ChatGPT API
- Google Text-to-Speech (gTTS)
- Google Colab
- JavaScript (captura de áudio no navegador)

---

## Como funciona

O fluxo do assistente é:

1️⃣ Usuário grava áudio pelo microfone  
2️⃣ Whisper converte voz em texto  
3️⃣ Texto é enviado para o ChatGPT  
4️⃣ ChatGPT gera uma resposta  
5️⃣ gTTS transforma a resposta em áudio  
6️⃣ O assistente responde por voz

---

## Demonstração do fluxo

Usuário fala:

```
Quem descobriu o Brasil?
```

Assistente responde:

```
O Brasil foi descoberto por Pedro Álvares Cabral em 22 de abril de 1500.
```

---

## Como executar

1. Abra o notebook no Google Colab
2. Instale as dependências:

```python
!pip install openai
!pip install git+https://github.com/openai/whisper.git
!pip install gTTS
```

3. Configure sua chave da OpenAI
4. Execute o notebook

---

## Estrutura do projeto

```
jarvis-voice-assistant
│
├── jarvis_voice_assistant.ipynb
└── README.md
```

---

## Possíveis melhorias futuras

- Interface gráfica
- Ativação por palavra-chave
- Versão desktop
- Integração com APIs externas
- Memória de conversas

---

## Autor

Diego Santos

