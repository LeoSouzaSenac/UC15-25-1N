# Trabalho em Duplas — Pokégotchi em React Native

## Objetivo

Desenvolver, em duplas, um aplicativo em **React Native com Expo** inspirado em um **Tamagotchi de Pokémon**.

O aplicativo deverá permitir que o usuário escolha um Pokémon inicial, cuide dele por meio de diferentes ações e acompanhe seus atributos ao longo do tempo.

O trabalho tem como principal objetivo praticar:

- criação de interfaces em React Native;
- componentização;
- uso do `useState`;
- uso do `useEffect`;
- consumo de API com `fetch`;
- atualização de dados em tempo real;
- organização de projetos React Native;
- estilização com React Native Paper.

---

## Regras gerais

- O trabalho deverá ser realizado **em duplas**.
- O projeto deverá utilizar **React Native com Expo**.
- A interface deverá utilizar **React Native Paper**, podendo e devendo receber estilização própria.
- O projeto deverá consumir a **PokéAPI** para obter informações e imagens dos Pokémon.
- Os únicos hooks permitidos são:
  - `useState`
  - `useEffect`
- Não utilizar outros hooks, como `useContext`, `useRef`, `useMemo`, `useCallback` ou hooks personalizados.
- Não é necessário desenvolver backend.
- O projeto deverá estar organizado em arquivos e pastas, evitando concentrar toda a aplicação dentro do `App.tsx`.

---

# Funcionalidades obrigatórias

## 1. Escolha do Pokémon inicial

Ao iniciar o aplicativo, o usuário deverá escolher entre pelo menos três Pokémon iniciais.

Exemplo:

- Bulbasaur
- Charmander
- Squirtle

Cada opção deverá apresentar, no mínimo:

- nome;
- imagem;
- alguma informação obtida da PokéAPI.

Após a escolha, o usuário deverá ser direcionado para a tela principal do jogo.

---

## 2. Tela principal do Pokémon

A tela principal deverá apresentar o Pokémon escolhido e suas principais informações.

Exibir:

- nome;
- imagem;
- número da Pokédex;
- tipo;
- nível;
- experiência.

A aparência da tela deverá ser inspirada no universo Pokémon.

---

## 3. Sistema de atributos

O Pokémon deverá possuir pelo menos os seguintes atributos:

- fome;
- felicidade;
- energia;
- higiene.

Cada atributo deverá possuir um valor entre **0 e 100**.

Os valores deverão ser exibidos visualmente por meio de barras de progresso, indicadores ou outro componente semelhante.

---

## 4. Passagem do tempo

Os atributos do Pokémon deverão mudar automaticamente com o passar do tempo.

Exemplo:

- a fome aumenta;
- a energia diminui;
- a felicidade diminui;
- a higiene diminui.

Essa lógica deverá ser implementada utilizando `useEffect`.

---

## 5. Ações do jogador

O jogador deverá possuir, no mínimo, as seguintes ações:

### Alimentar

Deve diminuir a fome do Pokémon.

### Brincar

Deve aumentar a felicidade, mas pode consumir energia e aumentar a fome.

### Dormir

Deve recuperar energia.

### Limpar

Deve aumentar a higiene.

### Treinar

Deve conceder experiência ao Pokémon, mas também consumir energia e aumentar a fome.

As ações devem alterar os atributos de maneira coerente.

---

## 6. Mensagens de estado

O aplicativo deverá informar ao usuário como o Pokémon está se sentindo.

Exemplos:

- "Estou com fome!"
- "Estou cansado."
- "Preciso de um banho."
- "Estou triste."
- "Estou ótimo!"

A mensagem deverá mudar de acordo com os valores dos atributos.

---

## 7. Sistema de experiência e nível

O Pokémon deverá ganhar experiência ao realizar determinadas ações.

Ao atingir a quantidade necessária de experiência:

- o nível deverá aumentar;
- a experiência deverá ser reiniciada ou recalculada;
- uma mensagem deverá informar que o Pokémon subiu de nível.

---

## 8. Evolução

O Pokémon deverá evoluir quando atingir o nível necessário.

Exemplos:

### Bulbasaur

- Bulbasaur → Ivysaur no nível 16
- Ivysaur → Venusaur no nível 32

### Charmander

- Charmander → Charmeleon no nível 16
- Charmeleon → Charizard no nível 36

### Squirtle

- Squirtle → Wartortle no nível 16
- Wartortle → Blastoise no nível 36

Ao evoluir:

- o nome deverá mudar;
- a imagem deverá mudar;
- as informações do novo Pokémon deverão ser atualizadas utilizando a PokéAPI;
- o usuário deverá receber uma mensagem indicando a evolução.

---

# PokéAPI

Utilizar a PokéAPI:

```text
https://pokeapi.co/api/v2/
```

Exemplo de consulta:

```text
https://pokeapi.co/api/v2/pokemon/pikachu
```

O consumo da API deverá ser feito utilizando `fetch`.

Exemplo:

```tsx
const resposta = await fetch(
  "https://pokeapi.co/api/v2/pokemon/pikachu"
)

const dados = await resposta.json()
```

---

# Organização do projeto

O projeto deverá possuir uma estrutura organizada.

Exemplo:

```text
src/
├── components/
├── pages/
├── services/
├── data/
├── styles/
├── types/
└── utils/
```

Sugestão de responsabilidades:

### `components`

Componentes reutilizáveis da interface.

Exemplos:

- botão de ação;
- barra de atributo;
- card do Pokémon.

### `pages`

Telas principais da aplicação.

Exemplos:

- seleção do Pokémon;
- tela principal do jogo.

### `services`

Funções responsáveis pelo acesso à PokéAPI.

### `data`

Dados fixos utilizados pelo jogo.

### `styles`

Arquivos de estilização.

### `types`

Interfaces e tipos TypeScript.

### `utils`

Funções auxiliares.

---

# Interface

A aplicação deverá possuir uma identidade visual própria inspirada em Pokémon.

Não será considerado suficiente utilizar apenas os componentes padrão do React Native Paper sem personalização.

A interface deverá possuir:

- cores coerentes;
- espaçamento adequado;
- organização visual;
- botões estilizados;
- cards;
- barras de progresso;
- boa legibilidade;
- adaptação adequada à tela do celular.

---

# Componentização

Evitem colocar toda a aplicação dentro do `App.tsx`.

O projeto deverá possuir componentes reutilizáveis sempre que fizer sentido.

Exemplos:

```text
StatBar
ActionButton
PokemonCard
```

O `App.tsx` deverá permanecer o mais simples possível.

---

# Comentários

O código deverá possuir comentários explicando principalmente:

- estados importantes;
- `useEffect`;
- funcionamento da passagem do tempo;
- consumo da API;
- sistema de experiência;
- sistema de evolução;
- funções cuja lógica não seja imediatamente óbvia.

Não é necessário comentar cada linha do código.

Os comentários devem ajudar outro desenvolvedor a compreender a lógica da aplicação.

---

# Restrições

Não utilizar:

- backend;
- banco de dados;
- `useContext`;
- `useRef`;
- `useMemo`;
- `useCallback`;
- hooks personalizados.

Os únicos hooks permitidos são:

```tsx
useState
useEffect
```

---

# Diferenciais

Os itens abaixo não são obrigatórios, mas podem melhorar o projeto:

- mais Pokémon disponíveis;
- Pokémon escolhidos aleatoriamente;
- diferentes alimentos;
- diferentes brincadeiras;
- animações;
- mudança visual conforme o humor do Pokémon;
- efeitos sonoros;
- diferentes tipos de treinamento;
- sistema de moedas;
- loja;
- ataques do Pokémon;
- Pokédex;
- tela de informações;
- eventos aleatórios;
- interface responsiva para web.

Os diferenciais não substituem os requisitos obrigatórios.

---

# Critérios de avaliação

Serão considerados:

1. funcionamento geral da aplicação;
2. uso correto de `useState`;
3. uso correto de `useEffect`;
4. consumo correto da PokéAPI;
5. funcionamento dos atributos;
6. passagem do tempo;
7. funcionamento das ações;
8. sistema de experiência e nível;
9. sistema de evolução;
10. componentização;
11. organização das pastas e arquivos;
12. qualidade e legibilidade do código;
13. comentários;
14. qualidade visual da interface;
15. participação dos dois integrantes da dupla.

---

# Entrega

A dupla deverá entregar o projeto completo.

Não enviar a pasta:

```text
node_modules
```

O projeto deverá executar após:

```bash
npm install
```

e:

```bash
npx expo start
```

Cada integrante da dupla deverá compreender o funcionamento do projeto e estar preparado para explicar o código desenvolvido.
