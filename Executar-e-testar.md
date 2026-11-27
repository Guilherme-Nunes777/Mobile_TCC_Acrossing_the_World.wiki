# Executar e testar o Mobile

## Abrir o projeto

Com o **Flutter SDK** instalado, execute a partir da pasta que contém `pubspec.yaml`.

```sh
git clone https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World.git
cd Mobile_TCC_Acrossing_the_World
flutter pub get
flutter devices
```

Para o navegador, use `flutter run -d chrome`. Para Android, inicie um emulador ou conecte um aparelho e use `flutter run -d <id-do-dispositivo>` com o identificador de `flutter devices`.

## Roteiro de demonstração

| Etapa | Resultado a conferir |
|---|---|
| **Home** | Navegar pelas quatro imagens e abrir Empresa, Jogo, Equipe e Créditos. |
| **Empresa** | Abrir **Acessar nosso site**, navegar pelas páginas e voltar à Home do app. |
| **Jogo** | Abrir os quatro destinos e conferir personagens, objetos e etapas de exploração. |
| **Equipe** | Conferir os quatro cartões e suas funções. |
| **Créditos** | Abrir uma referência externa e conferir a visualização do PDF no app ou o download na Web. |

## Verificações do repositório

Use `flutter analyze` para análise estática e `flutter test` para rodar os testes da pasta [test](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/tree/4477cfc94cda916d253f85762976a1af81358bbe/test). O repositório contém um teste da tela inicial e um arquivo de testes da galeria.

Esta revisão da wiki foi feita por leitura do código e dos assets. A execução em dispositivo, a abertura do site e do PDF e a geração de pacote continuam pendentes de validação nesta revisão.
