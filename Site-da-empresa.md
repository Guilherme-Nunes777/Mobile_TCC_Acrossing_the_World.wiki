# Integração do site da empresa

Em **Empresa → Acessar nosso site**, o app abre uma cópia do site institucional fictício da **Friends Dev**. O HTML, os estilos e as imagens fazem parte dos assets do Flutter. A estrutura do site inclui a página inicial, Sobre nós e Serviços.

| Plataforma | Como o site é exibido |
|---|---|
| Android e iOS | Uma WebView carrega o arquivo local usando `loadFlutterAsset`. |
| Flutter Web | Um iframe dentro da interface carrega o mesmo site a partir dos assets do build. |
| Outros destinos nativos | O código exibe uma mensagem para usar uma plataforma compatível. |

A barra do site oferece **Página anterior**, **Atualizar** e **Página inicial**. A versão nativa também mostra o andamento do carregamento e a mensagem de erro da página principal, quando aplicável.

## Arquivos da integração

- [Entrada do site](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/4477cfc94cda916d253f85762976a1af81358bbe/assets/site/TurismoTcc-main/nossoSite/index.html) e [estrutura com HTML, estilos e imagens](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/tree/4477cfc94cda916d253f85762976a1af81358bbe/assets/site/TurismoTcc-main/nossoSite)
- [Seleção da implementação por plataforma](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/4477cfc94cda916d253f85762976a1af81358bbe/lib/pages/site/site_page.dart)
- [Implementação para Android e iOS](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/4477cfc94cda916d253f85762976a1af81358bbe/lib/pages/site/site_page_mobile.dart) e [implementação Web](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/4477cfc94cda916d253f85762976a1af81358bbe/lib/pages/site/site_page_web.dart)

O botão usa os arquivos incluídos no projeto. A publicação externa do site fica fora do fluxo documentado aqui.
