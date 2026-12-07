# Registro de desenvolvimento e validação do site-guia WordPress 

> Registro histórico das primeiras rodadas. Para o fechamento da edição integral, consulte a [matriz final](../resultados/matriz-site-guia.md) e o [registro consolidado no Drive](https://docs.google.com/document/d/1Nxw0y0wa3Sd6VTFnyK-qOKrM45JwTTUlgGeCctqUs5E/edit).
TCC II · Documento suplementar · Registro da edição web
Produto: https://gustavoqrz.free.je/guia-de-gestao-de-projetos-para-wordpress/
Edição em documento: https://docs.google.com/document/d/1BArHGc-73FQ0wBNAtbvC8oHD3oIA4Bbqc8uCu6rcOj8/edit
Repositório: https://github.com/GustavoQrz/tcc-gestao-projetos-wordpress

## 1. Objetivo e delimitação

Entregar um guia web de gestão de projetos voltado a equipes pequenas e desenvolvedores independentes que trabalham com WordPress. O site apresenta o roteiro prático. O guia em documento contém a fundamentação e os modelos detalhados. Este registro documenta as decisões, a execução e as evidências da edição web. Migração e restauração foram excluídas da rodada. O ensaio autônomo do catálogo constitui uma aplicação complementar com critérios próprios.

## 2. Requisitos e aceite

WEB-01 · Estruturar as sete etapas em uma página. Aceite: as sete etapas aparecem na URL publicada e são localizáveis pelo menu.
WEB-02 · Permitir acesso por menu lateral em tela larga e reorganizar a navegação em telas estreitas. Aceite: links das etapas resolvem seus alvos, o menu fica lateral em tela larga e o conteúdo não requer rolagem horizontal em 390 px.
WEB-03 · Apresentar elementos de apoio. Aceite: fluxo visual, entregável por etapa e tabela de rastreabilidade com cabeçalhos identificáveis.
WEB-04 · Manter a consulta acessível e rastreável. Aceite: títulos em ordem, foco visível, idioma pt-BR, link para a edição em documento e acesso ao material suplementar.
WEB-05 · Gerar evidências de qualidade. Aceite: relatórios Lighthouse móvel e computador identificados por data e URL, capturas e classificação de pendências.

## 3. Papéis, prazos e abordagem

Responsável acadêmico: define o escopo e aprova a apresentação e os limites das conclusões. Codex: apoia planejamento, edição, publicação, coleta e preparação de registros. Conferência acadêmica: valida os critérios e decide se as evidências devem integrar o artigo. A sessão administrativa existente permitiu a edição. A operação não dependeu de acesso ao servidor ou da ativação de novos plugins.
Abordagem incremental: fixar critérios, produzir uma primeira página funcional, redesenhar, publicar, verificar e registrar pendências. Controle de mudança: manter a URL publicada e substituir o conteúdo da página existente, com escopo restrito à edição web. A versão anterior deve ser identificada pelas revisões do editor do WordPress, conforme disponíveis.

## Cronograma da rodada

M1 · Início da rodada: delimitar escopo, critérios e papel de cada participante. Entrega prevista antes da edição.
M2 · Na mesma rodada, após M1: implementar menu, etapas, tabela e fluxo visual. Entrega prevista antes da publicação.
M3 · Após M2: salvar, abrir o endereço publicado, verificar navegação, responsividade e metadados. Entrega prevista antes da inclusão das evidências.
M4 · Após M3: executar Lighthouse, registrar resultados e revisar os documentos. A conclusão deste marco depende da obtenção dos relatórios.
As janelas são marcos relativos da rodada, não horas apontadas de trabalho.

## 4. Planejamento, decisões e desenvolvimento

DEC-01 · Página única com âncoras. O sumário permite ir direto à etapa desejada e mantém a publicação no endereço existente.
DEC-02 · HTML e CSS delimitados à página. A entrega usa uma página WordPress e o bloco HTML do editor. As classes prefixadas limitam o alcance dos estilos. O menu lateral é fixo durante a rolagem em telas largas, e a regra de mídia reduz a grade para uma coluna em telas estreitas.
DEC-03 · Fluxo visual e tabela sem dependências externas. O fluxo sintetiza requisito, decisão, implementação, teste e aceite. A tabela exemplifica a ligação entre requisito, escolha de taxonomia e teste do filtro de um catálogo.
DEC-04 · Conteúdo em camadas. A página oferece o roteiro por etapa e os respectivos entregáveis. A edição em documento dá acesso a fontes, modelos completos e procedimentos mais extensos.
Execução observada: a página existente foi aberta no editor de código do WordPress. O conteúdo foi substituído e salvo. Em seguida, a URL foi reaberta para conferir a renderização. Não houve troca de domínio, tema ou plugin.

## 5. Testes, evidências e validação

Os resultados finais, as capturas e a identificação da rodada de auditoria são registrados na seção de resultados abaixo. Testes pontuais de teclado e inspeção estrutural não representam avaliação completa de acessibilidade.

## 6. Sequência reproduzível de prompts

Os prompts abaixo são um roteiro preparado para reprodução por um desenvolvedor assistido por IA. Eles distinguem entregáveis e pontos de conferência. A execução observada nesta rodada foi uma revisão iterativa por instrução direta, registrada nas etapas anteriores.
1. «Leia o guia em documento, identifique o público e proponha requisitos verificáveis para uma edição web em WordPress. Entregue escopo, exclusões, dependências e critérios de aceite.»
2. «Transforme os requisitos em backlog. Para cada item, associe responsável, prazo relativo, risco, evidência esperada e critérios de conclusão. Mostre o que deve ser aprovado antes de publicar.»
3. «Desenhe uma página única com navegação lateral e ordem de leitura adequada em celular. Preserve a URL e proponha soluções nativas ou com dependências mínimas.»
4. «Implemente a estrutura aprovada em WordPress. Inclua as sete etapas, entregáveis, fluxo de trabalho, tabela de rastreabilidade e links para os materiais. Registre decisões e arquivos ou áreas alterados.»
5. «Verifique a página publicada em tela larga e estreita. Teste alvos do menu, teclado, foco, títulos e metadados. Registre esperado, observado e evidência para cada teste.»
6. «Execute Lighthouse nos perfis móvel e computador para a URL pública. Arquive a URL do relatório e registre notas, achados e ambiente. Se falhar, documente a mensagem e a tentativa.»
7. «Associe cada evidência a um requisito. Prepare as capturas, a síntese para o artigo e o registro técnico para o GitHub. Escreva a conclusão com base nos critérios efetivamente conferidos.»

## 7. Resultados e conclusão da rodada


WEB-01 · Atendido. As sete etapas renderizaram na página publicada.
WEB-02 · Parcial. O menu permaneceu lateral e fixo durante rolagem na configuração de 1006 px. Os oito atalhos, incluindo o de modelos, apontaram para elementos existentes. A tentativa de medir 390 px com o controle manual do navegador não efetivou a mudança. O Lighthouse executou a auditoria móvel com emulação Moto G Power.
WEB-03 · Atendido. A página renderizou o fluxo e a tabela com a legenda «Exemplo de rastreabilidade para um catálogo de cursos». As etapas exibem entregáveis.
WEB-04 · Parcial. Foram conferidos o idioma pt-BR, a estrutura de títulos e os links suplementares. O índice automatizado de acessibilidade foi 100 em celular e 96 em computador. A revisão manual completa fica em aberto.
WEB-05 · Auditoria executada em 6 de dezembro de 2026 com Lighthouse 13.6.0 pelo PageSpeed Insights. Celular: desempenho 100, acessibilidade 100, práticas recomendadas 100 e SEO 92. Computador: desempenho 100, acessibilidade 96, práticas recomendadas 100 e SEO 92. Uma rodada por perfil. O relatório apontou ausência de metadescrição nos dois perfis. Resultados válidos para a URL do guia, sob as condições de laboratório do serviço.
Relatório móvel: https://pagespeed.web.dev/analysis/https-gustavoqrz-free-je-guia-de-gestao-de-projetos-para-wordpress/app852xldpaqyn13pwd7zf?form_factor=mobile
Relatório para computador: https://pagespeed.web.dev/analysis/https-gustavoqrz-free-je-guia-de-gestao-de-projetos-para-wordpress/app852xldpaqyn13pwd7zf?form_factor=desktop
Conclusão. A implementação entregou a edição web com navegação por etapas e registros práticos. A auditoria fornece uma linha de base para correções de SEO e revisão de acessibilidade. Os resultados são da página do guia. A validação autônoma do catálogo e os testes com conta editorial exigem evidências próprias.

Capturas do layout e dos relatórios disponíveis no [registro técnico do Drive](https://docs.google.com/document/d/1Nxw0y0wa3Sd6VTFnyK-qOKrM45JwTTUlgGeCctqUs5E/edit?usp=drivesdk).
