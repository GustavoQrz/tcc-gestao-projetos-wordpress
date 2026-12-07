# Publicação e verificação da edição web do guia

A edição web foi publicada em [Guia de gestão de projetos para WordPress](https://gustavoqrz.free.je/guia-de-gestao-de-projetos-para-wordpress/). A [edição em documento](https://docs.google.com/document/d/1BArHGc-73FQ0wBNAtbvC8oHD3oIA4Bbqc8uCu6rcOj8/edit) contém a fundamentação e os procedimentos detalhados.

## Decisões e execução

- A edição web foi organizada em uma página WordPress, com sete etapas e navegação interna por âncoras.
- O conteúdo foi inserido com blocos nativos de título e parágrafo. Foram incluídos modelos breves de requisitos, decisões, testes e entrega, além de referências à edição em documento e ao repositório.
- O Codex operou o painel WordPress pelo navegador usando a sessão administrativa existente. A validação da conexão MCP não compõe este registro.

## Verificações observadas

| Verificação | Resultado observado |
| --- | --- |
| Estado da página | O editor exibiu a confirmação «Página publicada» e o status «Publicado». |
| Conteúdo renderizado | O endereço publicado mostrou o título, as sete etapas, os modelos de registro e a seção de materiais de apoio. |
| Navegação interna | O link da etapa de qualidade alterou o endereço para o fragmento `#qualidade`, cuja seção estava presente na página. |
| Links complementares | A página renderizada exibiu links para a edição em documento e para o repositório. A disponibilidade desses destinos para visitantes não foi avaliada nesta verificação. |
| Estrutura e navegação | Um título principal e sete destinos de navegação identificados. Um avanço por Tab entre as etapas 5 e 6 moveu o foco para o próximo link, com contorno sólido. |
| Metadados | Idioma `pt-BR`, URL canônica igual ao endereço publicado e diretiva `max-image-preview:large`, sem `noindex` na meta tag observada. O título ainda inclui a marca padrão `My Blog`. |

## Limites

A verificação foi realizada em navegador com sessão administrativa aberta. Este registro documenta a publicação do guia e verificações iniciais de conteúdo e navegação. O ensaio do catálogo, os testes com perfil editorial, a auditoria Lighthouse e os demais critérios da matriz exigem evidências próprias. As operações de migração e restauração ficaram fora da rodada.
