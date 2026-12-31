# IAJUS - Jurisprudência PT (plugin Codex)

## Licença

O código e as instruções de pesquisa deste pacote são licenciados sob Apache-2.0. Consulte [`LICENSE`](LICENSE) e [`NOTICE`](NOTICE) para o âmbito do pacote e os componentes excluídos.

A licença deste pacote abrange apenas os ficheiros do próprio pacote. O servidor MCP IAJUS, as suas APIs, as fontes e o corpus jurídico que o sustentam são proprietários da Celeris Juris Tecnologia e Inteligência Jurídica LTDA e não são licenciados por este pacote. O acesso segue os planos, a autenticação, os limites e os termos IAJUS.

Pesquise e cite **jurisprudência portuguesa** no Codex, através do servidor MCP
remoto da IAJUS. As instruções de pesquisa orientam o agente a verificar o registo e a
proveniência da ligação e a nunca citar de memória.

## O que inclui

- **Servidor MCP remoto** `iajus-pt` (`https://pt.mcp.iajus.com.br/mcp`) com `pesquisar_decisoes`, `pesquisar_precedentes` e `consultar_acervo` para a jurisprudência PT. Numa conta com plano pago, o servidor apresenta ainda mais nove ferramentas de jurisprudência; duas delas, a pesquisa por citações e o histórico de versões, ainda não têm dados.
- **Quatro instruções de pesquisa em português de Portugal:**
  - `pesquisar-jurisprudencia-pt` - acórdãos e decisões singulares do STJ, Tribunais da Relação (Lisboa,
    Porto, Coimbra, Évora, Guimarães), STA, TCA-Sul e Norte, Tribunal Constitucional e Conflitos
    via DGSI, e Tribunal de Contas via TCJure; acórdãos uniformizadores de jurisprudência (AUJ).
    Por tema, frase exata ou número escrito no texto, com a ligação de origem quando disponível.
  - `verificar-citacoes-pt` - veredicto por citação (CONFIRMADA / DIVERGENTE / NÃO LOCALIZADA /
    NÃO VERIFICÁVEL / FORA DE ÂMBITO) contra o registo e a ligação de origem.
  - `estado-corpus-pt` - a cobertura do acervo PT agora (`consultar_acervo`), com o instante de cada medição.
  - `fora-de-ambito-pt` - que ferramentas cada conta tem, o que esta superfície NÃO serve (legislação,
    doutrina, vigência, relações entre decisões) e como responder sem citar direito português de memória.
- **Espécies separadas:** acórdão, decisão singular ou sumária, acórdão uniformizador e acórdão do
  Tribunal Constitucional são pedidos, lidos e citados como o que são, à maneira portuguesa.
  Sentenças de primeira instância não constam do acervo.
- **Roteiros por tarefa** na skill de pesquisa: dossiê, uniformização de jurisprudência, conferência
  de citações e teste de uma tese.

## Fontes

- **Jurisprudência:** DGSI (www.dgsi.pt) - bases dos tribunais superiores e das Relações.
  Para o Tribunal Constitucional, `dgsi.pt/atco1` é um **espelho histórico**; o portal em
  `tribunalconstitucional.pt` é a fonte oficial. A skill conserva este rótulo de proveniência
  em vez de presumir que toda ligação DGSI tem a mesma natureza.
- **Tribunal de Contas:** TCJure (`tcjure.tcontas.pt`), não DGSI.

Esta superfície é **de jurisprudência**. Não serve legislação portuguesa, doutrina, vigência
de normas nem relações entre decisões: para o texto de uma lei, a fonte oficial é o Diário da
República (diariodarepublica.pt). As três ferramentas de qualquer conta não leem a íntegra de uma
decisão: devolvem o sumário e excertos. Numa conta com plano pago, `obter_texto_acordao` lê a íntegra
quando o acervo a tem.

## Como ligar

A autenticação é **OAuth 2.1** e o `.mcp.json` deste plugin já aponta para o servidor PT. O Codex só
abre o início de sessão sozinho quando o plugin é instalado pela interface (`/plugins` na TUI,
app ou IDE). Instalado pela linha de comandos (`codex plugin add`), execute uma vez:

```bash
codex mcp login iajus-pt
```

O navegador abre em `app.iajus.com.br`; o token fica guardado no Codex e renova-se sozinho.
Um **401** significa sessão OAuth em falta ou expirada: execute o comando de novo e reinicie a
sessão.

## Dados, privacidade e suporte

- **O que o IAJUS conserva no servidor:** nas ferramentas de consulta ao acervo
  (`pesquisar_decisoes`, `pesquisar_precedentes`, `consultar_acervo`), o texto da consulta pode
  ser conservado após um filtro automático de dados pessoais e credenciais. Esse filtro não
  garante anonimização. Também ficam registos de utilização (ferramenta, recortes como o
  tribunal e o ano, data, hora e resultado). Nas pesquisas híbrida e por sentido, o texto pode
  ser enviado a subcontratantes externos de vetores (OpenAI ou Google) apenas para gerar o vetor
  de pesquisa.
- **Política de privacidade:** <https://iajus.pt/privacidade>.
- Não inclua dados pessoais, credenciais nem outros dados sensíveis nas consultas.

## Notas

- **Pesquisa incompleta:** quando uma parte da pesquisa não termina, o assistente usa o que veio, diz
  o que faltou e continua apenas com o cursor devolvido, sem apresentar o resultado como completo.
- O conector pesquisa em seu nome e nem todas as ferramentas são apenas de leitura. `pesquisar_decisoes` e
  `consultar_acervo` só leem; `pesquisar_precedentes` pode encaminhar registos de baixa confiança
  para nova verificação.
- Vocabulário e direito **português** (não brasileiro): acórdão, Tribunal da Relação, DGSI,
  ECLI, descritores, acórdão uniformizador de jurisprudência.

Página inicial: https://iajus.pt
