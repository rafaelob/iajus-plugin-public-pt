# Changelog - IAJUS Jurisprudência PT (Codex)

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/).

## [2.0.38] - 2026-12-31

### Corrigido

- As skills deixam de dizer que nenhuma ferramenta lê a íntegra de uma decisão. Uma conta com plano pago tem `obter_texto_acordao`, que a lê página a página quando o acervo a tem; as outras contas continuam com o sumário e os excertos, e o assistente diz que não leu a íntegra.

### Adicionado

- `fora-de-ambito-pt` tem uma tabela com as ferramentas de cada conta. A pesquisa por citações e o histórico de redações de um precedente ainda não têm dados.
- `pesquisar-jurisprudencia-pt` ensina a ler a decisão inteira e a dizer o que foi lido: a íntegra, o sumário ou uma parte. Cada ato mantém o seu nome: acórdão, decisão singular ou sumária, acórdão uniformizador e sentença.
- `verificar-citacoes-pt` lê a íntegra, quando a conta a tem, antes de declarar uma afirmação NÃO VERIFICÁVEL.

## [2.0.37] - 2026-12-30

### Alterado

- O README diz o que uma conta com plano pago vê: além das três, mais nove ferramentas de jurisprudência; a pesquisa por citações e o histórico de versões ainda não têm dados. As skills não mudam.

## [2.0.36] - 2026-12-28

### Alterado

- A descrição de cada skill indica a skill vizinha que trata do pedido parecido. Nenhuma ferramenta muda com esta versão.

## [2.0.35] - 2026-12-28

### Adicionado

- Acórdãos uniformizadores por tema: quando a ligação listar o código da espécie, a skill de pesquisa usa-o em pesquisar_decisoes; sem ele, continua a ler a espécie de cada registo.
- A referência das espécies indica o código de cada uma e avisa que acordao não inclui os uniformizadores nem os acórdãos do Tribunal Constitucional com força obrigatória geral.

### Alterado

- Uniformização no STA: o aviso do registo decide. Um recurso não admitido, ou sem contradição, é um acórdão do STA e não um uniformizador.
- As descrições das quatro skills dizem quando usar cada uma. Nenhuma ferramenta muda com esta versão.
- Sugestões iniciais: pesquisa separada por espécie, conferência de citações e AUJ pelo número.

### Removido

- A nota repetida sobre a publicação do AUJ de exemplo e a palavra-chave ou promessa de pesquisa por ECLI nas descrições: os registos do acervo não trazem ECLI. Procurar um ECLI escrito no texto continua possível.

## [2.0.34] - 2026-12-28

### Corrigido

- A skill de pesquisa só manda usar filtros.tipo nas decisões quando a ligação listar o código da espécie pedida. O valor antigo acordao_colegiado está em todos os registos e não separa acórdãos de decisões singulares. Nenhuma ferramenta muda com esta versão.

## [2.0.33] - 2026-12-28

### Adicionado

- Roteiros por tarefa na skill de pesquisa: dossiê, uniformização de jurisprudência, conferência de citações e teste de uma tese.

### Alterado

- As skills separam as espécies: acórdão, decisão singular ou sumária, acórdão uniformizador e acórdão do Tribunal Constitucional, com uma referência nova que diz como pedir, reconhecer e citar cada uma à maneira portuguesa.
- Uma decisão singular deixa de poder ser apresentada como acórdão só porque o campo `tipo` diz acordao_colegiado. Atos de entidades que não são tribunais também não são chamados acórdãos.
- `verificar-citacoes-pt`: a espécie errada torna a citação DIVERGENTE, mesmo com o número certo.
- `fora-de-ambito-pt` diz que as sentenças de primeira instância não constam do acervo, e `estado-corpus-pt` que as contagens por órgão não separam as espécies.
- As skills usam os campos `especie`, `especies_pesquisadas` e `citacao` quando vierem e funcionam sem eles. Nenhuma ferramenta muda com esta versão.

## [2.0.31] - 2026-12-23

### Alterado

- A skill de pesquisa indica os códigos dos principais tribunais e começa logo pela pesquisa, sem consultar antes a cobertura do acervo. Nenhuma ferramenta ou parâmetro muda.

## [2.0.30] - 2026-12-23

### Alterado

- README: o texto da consulta pode ser enviado a um subcontratante externo (OpenAI ou Google), só para gerar o vetor de pesquisa, tanto na pesquisa híbrida como na pesquisa por sentido. Antes, o README referia apenas a pesquisa por sentido. Nenhuma ferramenta, rota ou schema muda.

## [2.0.29] - 2026-12-23

### Alterado

- Quando uma parte da pesquisa não termina, o assistente mostra o que já veio, diz o que faltou e continua do ponto certo, em vez de recomeçar ou de apresentar a resposta como completa.
- A expressão exata e a mesma ideia passam a ser pedidos diferentes: um acórdão com argumento semelhante nunca é apresentado como prova de que a expressão lá está escrita.
- O ano que faz parte do número do processo já não é confundido com o ano do acórdão, e os filtros pedidos mantêm-se de página para página.
- Antes de concluir que não há resultados, o assistente vê a cobertura por tribunal e por ano. A pesquisa fica sempre na coleção portuguesa.
- As sugestões iniciais pedem um argumento semelhante, uma expressão literal e um AUJ pelo número. O README passa a indicar também o veredicto NÃO VERIFICÁVEL. Nenhuma ferramenta, rota ou schema muda.

## [2.0.28] - 2026-12-16

### Alterado

- `pesquisar-jurisprudencia-pt`: uma pesquisa concluída sem resultados é um zero medido neste recorte, não uma falha; o assistente não repete a mesma pesquisa e diz que isso não prova que a decisão não exista. Nenhuma ferramenta, rota ou schema muda.

## [2.0.22] - 2026-10-28

### Alterado

- O README e o NOTICE do pacote declaram que a licença Apache-2.0 abrange apenas os ficheiros do pacote. O servidor MCP IAJUS, as suas APIs, as fontes e o corpus jurídico que o sustentam são proprietários da Celeris Juris Tecnologia e Inteligência Jurídica LTDA, e o acesso segue os planos, a autenticação, os limites e os termos IAJUS. A licença do pacote não muda.

## [2.0.17] - 2026-10-16

### Alterado

- As descrições, os casos de revisão e as instruções de ligação usam português de Portugal. O subtítulo da submissão é «Pesquisa jurídica portuguesa» e o manifesto OpenAI inclui a ligação para o vídeo de demonstração fornecido.

## [2.0.15] - 2026-10-13

### Alterado

- O pacote passa a incluir quatro skills para as três ferramentas de corpus portuguesas: decisões, precedentes e acervo. Saem a skill Lex, as rotas de síntese e as instruções de tarefas, histórico e painel. As notas de privacidade descrevem as consultas ao corpus desta ligação.

## [2.0.7] - 2026-10-09

### Fixed

- The Lex skill explains that research cancellation requires user confirmation and is intentionally excluded from automatically allowed tools. The prepared ChatGPT review case lists Portuguese Supreme Court uniformizing judgments using supported filters. Upload and host acceptance are separate steps.

## [2.0.4] - 2026-10-09

### Corrigido

- O histórico passa a registar as alterações das versões 2.0.2 e 2.0.3 que estavam ausentes. Esta correção do registo não altera o comportamento do plugin.

## [2.0.3] - 2026-10-08

### Alterado

- Os manifestos passam a indicar a versão 2.0.3 e o histórico inclui a correção de permissões no exemplo do README, registada em 2.0.1. Não são adicionadas ferramentas nem nova retenção de consultas.

## [2.0.2] - 2026-10-08

### Alterado

- O README informa que o texto das consultas ao acervo pode ser conservado após um filtro automático de dados pessoais e credenciais, que não garante anonimização. Os manifestos passam à versão 2.0.2.

## [2.0.1] - 2026-10-08

### Alterado

- O README deixa de mencionar a tool que apaga conversas, que o catálogo servido já não tem: só o cancelamento de uma tarefa (`cancelar_tarefa_lex`) fica em aprovação manual.
- Nenhuma ferramenta, rota ou schema muda.

## [2.0.0] - 2026-10-07

### Alterado (incompatível)

- As skills passam a usar o catálogo novo do MCP, servido no mesmo endereço `https://pt.mcp.iajus.com.br/mcp`: `pesquisar_decisoes`, `pesquisar_precedentes`, `consultar_acervo`, `abrir_painel_iajus` e a pesquisa Lex (`pesquisa_juridica_lex`, `pesquisa_profunda_lex`, `consultar_tarefa_lex`, `cancelar_tarefa_lex`). Os nomes antigos deixam de ser ensinados.
- A pesquisa Lex é beta, com limites por conta partilhados entre os anfitriões: no beta, o uso segue condições exclusivas. As skills mostram o saldo e a renovação devolvidos em `limites` e não repetem a chamada depois de uma recusa por limite.
- O pedido para apagar uma conversa encaminha para https://iajus.pt/contacto.
- Exige a ligação OAuth já a servir o catálogo novo.

## [1.5.17] - 2026-10-05

### Alterado

- As skills ensinam a pesquisar um número de processo ou ECLI como texto literal, a reagir a cada recusa ou selo da pesquisa (entrada recusada, filtro não aplicado, janela limitada, pesquisa que falhou, zero medido) e a fundamentação rigorosa: os dados de um julgamento só valem se vierem de um excerto devolvido na conversa.
- Quando as ferramentas IAJUS faltam ou respondem 401, a skill manda executar `codex mcp login iajus-pt` e reiniciar a sessão.
- Nenhuma ferramenta, rota ou esquema muda.

## [1.5.16] - 2026-10-05

### Alterado

- As ferramentas apagar_conversa_lex e cancelar_tarefa_lex deixam de estar pré-autorizadas no allowed-tools: o Codex pergunta ao utilizador antes de as executar. A skill continua a ensiná-las e a só apagar uma conversa a pedido expresso do utilizador.
- As instruções continuam condicionadas às ferramentas expostas pela ligação instalada.

## [1.5.15] - 2026-10-05

### Alterado

- Acompanha a orientação da distribuição Claude: a skill de pesquisa Lex ensina apagar_conversa_lex, só a pedido expresso do utilizador e de forma definitiva, e a ferramenta entra no allowed-tools no formato Codex. A conversa pode ser continuada durante 168 horas e fica guardada até ser apagada.
- As instruções continuam condicionadas às ferramentas expostas pela ligação instalada.

## [1.5.14] - 2026-10-01

### Alterado

- Acompanha a orientação da distribuição Claude: 20 resultados por página por defeito, quantidade ajustável e cursor para percorrer até três páginas, limitadas a 100 resultados. Fim da janela não equivale a fim do acervo.
- Mantém os argumentos próprios das ferramentas legadas quando apenas essas estiverem disponíveis; esta distribuição não ativa o novo MCP.

## [1.5.10] - 2026-10-01

### Alterado

- As cinco skills acompanham os corpos da distribuição Claude, mantendo allowed-tools no formato Codex. Documentam as oito ferramentas novas quando disponíveis e preservam o caminho legado e a proveniência portuguesa. A versão também incorpora a correção de suporte já sinalizada no manifesto 1.5.7.
- Esta atualização de instruções não ativa o novo MCP: use apenas as ferramentas expostas pela ligação instalada.

## [1.5.6] - 2026-09-27

### Corrigido
- Acompanha a versão da gémea Claude, que deixou de pré-autorizar ferramentas MCP para cumprir
  a verificação do diretório de plugins do Claude. Nas skills Codex, `allowed-tools` mantém-se;
  o corpo de cada skill continua idêntico ao da gémea Claude.
- As entradas antigas deste registo descrevem o ícone sem citar o caminho do ficheiro.

## [1.5.5] - 2026-09-20

### Corrigido
- O Tribunal de Contas é atribuído ao TCJure, não à DGSI; o manifesto liga os ícones
  distribuídos, pede apenas os scopes OAuth necessários e limita os prompts ao formato
  suportado pelo cliente.
- A raiz Codex passa a distribuir a mesma licença proprietária já publicada pela gémea
  Claude. O guia do operador e os cinco manifestos declaram a mesma versão.

## [1.5.4] - 2026-09-19

### Corrigido
- Mesma correção da gémea Claude: ligações de origem deixam de ser rotuladas em bloco como
  oficiais; no Tribunal Constitucional, `dgsi.pt/atco1` é espelho histórico e
  `tribunalconstitucional.pt` é o portal oficial. As skills mantêm-se byte-idênticas.

## [1.5.3] - 2026-09-19

### Adicionado
- Mesma alteração da gémea Claude: logo IAJUS.pt de 512 px no bundle e no pacote ChatGPT
  do perfil `pt` (8 tools). Skills continuam byte-idênticas entre os dois.

## [1.5.2] - 2026-09-18

### Corrigido
- Mesma alteração da gémea Claude, e os ficheiros das skills continuam byte-idênticos entre os
  dois. `pesquisar-jurisprudencia-pt` e `verificar-citacoes-pt` deixam de congelar contagens de
  AUJ e a fronteira TC-1998 como cobertura; art. 686.º e `uniformizador_valido` mantêm-se.

## [1.5.1] - 2026-09-18

### Corrigido
- Mesma alteração da gémea Claude, e os ficheiros das skills continuam byte-idênticos entre os
  dois. `estado-corpus-pt` reporta apenas os números vivos de `obter_estatisticas_base`; sai o
  censo congelado de 2026-07-28 e o fallback 682→649. Envelope de erro não é ausência; zero de
  vigência não está medido.

## [1.5.0] - 2026-08-16

### Adicionado
- Mesma alteração da gémea Claude: entra o quinto valor do envelope de desfecho,
  `medida_indisponivel` - a fonte respondeu e NÃO traz a medida, um estado que não é avaria e
  não é zero. Com quatro nomes, o caso caía num vizinho que mente: `erro` afirma uma falha que
  não houve, `sem_resultado` afirma um zero MEDIDO que ninguém mediu, e as duas leituras
  chegam ao advogado como «não existe». O nome NÃO entra nas enumerações que atribuem avaria,
  onde a frase ficaria falsa. Os ficheiros das skills continuam byte-idênticos entre os dois.

## [1.4.0] - 2026-07-30

### Adicionado
- Mesma alteração da gémea Claude, e os ficheiros das skills continuam byte-idênticos entre os
  dois plugins de propósito. Passam a ser **quatro** skills pt-PT:
  **`verificar-citacoes-pt`** (veredicto por citação: CONFIRMADA / DIVERGENTE / NÃO LOCALIZADA /
  FORA DE ÂMBITO) e **`fora-de-ambito-pt`** (o que esta superfície não serve, e como responder
  sem citar direito português de memória).
- A skill de citações **não tem eixo de vigência** e a omissão é deliberada: a base não regista
  vigência de acórdão uniformizador, pelo que um veredicto de "ainda em vigor" seria uma
  afirmação sobre o Direito sem substrato. Também não confere normas nem "quem citou quem" - não
  há grafo de citações PT.
- `fora-de-ambito-pt` ensina a ler as duas recusas do servidor - `tool_unavailable_on_profile`
  (com `acervo_consultado: false`) e `familia_recusada`/`familias_fora_de_escopo` - sem as
  converter em "não existe".

### Não portado do plugin brasileiro, e porquê
- **Legislação portuguesa continua FORA**, e nenhuma skill a promete: o perfil `pt` não regista
  tool de legislação nenhuma e exclui a família `legislacao` na camada de chamada. A skill
  brasileira de legislação estadual não teria sequer objeto - Portugal é um Estado unitário.

### Corrigido
- Marcas de português do Brasil no texto publicado: "registra" -> "regista"; "é você que afirma"
  -> "é o assistente que afirma".

### Guards
- O guard do bundle cobre as quatro skills e passa a exigir: conjunto de skills em disco igual ao
  coberto, zero tools de legislação declaradas, leitura dos envelopes de recusa, ausência de
  promessa de vigência e ausência de léxico pt-BR.

## [1.3.0] - 2026-07-29

### Adicionado
- Mesma alteração da gémea Claude, e os ficheiros das skills continuam byte-idênticos entre os
  dois plugins de propósito. **`buscar_qualificada` entra em `allowed-tools`.** A espécie passou
  a ser selector aceite na linha portuguesa em 2026-07-28 e o servidor rolou a 2026-07-29;
  medido contra o servidor vivo nesse dia, `buscar_qualificada(tipo='auj')` devolve AUJ reais do
  `pt_stj`, com `enunciado` e `link_completo` da DGSI.

### Corrigido
- A skill mandava **não** anunciar a consulta aos acórdãos uniformizadores, por não haver tool que
  os listasse ou filtrasse. Era verdade quando foi escrito e deixou de ser.

### Notas de exatidão — leia antes de usar a tool nova
- **Não enumera:** máximo de **10** por chamada (`k=50` devolve 10 na mesma), e `total` conta o
  que voltou, **não** o que existe. Nunca apresentar o que voltou como lista completa.
- **Ler `uniformizador_valido`, e é a nota mais importante.** Das 682 linhas com a espécie AUJ, só
  as **649** do Supremo são AUJ; as outras **33** são acórdãos da Relação de Lisboa que CITAM um
  AUJ e ficaram mal classificados na fonte. O servidor serve-as **marcadas**
  (`uniformizador_valido: false`, `citavel_como_precedente: false`, `aviso_uniformizador` com o
  art. 686.º do CPC) — verificado no servidor vivo em 2026-07-29. Ignorar a marca é o cliente a
  afirmar que a Relação uniformizou jurisprudência. Só as do Supremo: `orgao='pt_stj'`.
- `materia` e `numero` continuam a não selecionar AUJ (medido: 0 e 0).
- Vigência continua **desconhecida** em todos os 682: nunca afirmar vigente, revogado ou superado.
- **O 649 da 1.2.1 está certo**: 649 (Supremo) + 33 (Relação, mal classificados) = 682. Citar 682
  como «acórdãos uniformizadores» inclui 33 que não uniformizaram nada.

## [1.2.1] - 2026-07-28

### Corrigido
- Mesma correção da gémea Claude, e os ficheiros das skills continuam byte-idênticos entre os
  dois plugins de propósito. **A razão publicada em 1.2.0 para `buscar_qualificada` estar fora de
  `allowed-tools` era falsa.** Dizia-se que o tipo português
  (`acordao_uniformizador_jurisprudencia`) não estava nos conjuntos que o leitor aceita; foi
  medido, **está**, e a espécie **nunca foi selector**. O que fecha a porta é o guard exigir
  `numero` ou `materia`: `numero` guarda o identificador documental da DGSI em 682 de 682
  registos e o campo por trás de `materia` está a NULL nos mesmos 682.
- **A lista de tools não muda; muda a razão.** Uma causa falsa manda arrumar o problema errado e
  deixa o certo de pé - e esta arrumava para sempre o único caminho até aos **649 acórdãos
  uniformizadores do STJ**.
- `buscar_qualificada` devolve **erro de contrato explícito**, não vazio: fica fora por ser
  chamada inútil, **não** por mentir, ao contrário de `buscar_por_citacoes` e
  `obter_versoes_qualificada`, cujas tabelas têm zero linhas e cujo vazio afirma algo falso sobre
  o Direito. O servidor deixou de a tratar como beco.

### Notas
- Versão nova porque a 1.2.0 **já estava publicada** com o texto antigo: mesmo número com
  conteúdo diferente faria quem compara versões concluir que tinha a correção sem a ter.

## [1.2.0] - 2026-07-28

### Alterado
- Mesma alteração da gémea Claude, e os ficheiros das skills são byte-idênticos entre os dois
  plugins de propósito: `allowed-tools` reduzido às quatro modalidades que o corpus português
  serve (`buscar_semantica`, `buscar_hibrida`, `buscar_fts`, `buscar_regex`); saem
  `buscar_por_citacoes`, `obter_versoes_qualificada` e `buscar_qualificada`.
  > ⚠️ A razão que esta versão publicou para `buscar_qualificada` era **falsa**, e os três casos
  > foram tratados como se fossem o mesmo, o que também não é verdade. Corrigido em **1.2.1**.
- Filtro por tribunal pelo slug `pt_<x>`, inequívoco por construção. A sigla nua era armadilha
  (`STJ` resolvia para o órgão brasileiro e devolvia zero em silêncio); corrigido na origem em
  2026-07-28 com resolvedor por linha, mas só depois do servidor atualizado - e a skill diz isso
  em vez de prometer o estado futuro. Deduplicar por `link_completo` (grafia dupla de keyspace,
  logo repetição).
- Janelas por tribunal medidas na base, incluindo a fronteira dura do Tribunal Constitucional
  (1983-1998). A tool de estado está degradada e a skill di-lo; `qualificadas` devolve 682 e o
  número publicável são os 649 do STJ (art. 686.º do CPC).

## [1.1.0] - 2026-07-25

### Removido
- Skill `consultar-legislacao-pt` e toda a promessa de legislação na vitrine (nome, descrição,
  palavras-chave, fontes, prompts sugeridos). O lançamento PT sai **juris-only**: das normas
  portuguesas na base, nenhuma tem dispositivos indexados e apenas 0,50% tem corpo de texto, e não
  existia caminho da pesquisa para o texto (o leitor endereçava por coordenadas brasileiras). As
  três tools correspondentes já tinham saído do perfil `pt` do servidor, o que deixaria esta skill
  a mandar chamar tool inexistente.
- **Não é "em breve".** Voltará quando houver dispositivos PT efetivamente indexados **e** um
  vocabulário de endereçamento português no leitor - as duas condições, nunca só uma.

## [1.0.1] - 2026-07-23

### Alterado
- Marketplace próprio, totalmente separado do Brasil: `github.com/rafaelob/iajus-plugin-public-pt`
  (`codex plugin add iajus-pt@iajus-pt`). Deixa de ser distribuído no marketplace brasileiro.

## [1.0.0] - por publicar

### Adicionado
- Primeiro lançamento do plugin PT (variante Codex).
- Servidor MCP remoto `iajus-pt` (`https://pt.mcp.iajus.com.br/mcp`), autenticado por OAuth 2.1
  (chave `ik_*` como alternativa de canal privado).
- Skills pt-PT: `pesquisar-jurisprudencia-pt`, `consultar-legislacao-pt`, `estado-corpus-pt`.
