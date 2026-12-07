# Arquitetura do aplicativo

O **Flutter** compõe as telas com widgets Material. Na inicialização, `main.dart` chama `ConteudoService.carregar()`, que lê o arquivo JSON incluído nos assets, converte os dados nos modelos Dart e entrega o conteúdo à Home.

| Arquivo ou pasta | Responsabilidade |
|---|---|
| [lib/main.dart](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/main/lib/main.dart) | Inicialização, tema do app e montagem da Home |
| [lib/services/conteudo_service.dart](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/main/lib/services/conteudo_service.dart) | Leitura de `conteudo.json` pelo bundle do Flutter |
| [lib/models/conteudo.dart](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/main/lib/models/conteudo.dart) | Conversão do JSON em modelos da Home, páginas e equipe |
| [lib/pages](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/tree/main/lib/pages) | Home, Empresa, Jogo, Equipe, Créditos, visualizador PDF e abertura de links externos |
| [lib/widgets](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/tree/main/lib/widgets) e [lib/theme](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/tree/main/lib/theme) | Componentes reutilizáveis e cores do aplicativo |
| [assets/data/conteudo.json](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/main/assets/data/conteudo.json) | Textos, destinos, caminhos de imagens, referências e equipe |
| `assets/images`, `assets/documentation`  | Imagens e PDF acadêmico |

## Dependências usadas

| Pacote | Uso no projeto |
|---|---|
| `pdfrx` | Visualização do PDF incluído no app |
| `url_launcher` | Abertura de referências e site institucional externos |
| `web` | Download do PDF no Flutter Web |

As dependências e os assets estão no [pubspec.yaml](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/blob/main/pubspec.yaml). O escopo implementado é de consulta a conteúdo e documentação. A partida, as conquistas e o progresso do jogador são tratados no [projeto Unity](https://github.com/GustavoTM2/TCC_Acrossing_the_World/wiki).
