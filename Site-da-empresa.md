# Integração do site da empresa

O botão **Empresa** na Home abre a página de informações da Friends Dev no próprio aplicativo. Dentro de **Quem somos**, o botão **Acessar nosso site** abre o site institucional publicado na Vercel: https://friendsdev-tcc.vercel.app/.

| Plataforma | Como o site é aberto |
|---|---|
| Android e iOS | O aplicativo solicita a abertura externa pelo url_launcher. |
| Flutter Web | O site é aberto em uma nova aba do navegador (_blank). |

A URL HTTPS é configurada em empresa.linkOficial no JSON. Se o endereço for inválido ou a abertura falhar, o app exibe uma mensagem e permanece na página Empresa. Não há WebView nem iframe para o site.

## Arquivos

- [empresa_page.dart](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/main/lib/pages/empresa_page.dart)
- [conteudo.json](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/main/assets/data/conteudo.json)
- [pubspec.yaml](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/main/pubspec.yaml)

O fluxo web foi observado em 06/12/2026; a execução em aparelhos Android/iOS não foi confirmada. Consulte [Bugs e melhorias](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/wiki/Bugs-e-Melhorias).
