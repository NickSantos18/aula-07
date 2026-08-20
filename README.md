# 🏦 SENAI Bank

Simulador de banco digital em React Native (Expo), desenvolvido para a disciplina de Análise e Desenvolvimento de Sistemas (SENAI). Permite login, registro de receitas e despesas por categoria, acompanhamento de saldo em tempo real e consulta ao extrato com filtros e busca.

## Sobre o projeto

O app simula as funcionalidades essenciais de um banco digital: autenticação, dashboard com saldo, cadastro de movimentações e extrato completo. Nada é fixo no código — a lista de movimentações nasce vazia e só existe o que o usuário cadastra durante o uso, com saldo, receitas, despesas e contador sempre derivados dela.

## Telas

### 🔐 Login
E-mail e PIN de 4 dígitos, validados por regex (`paulo@gmail.com` / `1234` é o exemplo sugerido na própria tela). Não há backend — a validação é só de formato.

### 🏠 Dashboard
Tela inicial após o login, com:
- nome do cliente, extraído automaticamente do e-mail digitado;
- saldo disponível, total de receitas e de despesas;
- contador de movimentações;
- gráfico de barras com o resumo de despesas por categoria (construído só com `View`s, sem biblioteca de gráficos);
- as 5 movimentações mais recentes, com atalho para o extrato completo.

### ➕ Nova movimentação
Formulário com descrição, valor (aceita formato brasileiro, ex. `120,00`), tipo (Receita/Despesa) e categoria — 6 opções, cada uma com emoji e cor próprios: Alimentação, Transporte, Educação, Salário, Lazer, Outros. Tem botão para limpar os campos sem sair da tela.

### 📄 Extrato
Lista completa das movimentações, com busca por descrição e filtro por tipo (Todos / Receitas / Despesas). Cada item pode ser excluído, com confirmação.

## Regras de negócio

- **Saldo protegido** — uma despesa maior que o saldo disponível é recusada com a mensagem "Operação não permitida!".
- **Campos obrigatórios** — descrição não pode estar vazia; valor precisa ser um número maior que zero.
- **Exclusão com confirmação** — `window.confirm` na web, `Alert.alert` em nativo, antes de remover qualquer movimentação.
- **Estado derivado** — saldo, receitas, despesas, contador e resumo por categoria são todos calculados via `useMemo` a partir da lista `movements`; não existem contadores paralelos para manter sincronizados.

## Tecnologias

- [Expo](https://expo.dev/) ~54
- React 19.1 · React Native 0.81.5
- react-native-web (o mesmo código roda em iOS, Android e Web)

## Estrutura do projeto

```
senai-bank/
├── App.js                    # componente único com as 4 telas e toda a lógica
├── index.js                   # ponto de entrada (registerRootComponent)
├── app.json                   # configuração do Expo (nome, ícones, splash)
├── assets/                     # ícones e splash screen
├── LoginScreen (1).js         # tela de login alternativa, não conectada ao app (ver Observações)
├── docs/
│   └── evolucao-aula-4-1.md   # histórico da atividade "Evolução do SENAI Bank"
├── package.json
└── README.md
```

## Como executar

```bash
npm install

npm start        # abre o Expo Dev Tools / Metro bundler
npm run web       # roda direto no navegador
npm run android   # roda em emulador/dispositivo Android
npm run ios       # roda em emulador/dispositivo iOS
```

## Persistência de dados

Sem backend, os dados são salvos em `localStorage` **apenas na versão web** — as movimentações sobrevivem a um F5 da página. Na versão nativa (iOS/Android), os dados existem só em memória e se perdem ao fechar o app.

## Observações

- **`LoginScreen (1).js`** é um componente de referência, com validação de senha forte via regex (maiúscula, minúscula, número e caractere especial). Não está conectado ao app — a tela de login usada é a que já existe dentro do `App.js`.
- O histórico detalhado de uma atividade específica (bugs encontrados, correções, mapeamento dos requisitos pedidos e testes manuais realizados) está em [`docs/evolucao-aula-4-1.md`](docs/evolucao-aula-4-1.md).
