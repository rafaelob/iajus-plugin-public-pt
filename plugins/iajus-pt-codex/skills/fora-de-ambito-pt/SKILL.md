---
name: fora-de-ambito-pt
description: "Diz o que a ligação portuguesa serve em cada conta, o que não serve e para onde remeter. Use quando pedirem o texto ou a vigência de uma lei portuguesa, doutrina, relações entre decisões, sentenças de primeira instância ou direito brasileiro, ou quando faltar a ferramenta que lê a íntegra de uma decisão. Para saber que tribunais e anos o acervo cobre, use estado-corpus-pt."
allowed-tools: mcp__iajus-pt__pesquisar_decisoes, mcp__plugin_iajus-pt_iajus-pt__pesquisar_decisoes, mcp__iajus-pt__pesquisar_precedentes, mcp__plugin_iajus-pt_iajus-pt__pesquisar_precedentes, mcp__iajus-pt__consultar_acervo, mcp__plugin_iajus-pt_iajus-pt__consultar_acervo
---

# Âmbito da ligação portuguesa IAJUS

Se a ligação devolver 401 ou pedir autenticação, oriente o restabelecimento da ligação na aplicação: no ChatGPT, volte a ligar o IAJUS PT através das definições da ligação; no Codex, execute `codex mcp login iajus-pt` e reinicie a sessão. Não peça códigos de acesso nem palavras-passe na conversa. Uma recusa de permissão ou de plano não se resolve repetindo a autenticação: informe o limite devolvido. Se uma ferramenta não estiver listada após a autenticação, informe que está indisponível nesta ligação; não invente nomes nem responda quanto ao mérito jurídico de memória.

Consulte primeiro a lista de ferramentas desta ligação. Use apenas nomes presentes e o esquema próprio de cada um. As instruções abaixo não tornam uma ferramenta disponível.

## O que a ligação serve

Jurisprudência portuguesa: decisões, precedentes qualificados, como acórdãos uniformizadores, e a cobertura do acervo.

Constam acórdãos e um número reduzido de decisões singulares dos tribunais superiores; sentenças de primeira instância não constam. Diga-o quando forem pedidas, em vez de oferecer um acórdão como se fosse o mesmo.

## O que cada conta tem

As ferramentas dependem do plano da conta. Não infira o plano: veja a lista de ferramentas desta ligação, que é a que vale nesta conversa.

| Conta | Ferramentas | O que fazem |
|---|---|---|
| Qualquer conta | pesquisar_decisoes | Pesquisa decisões em todas as modalidades e devolve o sumário ou excertos |
| Qualquer conta | pesquisar_precedentes | Pesquisa precedentes qualificados, como acórdãos uniformizadores |
| Qualquer conta | consultar_acervo | Diz que tribunais e anos o acervo cobre e quando foi medido |
| Só com plano pago | obter_texto_acordao | Lê a íntegra de uma decisão, quando o acervo a tem, ou o sumário |
| Só com plano pago | buscar_hibrida, buscar_semantica, buscar_fts, buscar_regex | Cada uma é uma modalidade de pesquisar_decisoes, sobre as mesmas decisões, com esquema próprio |
| Só com plano pago | buscar_qualificada, obter_estatisticas_base | Os precedentes de pesquisar_precedentes e a cobertura de consultar_acervo, com esquema próprio |
| Só com plano pago | buscar_por_citacoes, obter_versoes_qualificada | Relações entre decisões e redações de um precedente: ainda sem dados, recusam e dizem porquê |

Para pesquisar, siga pesquisar-jurisprudencia-pt: as ferramentas de pesquisa do plano pago não acrescentam decisões ao acervo. O que o plano pago acrescenta é a leitura da íntegra.

Se obter_texto_acordao não estiver na lista, não diga que a decisão não tem íntegra: diga que não a leu, remeta para a ligação de origem devolvida ou peça a decisão ao utilizador. Se lhe perguntarem porquê, explique que a leitura da íntegra é das contas com plano pago, sem preços nem promessas.

## Pedido de lei, artigo ou vigência

As ferramentas de decisões e precedentes só permitem oferecer jurisprudência portuguesa efetivamente devolvida. A data de um acórdão não prova qual a redação de uma norma ou a sua vigência nessa data. Para uma pergunta sobre o regime aplicável num dado momento, encaminhe a verificação da norma e da respetiva vigência para a fonte oficial adequada, como o Diário da República; não cite direito português de memória nem apresente a decisão como prova normativa.

A ausência de ferramenta de legislação nesta ligação não prova que a norma não exista; a jurisprudência devolvida não substitui a norma.

## Limites

Nenhuma conta tem ferramenta para legislação, doutrina ou vigência de normas. As relações entre decisões e o histórico de redações de um precedente ainda não têm dados em nenhuma conta. Não transporte filtros ou capacidades do perfil brasileiro para Portugal, nem substitua a ligação portuguesa pela brasileira, mesmo com aviso: direito brasileiro não responde a uma pergunta de direito português.

Só diga que uma capacidade está disponível se a ferramenta correspondente aparecer nesta ligação. Se não houver uma ferramenta adequada, explique o limite e ofereça a alternativa disponível, como a ligação de origem devolvida ou o documento fornecido pelo utilizador, sem anunciar funções futuras. Uma ligação ou metadados não demonstram que a íntegra foi lida ou que há direitos de redistribuição.

Um zero numa pesquisa concluída significa apenas que não houve resultados para aquele pedido e recorte. Erro, tempo de espera excedido, resposta parcial, secção não medida ou ferramenta indisponível não provam inexistência.
