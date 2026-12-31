# IAJUS Portugal: jurisprudência portuguesa no seu assistente de IA

Este é o catálogo oficial do plugin **IAJUS Portugal**. Liga o seu assistente (Claude Code, Codex ou ChatGPT) ao acervo português do IAJUS: acórdãos e decisões singulares dos tribunais superiores e das Relações através da DGSI, acórdãos uniformizadores de jurisprudência e verificação de cada citação no registo e na ligação de origem. As instruções de pesquisa orientam o assistente a citar apenas os elementos devolvidos, com a respetiva proveniência.

> Procura jurisprudência e legislação do **Brasil**? Esse é um marketplace separado: [github.com/rafaelob/iajus-plugin-public](https://github.com/rafaelob/iajus-plugin-public).

## O que ganha

- **Pesquisa de jurisprudência portuguesa** em quatro modalidades (híbrida, semântica, textual e por expressão), com sumário e ligação de origem quando disponíveis. Para procurar um número de processo, use o texto indexado e confirme o identificador nos metadados devolvidos.
- **Proveniência sem rótulos enganosos**: em resultados do Tribunal Constitucional, `dgsi.pt/atco1` é um espelho histórico; o portal em `tribunalconstitucional.pt` é a fonte oficial. Nos restantes órgãos, a ligação é apresentada como origem, sem presumir oficialidade apenas pelo domínio.
- **Espécies separadas**: acórdão, decisão singular ou sumária, acórdão uniformizador e acórdão do Tribunal Constitucional não se misturam, e cada um é citado à maneira portuguesa. Sentenças de primeira instância não constam do acervo.
- **Conferência de citações**: um veredicto por citação, incluindo se a espécie citada é a real.
- **Leitura da íntegra**: numa conta com plano pago, o assistente lê a decisão inteira, página a página, quando o acervo a tem; nas outras contas, trabalha com o sumário e os excertos e diz que não leu a íntegra.
- **Trabalhos com várias etapas**: dossiê de pesquisa, uniformização de jurisprudência, conferência de citações e teste de uma tese, com quatro subagentes no Claude e roteiros no Codex e no ChatGPT.
- **Acórdãos uniformizadores de jurisprudência (AUJ)**: localize-os pelo número oficial. O resultado traz o sumário e o estado de vigência, que vem como «desconhecida» quando a fonte não o confirma. Não há histórico de redações, e o plugin não presume a vigência: confirme o estado na fonte competente indicada para o órgão.
- **Limites às claras**: se a pesquisa não terminou ou há mais resultados, o assistente diz o que faltou e continua a mesma pesquisa, sem concluir que nada existe.
- **Estado do corpus**: confirme a cobertura do órgão e do período antes de concluir que não há resultados.
- **Instruções em português de Portugal** que ensinam ao assistente o método de pesquisa jurídica portuguesa.

## Instalar

### Claude Code (comandos, um de cada vez)

```text
/plugin marketplace add https://github.com/rafaelob/iajus-plugin-public-pt
/plugin install iajus-pt@iajus-pt
/plugin enable iajus-pt@iajus-pt
/reload-plugins
```

O início de sessão OAuth abre no navegador na primeira ligação: autentique-se com a sua conta IAJUS.

### Codex

```bash
codex plugin marketplace add https://github.com/rafaelob/iajus-plugin-public-pt
codex plugin add iajus-pt@iajus-pt
codex mcp login iajus-pt
```

### Outros assistentes (ligação direta ao servidor MCP)

Assistentes que aceitam um servidor MCP por URL ligam-se ao IAJUS Portugal sem plugin, através de `https://pt.mcp.iajus.com.br/mcp` e com autenticação **OAuth 2.1** no navegador. A ligação disponibiliza as mesmas ferramentas de pesquisa jurídica; as instruções de pesquisa do plugin não acompanham a ligação direta.

## Conta e acesso

Crie a sua conta em [iajus.pt](https://iajus.pt). A autenticação é **OAuth 2.1**, com início de sessão no navegador e renovação automática: não precisa de copiar credenciais para um ficheiro. Consulte os detalhes de cada pacote nos ficheiros README de `plugins/iajus-pt` (Claude Code) e `plugins/iajus-pt-codex` (Codex).

## Migração de quem instalou antes da separação

Até 2026-07-23 o plugin de Portugal era distribuído no marketplace do Brasil. Se adicionou o marketplace antes dessa data, remova o marketplace antigo e adicione o desta jurisdição. No Claude Code:

```text
/plugin marketplace remove iajus
/plugin marketplace add https://github.com/rafaelob/iajus-plugin-public-pt
/plugin install iajus-pt@iajus-pt
/plugin enable iajus-pt@iajus-pt
/reload-plugins
```

No Codex:

```bash
codex plugin marketplace remove iajus
codex plugin marketplace add https://github.com/rafaelob/iajus-plugin-public-pt
codex plugin add iajus-pt@iajus-pt
codex mcp login iajus-pt
```

## Suporte

Dúvidas ou problemas: [iajus.pt](https://iajus.pt) ou contato@iajus.com.br.

Política de privacidade: [iajus.pt/privacidade](https://iajus.pt/privacidade). Termos de utilização: [iajus.pt/termos](https://iajus.pt/termos).
