# Site-guia WordPress

URL da instalação avaliada: https://gustavoqrz.free.je/.

## Inventário da edição publicada

- Tema Twenty Twenty-Five.
- Página «Guia de gestão de projetos para WordPress» definida como página inicial em Configurações → Leitura.
- Página única com bloco HTML, estilos delimitados à página, sete etapas e menu por âncoras. O cabeçalho e o rodapé da página estão no bloco do guia.
- The SEO Framework configura a metadescrição e a URL canônica. WP Super Cache está configurado em modo simples. Limit Login Attempts Reloaded consta ativo. Consulte a matriz quanto ao que foi efetivamente verificado.

## Reprodução

1. Em uma instalação WordPress autorizada, crie uma página e cole o [bloco do editor WordPress](pagina-wordpress.html) no modo de código. Use os materiais da [edição em documento](https://docs.google.com/document/d/1BArHGc-73FQ0wBNAtbvC8oHD3oIA4Bbqc8uCu6rcOj8/edit).
2. Ajuste os seletores `body.page-id-6` para o ID da página criada, ou adote um template personalizado para o cabeçalho e rodapé. Configure essa página como inicial e atribua título, metadescrição e URL canônica correspondentes ao ambiente.
3. Confira os destinos do menu, a visibilidade de foco, a publicação e os metadados. Audite a URL pública com os dois perfis do Lighthouse.

Consulte o [registro técnico](https://docs.google.com/document/d/1Nxw0y0wa3Sd6VTFnyK-qOKrM45JwTTUlgGeCctqUs5E/edit) e a [matriz](../../resultados/matriz-site-guia.md). Este inventário descreve a configuração observada. O arquivo HTML foi obtido do editor da página publicada. Ele contém o bloco e seus estilos. Arquivos de servidor e dados da hospedagem não compõem este pacote.

## Edição web integral

A edição em documento 0.15 é a fonte do conteúdo técnico. O HTML contém as 55 seções e subseções, 33 tabelas, 16 quadros em destaque e 19 ocorrências de imagens. Os 16 arquivos únicos da pasta `imagens/` incluem as figuras, capturas, gráficos e o QR code. Em outra hospedagem, publique esses arquivos e ajuste o prefixo das URLs de imagem se necessário.

Conferência de publicação: todas as imagens carregaram e todos os atalhos internos do guia tiveram destino. [Relatório Lighthouse da edição integral](https://pagespeed.web.dev/analysis/https-gustavoqrz-free-je/9jci02cvc7lxun9qvt8wl1?form_factor=mobile), de 7 de dezembro de 2026.
