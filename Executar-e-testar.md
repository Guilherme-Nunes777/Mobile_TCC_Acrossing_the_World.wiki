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
| **Empresa** | Abrir Empresa dentro do app; selecionar **Acessar nosso site** e conferir a abertura no navegador externo. |
| **Jogo** | Abrir os quatro destinos e conferir personagens, objetos e etapas de exploração. |
| **Equipe** | Conferir os quatro cartões e suas funções. |
| **Créditos** | Abrir uma referência externa e conferir a visualização do PDF no app ou o download na Web. |

## Verificações do repositório

Use `flutter analyze` para análise estática e `flutter test` para rodar os testes da pasta [test](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/tree/main/test). O repositório contém testes da tela inicial, da galeria e da navegação externa da página Empresa.

O relatório registra quatro testes aprovados e análise estática sem problemas em 03/12/2026; o site externo foi observado na versão web em 06/12. A execução em dispositivos físicos, a validação integral do PDF e a geração de pacote não foram confirmadas nesta revisão.
