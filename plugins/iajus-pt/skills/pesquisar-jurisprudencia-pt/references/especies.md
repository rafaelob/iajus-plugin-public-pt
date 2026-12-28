# Espécies do ato: pedir, ler e citar

Cada registo tem uma espécie, e ela muda o que o ato prova e a forma de o citar. Não chame acórdão ao que não o é, nem junte espécies diferentes numa lista sem dizer qual é cada uma.

## Como saber a espécie

1. Use `especie` ({codigo, nome, grupo}) quando vier no registo.
2. Sem `especie`, o campo `tipo` não chega: no acervo português vale acordao_colegiado em todos os registos, incluindo decisões singulares. Veja então o sumário e o excerto:
   - se disserem «decisão singular», «decisão sumária» ou que o relator decidiu sozinho, é uma decisão singular;
   - se mostrarem que foi o coletivo a decidir («acordam», «em conferência»), é um acórdão;
   - se nada disserem e o registo for de um tribunal superior, apresente-o como acórdão «segundo o registo» e, quando a espécie for decisiva para a peça, peça a confirmação na ligação de origem.
3. O órgão também conta. pt_cnpd (Comissão Nacional de Proteção de Dados), pt_mptcasul (Ministério Público junto do TCA Sul), pt_cada (Comissão de Acesso aos Documentos Administrativos) e outras entidades administrativas não são tribunais: os seus atos não são acórdãos. pt_tad é um tribunal arbitral; pt_julgados_paz e pt_jdgpj (cláusulas contratuais gerais) podem trazer decisões que não são de um tribunal superior. Sem `especie`, nomeie nestes casos o órgão e escreva «espécie não indicada».
4. Não deduza a espécie da classe do processo, do nome do relator nem de um número parecido.

`especies_pesquisadas`, quando vier, diz o que a pesquisa cobriu. Lista vazia quer dizer que a espécie pedida não é servida: não é um zero.

## Espécies

| Espécie | O que é | Como pedir | Como citar |
|---|---|---|---|
| Acórdão | decisão de um coletivo de juízes: Relações, STJ, STA, TCA, Tribunal Constitucional, Tribunal dos Conflitos, Tribunal de Contas | pesquisar_decisoes; código acordao | «Acórdão do Tribunal da Relação do Porto, de [data], proc. n.º [número], relator: [nome]» |
| Decisão singular (também dita decisão sumária) | decisão do relator, sozinho, num tribunal superior | pesquisar_decisoes; código decisao_singular | «Decisão singular do Tribunal da Relação de Lisboa, de [data], proc. n.º [número], relator: [nome]». Nunca «acórdão», nunca «a Relação acordou» |
| Acórdão uniformizador de jurisprudência (AUJ) | acórdão do STJ, ou do Pleno de uma secção do STA (artigo 152.º do CPTA), que resolve uma divergência de jurisprudência | pelo número, pesquisar_precedentes com tipo auj; por tema, pesquisar_decisoes, código acordao_uniformizador | «Acórdão uniformizador de jurisprudência do STJ n.º [n/AAAA], de [data], proc. n.º [número]», só se `uniformizador_valido` não for falso; ver «Uniformização no STA» |
| Acórdão do Tribunal Constitucional | decisão sobre a constitucionalidade de uma norma | pesquisar_decisoes, com tribunal pt_tc | «Acórdão do Tribunal Constitucional n.º [n/AAAA], de [data], proc. n.º [número], relator: [nome]» |
| Acórdão do Tribunal Constitucional com força obrigatória geral | declara a inconstitucionalidade ou a ilegalidade da norma para todos, e não só naquele processo | o mesmo; código acordao_forca_obrigatoria_geral; só `especie` ou o texto devolvido o provam | como o anterior, com as palavras «com força obrigatória geral» |
| Sentença | decisão de um juiz de primeira instância | não consta do acervo português | se o utilizador a trouxer: «Sentença do [tribunal, juízo], de [data], proc. n.º [número]», sem «relator» |

Os códigos desta tabela só servem se o esquema da ligação os listar: ver «Pedir uma só espécie».

Use os termos portugueses. «Decisão monocrática», «súmula», «repercussão geral» e «tema repetitivo» são do direito brasileiro: se o utilizador os usar, diga qual é o termo português mais próximo ou que a figura não existe em Portugal.

## Uniformização no STA

O STA também uniformiza jurisprudência, em recurso próprio, decidido pelo Pleno da secção. Se um registo do STA (pt_sta) vier com `uniformizador_valido` falso, leia o motivo no aviso:

- se o aviso disser que não houve decisão de uniformização, ou se o texto mostrar que o recurso não foi admitido ou que não havia contradição, é um acórdão do STA, não um uniformizador;
- se o aviso disser apenas que a uniformização cabe ao Supremo Tribunal de Justiça, isso não prova que a citação esteja errada. Veja se o texto devolvido mostra o Pleno a uniformizar. Se mostrar, cite-o como «Acórdão do Pleno do STA, em recurso para uniformização de jurisprudência»; se não, cite-o como acórdão do STA e escreva «uniformização não confirmada».

## Pedir uma só espécie

- Em pesquisar_decisoes, envie filtros.tipo só se o esquema da ligação listar o código da espécie pedida, e use esse código, um por chamada.
- O código acordao não inclui os uniformizadores nem os acórdãos do Tribunal Constitucional com força obrigatória geral. Para todos os acórdãos, pesquise sem filtros.tipo e separe as decisões singulares; em alternativa, faça uma chamada por código.
- O valor acordao_colegiado não separa espécies: todos os registos o têm, incluindo as decisões singulares. Se for o único da lista, ou se o campo for texto livre, pesquise sem filtros.tipo e leia a espécie de cada registo; outro valor seria recusado ou daria um zero enganador.
- Quando a ligação não deixar pedir só decisões singulares, tente também modo textual com «decisão singular» ou «decisão sumária» em consulta, com frase_exata; um acórdão que apenas menciona a expressão não é uma decisão singular.
- Uma pesquisa sem resultados de uma espécie não prova que não existam decisões dessa espécie.

## Montar a citação

- Se `citacao` vier, use-a como veio. O que estiver em `citacao_faltam` não veio: não o complete de memória.
- Sem `citacao`, use esta ordem: espécie e tribunal, número do acórdão se o houver, data do julgamento, processo n.º, relator, ligação de origem. Omita o que não veio e diga o que falta.
- Junte o ECLI só se vier no registo. Não o construa a partir do número do processo nem da ligação.
- O número do AUJ e o do acórdão do Tribunal Constitucional não são o número do processo.

## Apresentar

- Separe por espécie, nesta ordem: acórdãos uniformizadores, acórdãos do Tribunal Constitucional, outros acórdãos, decisões singulares, atos de entidades que não são tribunais. Omita o grupo vazio.
- Não some espécies numa contagem única sem dizer quantas são de cada uma.
- Uma decisão singular mostra como um relator decidiu, não a posição do coletivo.
- A espécie não resolve sozinha a força do ato: diga qual é, sem afirmar que uma prevalece sobre a outra.
