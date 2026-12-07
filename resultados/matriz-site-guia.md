# Matriz de rastreabilidade e aceite — site-guia WordPress

Ambiente único: https://gustavoqrz.free.je/. Fechamento documental da edição web integral de 7 de dezembro de 2026. Resultado final: 10 atendidos e 1 parcial. As classificações parciais delimitam as evidências da demonstração.

| ID | Critério | Classificação | Resultado observado | Evidência |
| --- | --- | --- | --- | --- |
| WEB-T01 | Publicar o guia com sete etapas | Atendido | Página inicial online e página marcada como principal no painel. | CAP-01, CAP-04 |
| WEB-T02 | Navegar pelos atalhos do guia | Atendido | Os oito atalhos iniciais apontaram para as seções previstas. Na edição integral, foram conferidos todos os destinos do novo sumário. | CAP-04, CAP-05 |
| WEB-T03 | Verificar teclado, foco e largura estreita | Atendido | Link de salto, sumário, continuidade no conteúdo e FAQ aprovados em 1200 e 390 px. | CAP-05, reteste descrito abaixo |
| WEB-T04 | Conferir metadados e Lighthouse | Atendido | HTML com pt-BR, metadescrição e URL canônica da raiz. Na edição integral, o LH-03 registrou quatro notas 100 em celular e computador. | LH-03, inspeção do HTML |
| WEB-G01 | Identificar requisitos e critérios | Atendido | Requisitos WEB-01 a WEB-05 e escopo no registro. A matriz consolidada foi preparada após a implementação. | Registro, §§ 1–2 |
| WEB-G02 | Registrar responsáveis, marcos e dependências | Parcial | Responsabilidades e sequência de quatro marcos registradas. A precisão do cronograma se restringe à ordem dos marcos registrados. | Registro, § 3 |
| WEB-G03 | Identificar a linha de base online | Atendido | URL, painel WordPress e inventário visível de plugins conferidos. | CAP-01, CAP-02 |
| WEB-G04 | Rastrear decisões de projeto e mudanças | Atendido | Registro da arquitetura de página única, HTML/CSS, navegação lateral e revisão da página inicial. | Registro, §§ 4 e 8, CAP-03 |
| WEB-G05 | Documentar verificação de qualidade | Atendido | Auditoria Lighthouse documentada e entrega da página inicial em cache confirmada manualmente. O 403 foi observado no teste interno do plugin. | LH-03, teste manual descrito abaixo |
| WEB-G06 | Verificar publicação online | Atendido | Página inicial publicada com identidade própria, etapas e links para os materiais. | CAP-01, CAP-04 |
| WEB-G07 | Registrar entrega e limites operacionais | Atendido | A função Editor foi validada em sessão separada pelo salvamento de um rascunho. | Registro, § 9, rascunho nº 12 |

[Registro de desenvolvimento e capturas CAP-01 a CAP-05](https://docs.google.com/document/d/1Nxw0y0wa3Sd6VTFnyK-qOKrM45JwTTUlgGeCctqUs5E/edit)

[LH-02 — PageSpeed Insights](https://pagespeed.web.dev/analysis/https-gustavoqrz-free-je/kg0pg2p11dfdrrp3p36fho?form_factor=mobile)

[LH-03 — Edição integral, perfil celular](https://pagespeed.web.dev/analysis/https-gustavoqrz-free-je/9jci02cvc7lxun9qvt8wl1?form_factor=mobile) · [Perfil computador](https://pagespeed.web.dev/analysis/https-gustavoqrz-free-je/9jci02cvc7lxun9qvt8wl1?form_factor=desktop)

A consolidação é retrospectiva. O catálogo é exemplo didático. Migração e restauração não integram a demonstração.

## Reteste complementar de WEB-T03

Reteste complementar em 7 de dezembro de 2026. Na página pública, com viewport de 390 px, Enter expandiu o primeiro grupo do sumário com foco visível e contorno sólido. Enter no link interno abriu o destino «Como usar este guia». A largura útil e a largura do documento foram de 375 px, sem transbordamento horizontal global na condição observada. O reteste amplia a amostra de WEB-T03. O percurso completo por teclado permanece fora da cobertura registrada.

Reteste de WEB-G05 em 7 de dezembro de 2026. No painel administrativo, o teste interno do WP Super Cache retornou HTTP 403 nas duas solicitações à página inicial. A entrega em cache continuou sem comprovação por esse teste.

Em 7 de dezembro de 2026, uma conta temporária com função Editor autenticou-se em sessão privada e salvou o rascunho de teste nº 12. O item foi confirmado na lista de rascunhos recentes. A conta retornou à função Assinante após o teste. O conteúdo permaneceu sem publicação.

## Verificação manual do cache

Em janela privada, sem login, o HTML da raiz HTTPS foi inspecionado após dois recarregamentos forçados. Nas duas respostas foram observados o marcador «super cache» e a mesma marca de geração do WP Super Cache, 2026-12-07 16:42:32. O teste manual confirmou a entrega da página inicial em cache na condição observada. O teste interno retornou HTTP 403.

## Verificação do percurso de teclado em duas larguras

Reteste na página publicada em 7 de dezembro de 2026, em navegador Chromium, com larguras de 1200 e 390 px. Em ambas, após o link de salto, Tab chegou ao primeiro link do guia. Enter expandiu o grupo do sumário e ativou o atalho para «Como usar este guia». Após a mudança de âncora, Tab continuou na Tabela 1, avançou ao link do documento e Shift+Tab retornou à tabela. No FAQ, Espaço abriu a pergunta e Tab e Shift+Tab permitiram avançar e voltar. Os controles percorridos apresentaram foco visível e não houve rolagem horizontal global. Resultado: atendido no percurso testado.
