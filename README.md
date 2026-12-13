# Simulado de Inglês

Mini site de simulados de inglês no formato de prova (múltipla escolha), feito para um aluno de recuperação.
*Single-page quiz app for English exam practice: randomized questions and options, per-topic results and a guided review (structure, quick tip, explanation).*

## Recursos

- 56 questões de múltipla escolha: preposições, present perfect, simple past, present perfect × simple past (comparação), passiva, reported speech, second conditional, compound nouns e interpretação de texto
- Ordem das questões **e das alternativas** sorteada a cada tentativa
- Present perfect e simple past podem ser treinados separadamente ou em comparação
- Modos: simulado de 15 questões, todas as questões, treino por conteúdo e refazer só os erros
- Resultado com acertos por conteúdo
- Histórico das últimas 10 tentativas: dá para abrir cada uma e rever o resultado por conteúdo e todas as respostas
- Revisão dos erros em 3 passos: **estrutura**, **bizu** (como identificar rápido) e **por quê**
- Envio opcional do resultado por WhatsApp
- Funciona no celular, com tema claro e escuro

## Tecnologias

HTML, CSS e JavaScript puro, em um único arquivo, sem dependências nem servidor. O progresso e o histórico ficam no `localStorage` do navegador (nada vai para um servidor).

## Como usar

Abra a página publicada em GitHub Pages ou o `index.html` direto no navegador.

### Envio por WhatsApp

O botão abre o WhatsApp com o resultado pronto; a pessoa escolhe o contato. Nenhum número fica no código.

## Como adicionar questões

No `index.html`, cada questão é um item da lista `R`:

```js
["tópico", "enunciado", ["alt A","alt B","alt C","alt D"], índiceDaCorreta, "explicação", idDoTexto]
```

**Não reordene a lista:** o histórico guarda cada questão pela posição, então novas questões entram sempre no final.

O último campo só é usado nas questões de leitura (`1`, `2` ou `3`, que apontam para o texto em `TXS`). Os tópicos, com estrutura e bizu, ficam no objeto `T`.

## Ideias futuras

- Separar questões em um arquivo JSON
- Cronômetro opcional
- Botão para limpar o histórico
- Exportar o histórico
