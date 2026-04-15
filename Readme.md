# 🌐 Real-Time Translator (Python + Tkinter)

## 🚀 Descrição

Aplicação desktop desenvolvida em Python que realiza tradução de texto em tempo real entre idiomas, utilizando interface gráfica com Tkinter e integração com API de tradução.

---

## 🧠 Problema resolvido

Permitir tradução rápida e contínua de textos digitados pelo usuário, sem necessidade de ações manuais como botões ou envio de formulário.

---

## 🛠 Tecnologias

* Python
* Tkinter (GUI)
* Googletrans (API de tradução)

---

## ⚙️ Funcionalidades

* Tradução automática em tempo real
* Interface gráfica leve e responsiva
* Seleção de idioma de destino
* Atualização dinâmica baseada em eventos de teclado

---

## 💡 Como funciona

* O sistema monitora alterações no campo de texto
* A cada alteração, aguarda 500ms
* Realiza a tradução automaticamente
* Atualiza o campo de saída

---

## ⚠️ Limitações técnicas

* A biblioteca `googletrans` pode apresentar inconsistências dependendo do tamanho do texto
* Para evitar erros, foi implementado controle de leitura do input utilizando `'end-1c'`
* Traduções muito longas podem ter perda de precisão

---

## ▶️ Como executar

```bash
pip install googletrans==4.0.0-rc1
python main.py
```

---

## 🎯 Objetivo do projeto

Aplicar conceitos de:

* Interface gráfica com Python
* Integração com APIs externas
* Programação orientada a eventos

---

## 📈 Melhorias futuras

* Suporte a múltiplos idiomas
* Melhor tratamento de erros da API
* Interface mais avançada
* Cache de traduções

---
