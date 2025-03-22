# KalaKal

## Visão Geral

KalaKal é um aplicativo de smartphone desenvolvido com [[Expo](https://expo.dev/)](https://expo.dev/) e [[TypeScript](https://www.typescriptlang.org/)](https://www.typescriptlang.org/). Nosso objetivo é fornecer uma experiência de usuário intuitiva e de alto desempenho, aproveitando as melhores práticas de desenvolvimento mobile moderno.

## Tecnologias Principais

- **Expo**: Framework para desenvolvimento React Native que simplifica o processo de criação de aplicativos nativos para iOS e Android
- **TypeScript**: Superset de JavaScript que adiciona tipagem estática, melhorando a qualidade do código e a experiência de desenvolvimento
- **React Native**: Framework para desenvolvimento de aplicativos nativos utilizando React
- **Tailwind CSS**: Utilizado para estilização através do pacote nativewind
- **Gluestack UI**: Biblioteca de componentes para React Native

## Estrutura do Projeto

```
KalaKal/
├── .expo/               # Configurações e cache do Expo
├── .vscode/             # Configurações do VS Code
├── android/             # Arquivos específicos para a plataforma Android
├── app/                 # Núcleo da aplicação e rotas com suas views e layouts
├── assets/              # Recursos estáticos
├── commons/             # Código compartilhado
├── node_modules/        # Dependências instaladas (gerenciadas por npm/yarn)
├── .gitignore           # Arquivos e diretórios ignorados pelo Git
├── .npmrc               # Configurações do npm
├── app.json             # Configuração principal do Expo
├── babel.config.js      # Configuração do Babel
├── eas.json             # Configuração do Expo Application Services
├── expo-env.d.ts        # Definições de tipos para o ambiente Expo
├── global.css           # Estilos globais
├── gluestack-ui.config.json # Configuração do Gluestack UI
├── metro.config.js      # Configuração do bundler Metro
├── nativewind-env.d.ts  # Definições de tipos para o NativeWind
├── package-lock.json    # Versões exatas das dependências (npm)
├── package.json         # Dependências e scripts do projeto
├── pnpm-lock.yaml       # Versões exatas das dependências (pnpm)
├── README.md            # Documentação principal do projeto
├── tailwind.config.js   # Configuração do Tailwind CSS
└── tsconfig.json        # Configuração do TypeScript
```

## Configuração do Ambiente de Desenvolvimento

### Pré-requisitos

- Node.js (versão 16.x ou superior)
- npm, yarn ou pnpm (o projeto usa pnpm conforme indicado pela presença do arquivo pnpm-lock.yaml)
- Expo CLI
- Emulador iOS/Android ou dispositivo físico para teste
- VS Code (recomendado, já que há configurações específicas na pasta .vscode)

### Primeiros Passos

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/KalaKal.git
   cd KalaKal
   ```

2. Instale as dependências:
   ```bash
   pnpm install
   # ou
   npm install
   # ou
   yarn install
   ```

3. Inicie o servidor de desenvolvimento:
   ```bash
   npx expo start
   # ou
   pnpm expo start
   ```

4. Abra o aplicativo no emulador ou dispositivo físico seguindo as instruções no terminal.

## Características do Projeto

- **Estrutura baseada em Expo Router**: Utilizamos o sistema de roteamento baseado em arquivos do Expo
- **Autenticação**: Implementada na pasta `app/auth`
- **Interface para Leishmaniose**: Funcionalidades específicas para informações sobre leishmaniose
- **Estilos com NativeWind**: Utilizamos Tailwind CSS adaptado para React Native através do NativeWind
- **Componentes UI**: Gluestack UI para componentes de interface consistentes

## Convenções de Código

- Utilizamos TypeScript para tipagem estática
- Seguimos o padrão de arquitetura baseada em rotas do Expo Router
- Mantemos componentes reutilizáveis na pasta `commons/components`
- Utilizamos classes Tailwind para estilização através do NativeWind

## Links Úteis

- [[Documentação do Expo](https://docs.expo.dev/)](https://docs.expo.dev/)
- [[Documentação do Expo Router](https://docs.expo.dev/routing/introduction/)](https://docs.expo.dev/routing/introduction/)
- [[Documentação do TypeScript](https://www.typescriptlang.org/docs/)](https://www.typescriptlang.org/docs/)
- [[Documentação do NativeWind](https://www.nativewind.dev/guides/getting-started)](https://www.nativewind.dev/guides/getting-started)
- [[Documentação do Gluestack UI](https://gluestack.io/ui/docs/overview/introduction)](https://gluestack.io/ui/docs/overview/introduction)

## Roadmap

- [x] Configuração inicial do projeto
- [x] Implementação da estrutura de navegação com Expo Router
- [x] Configuração de autenticação
- [ ] Desenvolvimento completo das funcionalidades de leishmaniose
- [ ] Testes automatizados
- [ ] Preparação para lançamento na App Store e Google Play

## Licença

Este projeto está licenciado sob a [[Licença MIT](https://claude.ai/chat/LICENSE)](./LICENSE).