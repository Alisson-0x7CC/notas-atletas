# Projeto de Média de Notas de Atletas

Este projeto foi desenvolvido como parte da primeira Certificação do curso **DEVstart**. O objetivo é calcular a "média válida" das notas de atletas, seguindo regras específicas de descarte.

## 🎯 Funcionalidades

O algoritmo implementado realiza as seguintes tarefas:
* Processa um array de objetos, onde cada objeto representa um atleta e seu histórico de notas.
* Para cada atleta, ordena suas notas em ordem crescente.
* Descarta a maior e a menor nota para o cálculo.
* Calcula a média das notas restantes.
* Exibe no console um resumo para cada atleta, contendo:
    * Nome do atleta
    * Notas originais obtidas
    * Média válida calculada

## 🚀 Tecnologias Utilizadas

* **JavaScript**
* **Node.js** (para execução do script)

## ⚙️ Como Executar o Projeto

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/Alisson-0x7CC/notas-atletas.git](https://github.com/Alisson-0x7CC/notas-atletas.git)
    ```

2.  **Navegue até o diretório do projeto:**
    ```bash
    cd notas-atletas
    ```

3.  **Execute o script:**
    ```bash
    node notas-atletas.js
    ```

## 🖥️ Exemplo de Saída no Console

Após a execução, a saída no console será semelhante a esta:

```
Atleta: Cesar Abascal
Notas Obtidas: 10,9.34,8.42,10,7.88
Média Válida: 9.25

Atleta: Fernando Puntel
Notas Obtidas: 8,10,10,7,9.33
Média Válida: 9.11

Atleta: Daiane Jelinsky
Notas Obtidas: 7,10,9.5,9.5,8
Média Válida: 9.00

Atleta: Bruno Castro
Notas Obtidas: 10,10,10,9,9.5
Média Válida: 9.83
```

## 🧠 Desafios e Aprendizados

Durante o desenvolvimento, aprofundei meus conhecimentos em métodos de array do JavaScript:

* **`Array.prototype.sort()`**: O principal desafio foi compreender que, para ordenar números, é necessário passar uma função de comparação (`(a, b) => a - b`). Sem ela, o método trata os números como strings e a ordenação fica incorreta.
* **`Array.prototype.reduce()`**: O aprendizado foi a utilização do parâmetro `initialValue` para definir o valor inicial do acumulador (o `0` no nosso caso). Isso garante que a soma funcione corretamente, mesmo que o array de notas computadas estivesse vazio.
* **Estruturas de Repetição**: A experiência prévia com o laço `for` em outras linguagens (C++) facilitou a implementação da iteração sobre o array de atletas.
