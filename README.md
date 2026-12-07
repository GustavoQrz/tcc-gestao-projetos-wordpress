# Gestão de projetos aplicada ao WordPress

Trabalho de Conclusão de Curso de Sistemas de Informação do IFBA, Campus Vitória da Conquista. A pesquisa sintetiza práticas de gestão de projetos para WordPress e demonstra sua aplicação no desenvolvimento do próprio guia.

## Entregas atuais

Edição de referência: guia 0.15 e edição web integral publicada em 7 de dezembro de 2026. A avaliação foi encerrada com dez critérios atendidos e um parcial. As limitações observadas constam da matriz e do registro de desenvolvimento.

| Material | Acesso |
| --- | --- |
| Site-guia na instalação avaliada | [Abrir a página inicial](https://gustavoqrz.free.je/) |
| Artigo do TCC II | [Versão no Google Docs](https://docs.google.com/document/d/1nsC4XqraqIL1ehtD3T7DWYnIh4_6ys-FHeogdqIZ6HI/edit) |
| Guia técnico | [Edição em PDF](documentos/guia-gestao-projetos-wordpress.pdf) · [Versão no Google Docs](https://docs.google.com/document/d/1BArHGc-73FQ0wBNAtbvC8oHD3oIA4Bbqc8uCu6rcOj8/edit) |
| Registro de desenvolvimento e capturas | [Registro em PDF](documentos/registro-desenvolvimento-site-guia.pdf) · [Registro no Google Docs](https://docs.google.com/document/d/1Nxw0y0wa3Sd6VTFnyK-qOKrM45JwTTUlgGeCctqUs5E/edit) |
| Matriz de rastreabilidade e aceite | [Resultado final dos 11 critérios](resultados/matriz-site-guia.md) |
| Registro das primeiras rodadas e roteiro de prompts | [Registro técnico no GitHub](evidencias/registro-desenvolvimento-site-guia.md) |
| Publicação da primeira edição web | [Evidências da publicação](evidencias/publicacao-edicao-web.md) |
| Revisão da página inicial | [Registro histórico de evidências](evidencias/revisao-pagina-inicial.md) |
| Lighthouse da edição integral | [Relatório público](https://pagespeed.web.dev/analysis/https-gustavoqrz-free-je/9jci02cvc7lxun9qvt8wl1?form_factor=mobile) |

A avaliação corresponde à instalação online do site-guia. As capturas CAP-01 a CAP-05 documentam o painel, os componentes, a edição, a publicação e o teste pontual de teclado. O catálogo é um exemplo didático. Migração e restauração ficaram fora da demonstração. Os registros históricos documentam as rodadas anteriores.

## Arquivos do repositório

- [`sites/site-do-guia/`](sites/site-do-guia/) reúne o HTML da página WordPress, as imagens e as [instruções de reprodução](sites/site-do-guia/README.md).
- [`resultados/`](resultados/) reúne a matriz final da avaliação.
- [`evidencias/`](evidencias/) reúne os registros de publicação, desenvolvimento e revisão.

## Perguntas frequentes sobre o projeto

<details>
<summary>1. Qual problema a pesquisa aborda?</summary>

Como traduzir práticas gerais de gestão de projetos em decisões e verificações concretas no desenvolvimento com WordPress. O guia relaciona escolhas como tema, plugins e estrutura de conteúdo a requisitos, riscos e critérios de entrega.

</details>

<details>
<summary>2. Qual é a contribuição acadêmica e qual é o produto técnico?</summary>

A contribuição é a síntese de práticas de gestão contextualizadas para WordPress. O produto técnico principal é o site-guia, também disponibilizado em documento. A construção do site serviu como caso de aplicação.

</details>

<details>
<summary>3. O que torna a proposta específica para WordPress?</summary>

O guia conecta práticas gerais a decisões da plataforma. Em um catálogo, por exemplo, um requisito de filtragem pode orientar o uso de um tipo de conteúdo personalizado e de uma taxonomia. O teste verifica se o filtro retorna os itens esperados. O catálogo é um exemplo didático do guia.

</details>

<details>
<summary>4. Em que consiste a originalidade da proposta?</summary>

Na forma como a pesquisa seleciona, relaciona e aplica práticas de gestão a decisões específicas de WordPress. A busca exploratória fundamenta essa contribuição no conjunto de fontes consultado. Seu alcance é insuficiente para estabelecer ineditismo absoluto.

</details>

<details>
<summary>5. Que papel o PMBOK desempenha?</summary>

O PMBOK fundamenta práticas de gestão, como adaptação da abordagem, tratamento de riscos e verificação das entregas. As fontes de engenharia de software e a documentação da plataforma sustentam as decisões de implementação no WordPress.

</details>

<details>
<summary>6. Como as fontes foram selecionadas?</summary>

Foram consultadas as referências de base e realizadas buscas exploratórias no Google Acadêmico e na web, incluindo documentação técnica. As fontes foram usadas conforme sua pertinência para gestão, engenharia de software e decisões da plataforma. O método tem cobertura exploratória.

</details>

<details>
<summary>7. Como as referências se transformaram em instruções?</summary>

A prática de controle de mudanças, por exemplo, foi traduzida em verificações para a troca de um plugin. O guia orienta identificar funcionalidades dependentes, avaliar a portabilidade dos dados, definir retestes e registrar como retornar à configuração anterior se necessário.

</details>

<details>
<summary>8. O guia serve para projetos WordPress de tamanhos diferentes?</summary>

Sim. O nível de controle acompanha o risco e a complexidade. Um site institucional pode usar um backlog enxuto e um checklist. Uma loja requer verificações adicionais em fluxos como compra e pagamento. A demonstração do TCC ficou restrita ao site-guia.

</details>

<details>
<summary>9. O que o próprio site-guia demonstra?</summary>

A construção e a avaliação do site demonstram a viabilidade de aplicar o guia em uma instalação WordPress online. Como o site também é o produto publicado, a evidência está concentrada em um caso. Aplicações independentes são necessárias para avaliar a transferência a outros contextos.

</details>

<details>
<summary>10. A IA criou o site usando exclusivamente o guia?</summary>

A execução foi assistida e iterativa, com instruções e revisões ao longo do desenvolvimento e edição no navegador. O guia orientou o trabalho nesse contexto. O roteiro de prompts foi preparado para que outros desenvolvedores possam tentar reproduzir o site.

</details>

<details>
<summary>11. Por que foi usado um único modelo de IA?</summary>

A escolha do Codex com GPT‑6.2 Sol em nível médio considerou o volume de execuções e revisões, o consumo de tokens e o tempo disponível. O roteiro pode ser usado com outros modelos. O estudo não fez comparação entre modelos.

</details>

<details>
<summary>12. Quando foram consolidados os critérios de avaliação?</summary>

A matriz final foi consolidada retrospectivamente com os requisitos e as evidências reunidos nas rodadas de desenvolvimento. Ela permite rastrear o que foi verificado. Uma avaliação independente pode fixar previamente o protocolo e os critérios.

</details>

<details>
<summary>13. Como interpretar dez critérios atendidos e um parcial?</summary>

O resultado sustenta a entrega da edição web integral e a viabilidade da aplicação no caso observado. O critério parcial registra o limite de precisão das datas realizadas dos marcos do cronograma. [Matriz de avaliação](resultados/matriz-site-guia.md)

</details>

<details>
<summary>14. O que as notas 100 do Lighthouse comprovam?</summary>

As notas descrevem os resultados das auditorias automatizadas nos perfis móvel e computador, nas condições registradas. A checagem pontual de teclado e foco complementou a auditoria. Conformidade integral com a WCAG, segurança e posicionamento nas buscas exigem avaliações próprias.

</details>

<details>
<summary>15. Como outra pessoa poderia avaliar a reprodução do site?</summary>

Um desenvolvedor pode usar o guia e o roteiro de prompts em outra instalação WordPress, registrar as entradas e intervenções e comparar o resultado com critérios definidos antes da execução. Um estudo comparativo poderia medir cobertura de requisitos, retrabalho, tempo e qualidade das evidências. [Roteiro de prompts no registro de desenvolvimento](https://docs.google.com/document/d/1Nxw0y0wa3Sd6VTFnyK-qOKrM45JwTTUlgGeCctqUs5E/edit)

</details>
