# Bugs e melhorias — Mobile Flutter

**Período: 02 a 07/12/2026.** Registro baseado no relatório de Bugs e Melhorias do TCC e no histórico da branch main. Os IDs correspondem ao relatório conjunto; apenas os registros do Mobile aparecem aqui.

## Bugs corrigidos

| ID | Problema | Solução | Validação |
|---|---|---|---|
| BUG-03 | Site institucional incorporado ao aplicativo | Substituição da rota SitePage e WebView/iframe por url_launcher com LaunchMode.externalApplication e webOnlyWindowName: _blank; validação HTTPS e tratamento de falhas. | Análise estática e teste automatizado aprovados. |
| BUG-04 | Endereço do site indisponível ou intermediado | Publicação do site na Vercel e configuração de empresa.linkOficial no JSON para https://friendsdev-tcc.vercel.app/. | Hospedagem e respostas HTTP verificadas no relatório; abertura em navegador externo confirmada na versão web. |
| BUG-05 | Botão Empresa desviava diretamente para o navegador | Preservação da navegação para EmpresaPage; apenas o botão Acessar nosso site, dentro de Quem somos, abre a página externa. | Teste automatizado aprovado e fluxo observado na versão web em 06/12. |

## Melhorias implementadas

| ID | Melhoria | Implementação |
|---|---|---|
| MEL-03 | Limpeza de arquivos gerados e organização do repositório | Remoção de artefatos de desenvolvimento versionados (Library, .dart_tool, build, Logs e UserSettings), recursos do site incorporado e dependências obsoletas. Mantidos os arquivos necessários do Flutter. A remoção não reescreve o histórico anterior do Git. |

## Evidências e versões

- [8c51cde — atualização do site externo e limpeza do repositório](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/commit/8c51cde), 03/12/2026.
- [b4e9990 — marcador de atualização da navegação externa](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/commit/b4e9990), sem alterações de arquivos.
- O relatório registra flutter analyze sem problemas e quatro testes aprovados em 03/12, incluindo a navegação com url_launcher simulado.
- Em 06/12, a aba Empresa permaneceu no aplicativo e o botão abriu o site em nova aba no Microsoft Edge. Não há confirmação de testes físicos em Android/iOS ou de todos os links do site.

## Arquivos relevantes

- [empresa_page.dart](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/main/lib/pages/empresa_page.dart)
- [conteudo.json](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/main/assets/data/conteudo.json)
- [pubspec.yaml](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/main/pubspec.yaml)
- [empresa_navegacao_test.dart](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/main/test/empresa_navegacao_test.dart)

O aplicativo permanece informativo: descreve o funcionamento das fases para o público. Raycast, física e outros sistemas de jogabilidade pertencem à [Wiki do jogo](https://github.com/GustavoTM2/TCC_Acrossing_the_World/wiki/Bugs-e-Melhorias), sem exigir alteração no Mobile.
