# Ranking de Jogadores com Árvore Binária de Busca em Java

Projeto desenvolvido para a disciplina de **Resolução de Problemas Estruturados em Computação**, com o objetivo de implementar um sistema simples de ranking de jogadores utilizando uma **Árvore Binária de Busca (ABB)** não balanceada, construída do zero em **Java**.

O trabalho permite inserir, buscar, remover e visualizar jogadores em uma árvore, utilizando o `ranking` como chave de ordenação e o `nickname` como informação principal exibida na interface gráfica.

## Integrantes

- Edmund Soares de Sousa
- Adrian Antonio de Souza Gomes

## Sobre o projeto

A proposta do projeto é criar uma estrutura de ranking de jogadores utilizando uma **Árvore Binária de Busca**. Cada jogador possui um `nickname` e um `ranking`, sendo o ranking utilizado para definir a posição do jogador dentro da árvore.

A árvore segue a regra tradicional vista em aula:

- rankings menores são inseridos à esquerda
- rankings maiores são inseridos à direita

Além disso, os dados iniciais dos jogadores são carregados a partir de um arquivo `.csv`, contendo as colunas `nickname` e `ranking`.

## Conceitos de POO aplicados

### Encapsulamento

Presente nas classes do projeto, principalmente na classe `Player`, que armazena os dados do jogador e utiliza métodos para acessar e manipular suas informações.

### Composição

A estrutura da árvore é formada por objetos conectados entre si. Cada `Node` possui um `Player` e referências para outros nós, formando a hierarquia da ABB.

### Recursividade

As principais operações da árvore foram implementadas de forma recursiva, conforme solicitado no enunciado. Isso inclui os métodos de inserção, busca e remoção.

## Estruturas utilizadas

O projeto foi desenvolvido com estruturas próprias, sem utilizar coleções prontas do Java para substituir a árvore. As principais classes obrigatórias são:

- `Player`
- `Node`
- `BinarySearch`

Cada uma dessas classes possui uma responsabilidade dentro da estrutura da ABB.

## Funcionamento da árvore

O programa carrega os jogadores a partir de um arquivo `.csv` e insere cada um na árvore na mesma ordem em que aparecem no arquivo.

Durante a execução:

1. o jogador é lido do arquivo ou informado manualmente
2. o ranking é usado como chave de ordenação
3. o jogador é comparado com os nós já existentes
4. rankings menores seguem para a esquerda
5. rankings maiores seguem para a direita
6. a inserção, busca ou remoção ocorre de forma recursiva
7. a árvore pode ser visualizada graficamente pela interface

A busca e a remoção são feitas pelo `nickname` do jogador. Como a árvore é ordenada pelo `ranking`, o sistema percorre a estrutura para localizar o jogador informado.

## Funcionalidades

O sistema possui as seguintes funcionalidades:

- carregar jogadores a partir de um arquivo `.csv`
- inserir jogadores manualmente
- buscar jogador pelo nickname
- remover jogador pelo nickname
- visualizar a árvore em uma interface gráfica
- exibir os nicknames dos jogadores nos nós da árvore

## Interface gráfica

A visualização da árvore é feita por meio de uma interface gráfica em Java. Cada nó da árvore exibe o `nickname` do jogador, permitindo observar de forma clara a hierarquia da ABB e a organização dos elementos à esquerda e à direita.

A interface tem como objetivo facilitar o entendimento visual da estrutura, mostrando como os jogadores são distribuídos dentro da árvore conforme seus rankings.

## Tecnologias utilizadas

- Java
- Java Swing
- Java AWT / Graphics
- Arquivo CSV
- Programação Orientada a Objetos
- Árvore Binária de Busca
- Recursividade

## Objetivo acadêmico

Este trabalho foi desenvolvido para demonstrar, na prática:

- implementação manual de uma Árvore Binária de Busca
- uso de ranking como chave de ordenação
- inserção, busca e remoção em estruturas hierárquicas
- aplicação de recursividade
- leitura de dados a partir de arquivo `.csv`
- visualização gráfica de uma estrutura de dados
- organização do código com boas práticas de orientação a objetos

## Observações

O projeto segue a proposta acadêmica de implementar uma ABB não balanceada, sem o uso de estruturas prontas do Java para substituir a árvore.

A ordem de inserção dos jogadores influencia diretamente no formato final da árvore, já que ela não realiza nenhum tipo de balanceamento automático.

## Como executar

1. Clone este repositório.
```bash
git clone [URL_DO_REPOSITORIO]
```
2. Abra o projeto em sua IDE Java de preferência.
3. Verifique se o arquivo `.csv` com os jogadores está disponível no projeto.
4. Execute a classe principal do projeto.
5. Após a execução, utilize as opções disponíveis para:

   - carregar jogadores;
   - inserir novos jogadores;
   - buscar jogadores;
   - remover jogadores;
   - visualizar a árvore graficamente.

## Exemplo de CSV

O arquivo `.csv` deve seguir uma estrutura semelhante a esta:

```csv
nickname,ranking
PlayerOne,50
DarkWolf,30
CyberFox,70
NinjaBR,20
```

## Licença

Projeto desenvolvido para fins acadêmicos.