# Simulado de Inglês

Mini site de simulados de inglês no formato de prova (múltipla escolha), feito para um aluno de recuperação.
*Single-page quiz app for English exam practice: randomized questions and options, per-topic results and a guided review (structure, quick tip, explanation).*

## Recursos

- 45 questões de múltipla escolha: preposições, present perfect × simple past, passiva, reported speech, second conditional, compound nouns e interpretação de texto
- Ordem das questões **e das alternativas** sorteada a cada tentativa
- Modos: simulado de 15 questões, todas as questões, treino por conteúdo e refazer só os erros
- Resultado com acertos por conteúdo e histórico das últimas tentativas
- Revisão dos erros em 3 passos: **estrutura**, **bizu** (como identificar rápido) e **por quê**
- Envio opcional do resultado por WhatsApp
- Funciona no celular, com tema claro e escuro

## Tecnologias

HTML, CSS e JavaScript puro, em um único arquivo, sem dependências nem servidor. O progresso fica no `localStorage` do navegador.

## Como usar

Abra a página publicada em GitHub Pages ou o `index.html` direto no navegador.

### Envio por WhatsApp

O número não fica no código. Para ativar o botão, abra a página com o parâmetro `wa` (DDI + DDD + número, só dígitos):

```
https://SEU-USUARIO.github.io/simulado-ingles/?wa=5521999999999
```

Sem o parâmetro, o botão não aparece.

## Como adicionar questões

No `index.html`, cada questão é um item da lista `R`:

```js
["tópico", "enunciado", ["alt A","alt B","alt C","alt D"], índiceDaCorreta, "explicação", idDoTexto]
```

O último campo só é usado nas questões de leitura (`1`, `2` ou `3`, que apontam para o texto em `TXS`). Os tópicos, com estrutura e bizu, ficam no objeto `T`.

## Ideias futuras

- Separar questões em um arquivo JSON
- Cronômetro opcional
- Exportar o histórico
