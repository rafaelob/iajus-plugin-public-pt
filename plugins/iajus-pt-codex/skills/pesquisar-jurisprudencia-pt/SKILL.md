---
name: pesquisar-jurisprudencia-pt
description: "Pesquisa jurisprudência portuguesa (acórdãos, decisões singulares e acórdãos uniformizadores) por tema, frase exata ou número, separa as espécies e cita à maneira portuguesa. Use quando pedirem decisões do STJ, do STA, das Relações, dos TCA, do Tribunal Constitucional ou do Tribunal de Contas, ou a leitura de uma delas. Para conferir citações já escritas, use verificar-citacoes-pt."
allowed-tools: mcp__iajus-pt__pesquisar_decisoes, mcp__plugin_iajus-pt_iajus-pt__pesquisar_decisoes, mcp__iajus-pt__pesquisar_precedentes, mcp__plugin_iajus-pt_iajus-pt__pesquisar_precedentes, mcp__iajus-pt__consultar_acervo, mcp__plugin_iajus-pt_iajus-pt__consultar_acervo
---

# Pesquisar jurisprudência portuguesa (IAJUS)

Se a ligação devolver 401 ou pedir autenticação, oriente o restabelecimento da ligação na aplicação: no ChatGPT, volte a ligar o IAJUS PT através das definições da ligação; no Codex, execute `codex mcp login iajus-pt` e reinicie a sessão. Não peça códigos de acesso nem palavras-passe na conversa. Uma recusa de permissão ou de plano não se resolve repetindo a autenticação: informe o limite devolvido. Se uma ferramenta não estiver listada após a autenticação, informe que está indisponível nesta ligação; não invente nomes nem responda quanto ao mérito jurídico de memória.

Veja primeiro as ferramentas expostas nesta ligação e use apenas as que aparecem, segundo o respetivo esquema. Comece pela pesquisa. Consulte consultar_acervo, se estiver disponível, quando a pergunta for sobre a cobertura ou antes de concluir que não há resultados, e indique o estado e o as_of da secção relevante. A cobertura varia por tribunal e por ano. Se a medição estiver indisponível ou for parcial, diga-o e prossiga com a pesquisa possível, sem alegar cobertura completa. Pesquise decisões com pesquisar_decisoes e precedentes qualificados com pesquisar_precedentes; confira depois cada citação como indicado em verificar-citacoes-pt.

## A pesquisa terminou? Continue ou avise

Leia error_code, busca_status, busca_motivos, aviso_busca e filtros_ignorados antes de responder. Um resultado parcial serve, com o limite dito. Só o zero medido permite dizer que algo não consta do acervo, e apenas neste recorte.

| Sinal | O que fazer |
|---|---|
| parcial | Uma parte da pesquisa não terminou. Use o que veio, diga o que faltou e não conclua que não há mais nada. |
| completa, com janela_limitada ou paginacao em busca_motivos | A pesquisa terminou, mas há mais para ver. Continue com page_info.next_cursor ou refine o recorte; a lista não é o conjunto. |
| incompleta, com falha_busca ou timeout | A pesquisa não terminou. Se repetir com um recorte mais estreito, identifique-o; o resultado não completa o pedido original. Indique a falha, nunca «não encontrado». |
| completa com zero resultados | Zero medido neste recorte, não uma falha; não repita a mesma pesquisa. Diga que não consta do acervo para este pedido, o que não prova que a decisão não exista, e, se vier link_pesquisa_geral, ofereça-o como pesquisa pública do tribunal. |
| rate_limited | A ferramenta não foi executada. Aguarde o retry_after_ms e repita a mesma chamada uma vez. |
| cursor_invalido, cursor_expirado ou cursor_resultados_alterados | Refaça a mesma pesquisa sem cursor e não conte a primeira página repetida como resultados novos. |
| input_contract_refused | A entrada não foi lida (expressão regular malformada, tipo inexistente). Reformule como a mensagem indicar; não é falha do acervo. |
| filtro_nao_suportado, ou filtros_ignorados não vazio | O filtro não foi aplicado. Preserve a restrição do utilizador e informe a limitação. Só repita por outra modalidade com o mesmo filtro e recorte equivalente; se for preciso remover ou enfraquecer a restrição, pare e pergunte. |

Continue apenas com o cursor que a resposta trouxe, com a mesma consulta, filtros e limite. Sem cursor, só diga que os resultados terminaram se a resposta vier completa e sem janela_limitada nem paginacao; caso contrário, explique o limite. Não construa um cursor nem deduza a última página de uma lista curta. Se a aplicação desistir de esperar, o resultado é desconhecido, não zero. Não prometa tempos de resposta.

Se o acervo português não tiver a resposta, diga-o e fique por aí: não use a ligação brasileira nem decisões de outro país, mesmo com aviso.

## Escolher a modalidade

| Intenção | busca.modo |
|---|---|
| Questão por significado e termos complementares | hibrida |
| Tema ou conceito, sem exigir correspondência literal | semantica |
| Termos presentes no texto, frase exata ou tentativa por número de processo | textual |
| Padrão literal ou forma de citação (por exemplo um ECLI) | expressao |

Para saber se uma frase aparece, use textual com frase_exata; para encontrar um argumento semelhante, use hibrida ou semantica. Uma paráfrase ou a primeira posição da lista não prova que a frase consta: se só houver excertos parecidos, diga que a frase exata não foi localizada. O ano dentro de um número («n.º 1/2024») identifica o ato; ano_min e ano_max filtram a data do julgamento. Mantenha o tribunal e o período pedidos em todas as páginas.

A entrada é fechada e varia por modo; consulta é obrigatória em hibrida, semantica e textual, e expressao é obrigatória em expressao. Use apenas filtros que o modo aceita:

- hibrida: tribunal, classe, tipo_recurso e os campos comuns;
- semantica: tribunal, um único ano e kind (a unidade de texto, por exemplo ementa, que corresponde ao sumário);
- textual: tribunal, classe_sigla, frase_exata e os campos comuns;
- expressao: tribunal, classe_sigla, ignorar_maiusculas, allow_unindexed_scan e os campos comuns.

Os campos comuns são ano_min, ano_max, data_julgamento_min e data_julgamento_max (AAAA-MM-DD), relator, orgao_julgador, tipo (só como indicado em «Espécie da decisão») e tipo_unidade (o mesmo que kind na semântica). limite vai de 1 a 100 e, por defeito, é 20; ajuste à quantidade pedida. Em textual e expressao há também ordenar_por (textual: relevancia, ano ou tamanho; expressao: ano ou tamanho), direcao_ordenacao (asc ou desc) e tamanho_pagina. Em tribunal, use um código por chamada: pt_trl (Relação de Lisboa), pt_trp (Porto), pt_trc (Coimbra), pt_tre (Évora), pt_trg (Guimarães), pt_stj, pt_sta, pt_tc, pt_tcas (Sul) e pt_tcan (Norte). Para todas as Relações, omita o tribunal e diga que a pesquisa abrangeu todos os tribunais, ou faça uma chamada por Relação. Para outro órgão, veja o código na secção orgaos de consultar_acervo, sem o adivinhar.

Exemplos (os argumentos completos de cada chamada):

```json
{"busca": {"modo": "hibrida", "consulta": "responsabilidade civil do médico por falta de consentimento informado", "filtros": {"ano_min": 2015}, "limite": 10}}
```

```json
{"busca": {"modo": "textual", "consulta": "abuso de direito", "filtros": {"frase_exata": true}}}
```

Para obter mais resultados, repita consulta, filtros e limite com page_info.next_cursor em busca.cursor. Pare na quantidade pedida ou quando não houver continuação; não percorra todas as páginas sem necessidade. Híbrida, semântica e textual percorrem uma janela de até três páginas, limitada a 100 resultados; expressão usa a paginação do executor e pode não ter cursor na pesquisa sem índice. O fim da janela não prova o fim do acervo: refine o recorte.

Em expressao, use uma expressão regular POSIX com âncora literal e escape os caracteres especiais dos identificadores. Só permita allow_unindexed_scan quando o pedido justificar uma pesquisa sem essa âncora. ignorar_maiusculas não elimina diferenças de acentuação.

## Espécie da decisão

Acórdão, decisão singular (ou sumária), acórdão uniformizador e acórdão do Tribunal Constitucional não se confundem, e sentenças de primeira instância não constam deste acervo. Leia [references/especies.md](references/especies.md) antes de citar ou de pedir uma só espécie. O essencial:

- Diga a espécie pelo campo `especie`, quando vier. O campo `tipo` não a prova: traz acordao_colegiado também em decisões singulares. Sem `especie`, veja o sumário e o excerto; se indicarem decisão singular ou sumária, não lhe chame acórdão.
- Atos de entidades que não são tribunais, como a Comissão Nacional de Proteção de Dados, não são acórdãos.
- Em pesquisar_decisoes, envie filtros.tipo só se o esquema desta ligação listar o código da espécie pedida: acordao, decisao_singular, acordao_uniformizador ou acordao_forca_obrigatoria_geral, um por chamada; a modalidade semantica não tem este filtro. O código acordao deixa de fora os uniformizadores e os que têm força obrigatória geral: para todos os acórdãos, pesquise sem filtro e separe as decisões singulares. O valor acordao_colegiado não separa nada, porque todos os registos o têm: se for o único da lista, ou se o campo for texto livre, pesquise sem ele.
- `especies_pesquisadas`, quando vier, diz o que a pesquisa cobriu; vazia quer dizer que a espécie pedida não é servida, não que não exista.
- Separe a resposta por espécie e não as some numa contagem única.

## Pesquisa por número de processo

Esta ligação não tem modo dedicado de pesquisa por número de processo. Pode tentar o número em textual, que procura no texto indexado, ou usar expressao para um padrão literal; nenhuma modalidade garante localizar a decisão pelo identificador:

```json
{"busca": {"modo": "textual", "consulta": "1234/19.4T8LSB"}}
```

Restrinja ao tribunal com filtros.tribunal quando o utilizador o indicar. Use o número fornecido, sem o converter nem completar de memória. Para um ECLI, experimente expressao com âncora literal; também pesquisa texto indexado. Compare processo, tribunal, data e identificadores com os metadados devolvidos: uma decisão que apenas cita o número não é necessariamente a pedida. Não há consulta direta por entity_id ou URL nesta ligação. Zero resultados não prova que o processo não exista.

## Precedentes

pesquisar_precedentes exige busca.filtros.tipo. Para um acórdão uniformizador, use tipo auj e, quando conhecido, o número oficial em busca.numero, no formato n/AAAA ou n.º n/AAAA. Este número é diferente do número do processo. tribunal é opcional (por exemplo pt_stj) e incluir_canceladas é verdadeiro por defeito:

```json
{"busca": {"numero": "1/2024", "filtros": {"tipo": "auj", "tribunal": "pt_stj"}, "limite": 5}}
```

O campo `limite` aceita até 10 resultados. Esta pesquisa não tem cursor, ordenação configurável ou filtro por matéria. Para uniformizadores sobre um tema, use pesquisar_decisoes com o tema em consulta e, se o esquema listar esse código, filtros.tipo acordao_uniformizador; sem o código, leia a espécie de cada registo e confirme o número em pesquisar_precedentes. Preserve os estados e avisos devolvidos. Um resultado curto ou vazio descreve apenas a consulta efetuada.

Leia `uniformizador_valido` em cada resultado quando existir: se for falso, não apresente o acórdão como uniformizador, mesmo que o tipo devolvido seja `auj`. Preserve a indicação de classificação inconsistente; um acórdão de Relação que cita um AUJ não é por isso o ato uniformizador. Distingua a identidade do precedente, o que o sumário sustenta e a sua eventual autoridade ou aplicação ao caso: não presuma força vinculativa, vigência ou aplicabilidade a partir da classificação. Num registo do STA, que também uniformiza jurisprudência, siga «Uniformização no STA» em [references/especies.md](references/especies.md). O histórico de redações dos precedentes ainda não tem dados nesta ligação.

## Ler a decisão inteira

A leitura da íntegra depende da conta: `obter_texto_acordao` só aparece na lista de ferramentas de uma conta com plano pago. Se aparecer, use-a quando a resposta depender de votos, fundamentação, tese ou resultado, em vez de concluir pelo excerto.

1. Passe o `unit_id` do registo escolhido, que nas decisões pode vir dentro de family_meta. Se o registo de um precedente não o trouxer, procure o mesmo acórdão com pesquisar_decisoes.
2. Leia página a página: repita a chamada com `offset` igual ao `next_offset` recebido e com o mesmo `versao_texto`, até `next_offset` vir null. Uma página não é a decisão inteira: se parar antes, diga até onde leu.
3. Veja `conteudo` antes de citar: `inteiro_teor` é a íntegra; `ementa` é só o sumário, porque o acervo não tem a íntegra ou não a pode servir; `texto_da_unidade` é só a parte indexada. Votos, fundamentação e resultado só se afirmam pela íntegra ou pelo que o sumário disser.
4. Para um ponto concreto, use `consulta`, com `modo` igual a `exato` para uma frase literal, ou `secao`, e leia o contexto antes de concluir.

O nome da ferramenta diz acórdão, mas ela abre também outras espécies. Cada ato mantém o seu nome: um acórdão uniformizador cita-se como tal, uma decisão singular (ou sumária) nunca passa a acórdão por ter sido lida ali, e uma sentença, ato da primeira instância, não consta do acervo.

Se a ferramenta não aparecer na lista, trabalhe com o sumário e os excertos, diga que não leu a íntegra e remeta para a ligação de origem ou peça a decisão ao utilizador.

## Resultado e citação

Cite apenas elementos devolvidos, por esta ordem: espécie e tribunal, número do acórdão se o houver, data, processo n.º, relator e ligação de origem; por exemplo, «Acórdão do Supremo Tribunal de Justiça, de [data], proc. n.º [número], relator: [nome]». Se vier `citacao`, use-a como veio e diga o que `citacao_faltam` indicar. Junte o ECLI só se vier no registo; não o construa. Diga se leu a íntegra ou se dispõe apenas de metadados, do sumário ou de um excerto; uma ligação não prova que a íntegra tenha sido lida nem concede direitos sobre o texto. Preserve a proveniência e eventuais limites de direitos, sem rotular uma ligação como oficial apenas pelo domínio. Se a ligação ou a íntegra não estiver disponível, diga-o.

A data do julgamento situa o acórdão; não prova a redação nem a vigência de uma norma nessa data ou hoje. Se a pergunta depender do direito aplicável num dado momento, consulte a fonte normativa oficial adequada e indique que a pesquisa jurisprudencial, por si, não verifica a vigência.

Não trate o limite de resultados como censo nem afirme completude.

Para um dossiê, a uniformização de jurisprudência ou o teste de uma tese, siga [references/roteiros.md](references/roteiros.md).

## Fundamentação

Identifique tribunal, processo, data e relator pelos metadados ou excertos devolvidos. Votos, resultado, fundamentação e tese exigem texto que os sustente, de um excerto ou da íntegra lida; sem ele, diga que não localizou esse dado, sem completar de memória. Se o utilizador contestar, repita a pesquisa com os identificadores disponíveis e indique o que o resultado efetivamente confirma.

## O que esta ligação não faz

Nesta ligação não há legislação nem doutrina, e as relações entre decisões e o histórico de redações de um precedente ainda não têm dados. Não substitua a ligação portuguesa pela brasileira.
