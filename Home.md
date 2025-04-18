# KalaKal

## Visão Geral

KalaKal é um aplicativo de smartphone desenvolvido com [Expo](https://expo.dev/) e [TypeScript](https://www.typescriptlang.org/). Nosso objetivo é fornecer uma experiência de usuário intuitiva e de alto desempenho, aproveitando as melhores práticas de desenvolvimento mobile moderno.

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
4. Crie o .env.local na raiz do projeto:
```
 GOOGLE_MAPS_API_KEY="sua-chave-api"
```
> É necessária uma chave de API para o funcionamento dos mapas. Veja a documentação do Google [aqui](https://developers.google.com/maps/documentation/javascript/get-api-key?hl=pt-br).

3. Inicie o servidor de desenvolvimento:
   ```bash
   npx expo start
   # ou
   pnpm expo start
   ```

4. Abra o aplicativo no emulador ou dispositivo físico seguindo as instruções no terminal.

## Particularidades atuais
Dada a nova arquitetura do React Native, algumas bibliotecas não estão mais funcionando em versões mais recentes pelo Expo GO.

### Buildando o .APK localmente
É preciso antes de tudo instalar o SDKs necessários do Android Studio tanto no Windows quanto no Linux.

> ⚠️ No Expo atualmente só é possível buildar localmente arquivos ``.apk`` somente no Linux e MacOS. É possível configurar o WSL no Windows para realizar esse processo. É um processo bem chatinho mas caso queira realizá-lo sugiro ler esse [tutorial](https://dev.to/milic128/expo-build-with-windows-10n2).

A build de desenvolvimento que pode ser buildada localmente com o comando ``pnpm build-dev``.

Uma pasta ``/builds`` será criada com o ``.apk`` compilado, no qual deve ser instalado no dispositivo de testes. Também é possível utilizar um emulador.

### Buildando o .APK na infraestrutura da EAS
É possível realizar o build do ".apk" na nuvem da EAS, mas o plano grátis se tornou um pesadelo já que agora se há uma fila de tamanho variável antes de fato o processo de build ser iniciado.

Está tudo documentado [aqui](https://docs.expo.dev/develop/development-builds/create-a-build/).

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

- [Documentação do Expo](https://docs.expo.dev/)
- [Documentação do Expo Router](https://docs.expo.dev/routing/introduction/)
- [Documentação do TypeScript](https://www.typescriptlang.org/docs/)
- [Documentação do NativeWind](https://www.nativewind.dev/guides/getting-started)
- [Documentação do Gluestack UI](https://gluestack.io/ui/docs/overview/introduction)

## Licença

Este projeto está licenciado sob a [Licença MIT](./LICENSE).