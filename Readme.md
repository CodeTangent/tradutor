# Task Copillot – Tradutor Simples Inglês/Português

## Visão Geral
Projeto de tradução desenvolvido com Python e Tkinter. Este programa permite traduzir textos entre inglês e português, de forma prática e simples, sem a complexidade de um tradutor completo.

O objetivo principal é exercitar conceitos de GUI, integração com APIs externas e manipulação de textos.

## Funcionalidades
- Tradução de texto do usuário entre inglês e português usando `googletrans`  
- Interface gráfica construída com Tkinter  
- Atualização automática da tradução a cada digitação  
- Seleção de idioma de destino via combobox  
- Área de entrada de texto e área de saída para tradução  

## Estrutura do Código
- `text_input` – campo para digitar o texto a ser traduzido  
- `text_output` – campo onde é exibida a tradução  
- `pick_language` – combobox para selecionar o idioma de destino  
- `translate()` – função principal que realiza a tradução  
- `on_text_change()` – função que verifica alterações no campo de entrada e atualiza a tradução automaticamente  

## Observações
- Algumas funções extras (como botão para limpar o texto e seleção automática do idioma) foram removidas, mas estão salvas no arquivo `functions_removed.txt` para referência futura.  
- Este é um projeto de aprendizado e serve como base para evoluções futuras, como suporte a mais idiomas ou melhorias na interface.  

## Conceitos Aplicados
- Python com Tkinter para GUI  
- Integração com API externa (`googletrans`)  
- Manipulação de textos e eventos de interface  
- Programação orientada a eventos (bind de teclas para atualização automática)  

## Como Usar
1. Abra o programa com Python 3.x instalado.  
2. Digite o texto que deseja traduzir no campo superior.  
3. Selecione o idioma de destino (English ou Portuguese).  
4. A tradução aparecerá automaticamente no campo inferior.  
