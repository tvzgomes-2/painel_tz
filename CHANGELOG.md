# Changelog e notas de metodologia

O site tem páginas independentes, cada uma com seu próprio número de versão (ver arquitetura em `ROADMAP.md` § 0). Cada página tem a sua seção: **Dados da tese** primeiro (a mais nova), **Rede de empresas** e **Painel Brasil** em seguida. Desde 13/11/2026 o site está na **era Canoa**: as três páginas saem da fase de teste em v1.0.0, na base congelada de 11/11/2026.

# Pesquisa colaborativa (`pesquisa.html`)

## Correção do formulário (2026-12-18)

Reclamação recebida (ver `FEEDBACK.md`): ao clicar em enviar com algum campo esquecido, todo o preenchimento se perdia e era preciso recomeçar.

- **Rascunho no navegador:** cada campo é guardado no `localStorage` a cada alteração e restaurado ao abrir a página; o rascunho só é apagado depois do envio com sucesso. O arquivo anexado não é guardado (limitação do navegador) — a página avisa.
- **Validação própria antes do envio:** o formulário passa a `novalidate` e um script confere os obrigatórios (nome, e-mail, tipo, título, descrição) e o formato do e-mail e do link; lista em português, junto ao botão, o que falta, marca os campos e não apaga nada. O link sem `https://` era uma causa provável de bloqueio sem explicação clara.
- Testado em Chromium sem rede: envio com campos faltando mantém tudo; recarregar a página restaura o preenchimento.
- **Créditos depois da defesa (todas as páginas, 18/12/2026):** no rodapé, "Doutorando" passa a "Doutor" (defesa aprovada em 17/12/2026), inclusive nos modelos `scripts/head.html`, `scripts/head-ge.html` e `scripts/verbetes-fonte.html`.

# Dados e conceitos (`dados.html`, tag Dados; até 13/11/2026, "Dados da tese")

## v1.0.0 (atual — 2026-11-13, em validação; era Canoa)

Página nova, pedida pelo autor em 13/11/2026 ("importante ter um novo painel para downloads dos dados da tese"). É a quinta página do site e, com a saída da fase de teste, abre a **era Canoa** (ver `VERSIONING.md`).

- **Dados e Conceitos fundidos** (decisão do autor, 13/11/2026: "os dados e conceitos deveriam ser fundidos"): a página passa a se chamar **Dados e conceitos**, com duas abas — **Dados da tese** (abre por padrão e em `#dados`) e **Conceitos** (os cinco verbetes, em `#conceitos` ou no `#id` de cada verbete). `verbetes.html` vira um redirecionamento que preserva a âncora (`verbetes.html#regua-analitica` → `dados.html#regua-analitica`); a fonte dos verbetes passa a `scripts/verbetes-fonte.html`. No menu de todas as páginas e no hub, um item só, "Dados e conceitos".
- **Os dois volumes da tese em PDF** (decisão do autor: publicar antes da defesa, com o texto como está): `scripts/build_tese_pdf.py` converte a revisão limpa mais recente de cada volume (hoje a r103, já com as fichas de Wenceslau Braz e Carmo corrigidas pelo chat da tese) para `tese/`, depois de conferir que não há marca de revisão, comentário nem célula cortada. Os botões da página passam a baixar os PDFs (17,4 MB e 12,5 MB). A conversão é do LibreOffice, com substituição das fontes do Word; para a versão final, exportar o PDF pelo próprio Word.
- **Dicionário nas colunas:** na lista de colunas de cada CSV, as que têm entrada no dicionário mostram o rótulo, a fonte e a unidade (Base Municipal v3) ou o preenchimento e exemplos (base de políticas) ao passar o mouse.
- **Sem o bloco "Ressalvas de uso"** e, em "O que ficou de fora", sem os itens dos comprovantes de e-SIC e das três colunas retiradas da Base Municipal v3 (decisão do autor, 13/11/2026): a página deixa de repetir esses trechos do `dados/README.md`, onde eles continuam. Sai também a nota de rodapé sobre como a página é gerada. E a frase sobre baixar arquivo por arquivo e conferir o SHA256SUMS.txt, no quadro "Baixar tudo". A nota dos DOIs fica numa linha só: o DOI da versão já está na citação, e a nota traz só o de todas as versões e as licenças. As abas viram botões grandes (a selecionada em amarelo). Na aba Conceitos, sai o aviso de "liberação progressiva" e o histórico de revisão dos verbetes (decisão do autor).
- **Metadados para buscadores de dados:** a página traz a descrição schema.org do conjunto de dados (Dataset, com DOI, licença, autoria e distribuição), que o Google Dataset Search lê.

- **O que traz:** os oito pacotes da pasta `dados/` (release `dados-v1.0.0`, DOI [10.5281/zenodo.24186039](https://doi.org/10.5281/zenodo.24186039)), cada um com a descrição e o apêndice do `dados/README.md`; arquivo por arquivo, com link de download, tamanho, linhas e colunas (nos CSV, com a lista de colunas) e SHA-256 (clique copia); filtro por nome; a citação pronta para copiar; os dois DOIs (o desta versão e o de todas as versões); o arquivo completo no Zenodo e o ZIP da release no GitHub; "O que ficou de fora" e "Ressalvas de uso", do próprio README do depósito.
- **Gerada, não escrita à mão:** `scripts/build_dados.py` lê `dados/` e nunca escreve nela. Só entram os arquivos versionados no git: os quatro roteiros que o `.gitignore` deixa fora do depósito, por trazerem nomes de sócios no código, não aparecem. Arquivos Markdown (as 315 normas padronizadas) abrem no GitHub, já formatados; os demais são baixados direto.
- **Dados pessoais:** a varredura de `scripts/pessoas_fisicas.py` não acha nenhum nome de sócio pessoa física na página.
- **Título e citação compatíveis com a tese** (pedido do autor, 13/11/2026): o depósito passa a se chamar como a tese — "Transporte público em crise: o papel dos grupos econômicos nas experiências de Tarifa Zero no Brasil — dados, scripts e painel da tese de doutorado (PGT/UFABC)" — em `CITATION.cff` (com a tese em `references`) e em `.zenodo.json`, que vale a partir da próxima release. A página traz **duas citações**, cada uma com botão de copiar: a da tese (ABNT; folhas e data da defesa [A CONFIRMAR] depois da defesa) e a dos dados (DOI da versão). **Os dois volumes da tese** têm botão previsto: o `build_dados.py` liga o botão quando o PDF estiver em `tese/` (`Tese - Volume I - Texto.pdf`, `Tese - Volume II - Apêndices.pdf`); até lá, ele aparece desativado, com "disponível depois da defesa".
- **Subtítulo alinhado com a tese** (decisão do autor, 13/11/2026): no hub e no Painel Brasil, "A influência dos grupos econômicos…" passa a "O papel dos grupos econômicos nas experiências de Tarifa Zero no Brasil", como na capa da tese.
- **Chamada para os dados** (pedido do autor, 13/11/2026): no hub, um bloco em destaque logo abaixo da apresentação, antes dos cards ("Os dados da tese são abertos", botão "Ver e baixar os dados"); no Painel Brasil, na Rede de empresas, nos Verbetes e na Pesquisa colaborativa, um bloco com o botão "Baixar os dados", junto ao rodapé. Mesmo estilo nas cinco páginas.
- Menu do site com o novo item **Dados** em todas as páginas; card próprio no hub, que também passa aos números da base de 11/11 (173 universais, 45 parciais, 6 encerradas, barra nas cores de dado do painel) e à era Canoa. Os **Verbetes** passam aos mesmos números (operador documentado: 99 políticas; empresas de grupo operam 19 das 173 universais, Seção 6.6) e o da régua analítica deixa de dizer que o painel publica só a régua descritiva; a faixa "Versão de teste" sai de todas as páginas.


# Rede de empresas (`rede-ge.html`, tag GE; até 23/10/2026, "Rede da ARS")

## v1.0.0 (atual — 2026-11-13, em validação; era Canoa)

Saída da fase de teste (decisão do autor, 13/11/2026: "saímos da versão de teste!"). Pelo `VERSIONING.md`, o lançamento é a v1.0.0.

- **Sem mudança de número:** a Tabela mestre v5 (17/10/2026) é a versão fechada que a tese usa na base de 11/11/2026 (327 grupos, 1.040 empresas dos grupos, 361 holdings). Os builders (`build_rede_ge.py`, `build_patrimonio.py`) foram rodados de novo e devolvem **o mesmo conteúdo**; mudam só a ordem das ligações e, por décimos, as coordenadas do layout da rede, que não são determinísticas. Ficam os JSON da v0.2, para não mexer no desenho à toa.
- Sai a faixa "Versão de teste"; selo `rede · v1.0.0`; menu com **Dados**; rodapé aponta para o pacote 4 da página de dados (as tabelas da rede sem nomes de sócios pessoas físicas).
- **Varredura de dados pessoais** (`scripts/pessoas_fisicas.py`, contra os 85.845 nomes completos de sócios PF do quadro de sócios recortado): nenhum nome de sócio PF fora de razão social de empresa ou de nome de mercado de grupo. Cinco nomes de mercado são o nome completo do fundador ou controlador; ficam pela decisão 1b do autor (23/10/2026) e pela regra do prompt de 13/11 ("o nome de mercado dos grupos e a razão social das empresas podem ficar"), mas estão listados no resumo da rodada para o autor confirmar.

## v0.2 (2026-10-24; validada e publicada em 2026-10-30, commit `94eea96`)

- **Nome de mercado como nome principal** em toda a página (tabela, ficha, listas de centralidade, território, busca); o rótulo do cálculo (holding ou sobrenome) fica embaixo, em cinza. Antes, a rede mostrava "Grupo Carvalho / Mobi" e as listas "Rrf Participacoes Ltda." — o leitor via dois grupos onde havia um. Nomes de mercado repetidos (ramos da mesma família) levam o rótulo depois de um ponto.
- **Chegada pelo Painel Brasil:** o endereço `rede-ge.html#mun-<código IBGE>-<nome>` abre a busca por município já preenchida; se nenhum grupo tem endereço ali, a página diz isso e lembra que ausência de endereço não é ausência de operador.
- **1.040 empresas**, como na tese: a contagem passa a sair da Tabela mestre v5 (a soma por grupo dava 1.039).
- Menu único, prévia de link, cartões em duas colunas e abas legíveis no celular.

## v0.1 (2026-10-23, primeira versão publicada, Era Bicicleta)

**Nome:** a página se chamava "Rede da ARS" até a publicação; o autor a renomeou para **Rede de empresas** (23/10/2026). ARS (análise de redes sociais) segue como nome do método, dentro dela. O arquivo continua `rede-ge.html`.

Primeira versão da página irmã do Painel Brasil, a partir do rascunho de julho (Fase 9 do ROADMAP). Leva ao site o Capítulo 6 da tese — quem controla o transporte coletivo, quanto concentra e onde está — e recebe a análise de grupos econômicos que saiu do Painel Brasil em 23/10/2026.

- **O que a tese encontra**, no alto da página: 327 grupos com 1.039 das 7.681 empresas do recorte; 316 unidades de controle; os 26 grupos que detêm metade do capital declarado (22 unidades, entre 19 e 26 conforme a confiança); e estabelecimento em 1.042 municípios, onde vivem 136,8 milhões de pessoas.
- **A rede interativa** (pedido do autor, 23/10: "a rede está meio tosca, fixa, não conseguimos dar zoom"): zoom pela roda, pelos botões e por pinça no celular; arraste do fundo para mover a vista e de um grupo para soltá-lo da vizinhança (a simulação de forças o devolve ao lugar com suavidade); botão de tela cheia (Esc sai); busca de grupo por rótulo ou nome de mercado, que centra e acende a vizinhança. O layout passa a ser calculado na página — Fruchterman-Reingold por componente, com folga pelo raio e atração da ligação fraca reduzida pelo grau, para as "panelinhas" de sócio compartilhado não virarem novelo — e os componentes são empacotados na proporção do quadro. Controles: tamanho por nº de empresas ou capital; cor por topo do capital, unidade de controle, linhagem, federação ou componente (com legenda); ligar/desligar cada tipo de ligação e exigir um mínimo de sócios em comum; mostrar os 235 grupos sem ligação numa grade sob a rede. Rótulos pelo nome de mercado, aparecendo conforme o zoom.
- **Forças ajustáveis** (pedido do autor: "uma unidade de gravidade e repulsão para os grupos se reorganizarem"): modo "forças livres", com controles de repulsão, gravidade e comprimento da ligação que reorganizam a rede ao vivo; "Reorganizar" embaralha e deixa as forças acharem o arranjo; "Desenho original" volta ao empacotamento por componente. Com os grupos sem ligação ligados, eles entram na simulação.
- **Medidas da rede (ARS)**, calculadas na página: densidade, grau médio, componentes, maior componente, os grupos mais conectados (grau) e os mais intermediários (intermediação de Brandes, sem peso), com a ressalva de que ligação por sócio compartilhado é vínculo fraco. A ficha ganha a posição do grupo na intermediação e o componente.
- ~~**A rede como janela**, e não tela cheia (9.6): os 92 grupos com alguma ligação, em 16 componentes desenhados à parte e empacotados — o layout de 22/10, num cálculo só, espalhava os componentes até as bordas. Ligação rosa = mesmo bloco de controle (43); cinza = sócio compartilhado (221). O layout é calculado no build (9.4).~~ (superado pela rede interativa acima; o layout do build segue como semente)
- **Ficha do grupo**: empresas, empresa central, contagens de sócios, sócios-ponte e de articulação, densidade e ligações (ampliada abaixo).
- **Tabela dos 327 grupos**, ordenável, e **"Onde os grupos estão"**: os de maior alcance territorial e a busca por município — o que o Painel Brasil mostrava, agora com a Tabela mestre v5 (out/2026) em vez do levantamento de ago/2026 (796 municípios).
- **Aba "Além do ônibus"** (Seção 6.4), pedida pelo autor em 23/10 ("adicionar a camada de empresas fora das de transporte — holdings, fundos, financeiras, construtoras") e, no mesmo dia, juntada a esta página ("queria que esses dois fossem a mesma página"): a página passa a ter duas abas, **Quem controla** e **Além do ônibus**, com links de ida e volta entre a ficha do grupo nas duas. Recalculado e conferido com a tese: 784 vínculos de sócio pessoa jurídica levam a 487 CNPJs — 126 empresas dos próprios grupos e 361 holdings (269 limitadas, 84 S.A. fechadas, 8 sociedades simples; nenhuma aberta, nenhum fundo; a tese diz 360 e anota a recontagem de 361); 1.164 empresas de 28 setores fora do transporte com sócio em comum com as holdings (863 ativas); das 255 "financeiras", 242 são holdings e 13 finanças em sentido estrito. A aba traz a cadeia em desenho (grupo → empresa de ônibus ← holding ← sócio oculto → empresa de outro setor), os setores, a rede grupo–holdings–empresas de cada grupo com a lista por setor, o ranking dos grupos e os encontros entre unidades de controle fora do ônibus (2º nível; a tese lê a fusão no 3º). A pessoa que liga a holding à empresa de outro setor nunca aparece (só a contagem de sócios em comum); razão social com nome de pessoa sai mascarada (36); situação processual sai da razão social. Dados: `build_patrimonio.py` → `patrimonio.json`; lógica em `logic-pat.js`, seção em `secao-alem.html`, montados por `montar_rede_ge.sh`.
- **Fronteira de exposição**, verificada por auditoria no build: nenhum nome de pessoa física, CPF ou CNPJ, nenhuma narrativa de conduta e nenhum cruzamento grupo × adoção da Tarifa Zero, que é o teste da hipótese. **Nome de mercado e capital social por grupo voltam** (decisão do autor, 23/10: "reverter os dois"). O nome de mercado sai limpo: só o nome comercial, sem os parênteses e as notas da tabela mestre (nomes de sócios, rodadas de auditoria, falência, venda, licitação, "vínculo suspeito"); onde o nome comercial é o nome do fundador ou controlador (Grupo Jacob Barata), ele é publicado como marca (decisão do autor); o tipo da linhagem Lessa Carvalho, que apontava para uma pessoa, vai na forma neutra "partilha familiar" (decisão do autor); "em recuperação judicial" sai das razões sociais. O build falha se reaparecer nome de pessoa conhecido ou palavra de narrativa.
- **Do grupo à federação** (pedido do autor: "incorporar os agrupamentos"): a escala de confiança A–E, com o efeito de cada grau na contagem; o funil da concentração em cada leitura, que reproduz a Tabela 5 da tese exatamente (327/26/0,683 · 316/22/0,697 · 306/19/0,711 · 243/6/0,797, maior 22,1%) — C e D são encadeados por união-busca, e o Gini conta as unidades de capital zero; as 22 unidades de controle com metade do capital; as 3 famílias de controle (A), as 14 linhagens (C) e as 20 federações (D), todas clicáveis.
- **Ficha ampliada**: nome de mercado, capital (R$ mi e % do setor), unidade de controle com o grau e os grupos fundidos, família de controle, linhagem e federação (marcada como articulação, não controle).
- **Mapa dos municípios do grupo selecionado** (pedido do autor): contornos das UFs e um ponto por município com estabelecimento, sobre os 1.042 de presença em cinza, e a **lista completa** agrupada por UF (antes cortada em 14). Para unidades com mais de um grupo, alterna entre "este grupo" e "toda a unidade". No computador a ficha fica fixa ao lado da rede.
- **Tabela** ganha nome de mercado (sob o rótulo), capital, unidade de controle; passa a abrir ordenada por capital.
- **Achado para a tese:** a página conta 1.042 municípios com presença de grupo e a tese, 1.040; a diferença são Poxoréu/MT e Santa Izabel do Pará/PA, que não casaram por grafia no cruzamento da tese. [A CONFIRMAR]

---

# Painel Brasil (`painel.html`, tag TZ)

## Política de versionamento

Regra completa (fases, patch/minor/major, hierarquia de precedência, nota de remapeamento v1/v2/v3 → v0.1/v0.2/v0.3) em [`VERSIONING.md`](./VERSIONING.md). A regra é uma só para todas as páginas do site; o que muda é que cada página conta seu próprio número.

## v1.0.0 (atual — 2026-11-13, em validação; era Canoa)

**O painel passa à base congelada de 11/11/2026, a mesma da tese, e sai da fase de teste.** Pedido do autor em duas partes: o prompt de 13/11/2026 (`01 - Projeto/Prompt — painel na base de 11-11-2026 (outra frente, 13-11-2026).md`, no cofre), que pedia a v0.16, e a decisão do mesmo dia de sair da versão de teste, que faz desta a v1.0.0.

**Antes de trocar a fonte, a conferência de reprodutibilidade.** `montar_html.sh` sobre `build/` e os crosswalks da v0.15 gera arquivo `cmp`-idêntico ao `painel.html` do commit `13bdd09` (7.412.275 bytes). A reconstrução completa a partir das fontes, porém, não se refaz: a v0.15 foi montada da cópia viva da base-mestre de 22/10, que não foi congelada, e o congelamento de 21/10 ainda não tinha a coluna da hipótese pré-e-SIC. Por isso, daqui em diante, o build lê o **congelamento** e não a cópia viva.

**Fontes trocadas** (cada builder diz no topo de onde lê; nada em `dados/` foi alterado):

| Bloco | Até a v0.15 | Na v1.0.0 |
|---|---|---|
| Base-mestre (`build_data.py`) | cópia viva de 22/10 | `congelamento-2026-11-11` (variável `TZ_CONGELAMENTO` escolhe outro) |
| Régua (`build_camadas.py`) | congelamento mais recente + base viva | congelamento de 11/11, régua e base do mesmo congelamento |
| Arranjo A1–A6 (`build_arranjo.py`) | pacote 5, base de 21/10 | levantamento harmonizado com a base de 11/11 (r102), que já traz Maricá pela operação |
| Destinatário, fórmula, preço/km, custo/hab (`build_remuneracao.py`), custeio no ato (`build_custeio.py`) | pacote 5 | tabelas do depósito, `dados/5_arranjo_contratos/` (só leitura; `TZ_PACOTE5` volta ao pacote antigo) |
| Fichas (`build_fichas.py`) | Apêndice D da r92 | **Apêndice H da r103**: 187 fichas, base de 11/11 |
| Curva por porte, estatísticas | recalculadas da base nova | idem |

**O que mudou no dado:** 173 universais (1a 152 · 1b 9 · 1c 8 · 1d 4), 8 parciais ativas na base e 6 encerradas. Rio das Flores passa de universal a parcial (2b); Colina, de 2a a 2e; Jeceaba, de 2b a 2a; Aquiraz, de 1c a 1a; Balneário Piçarras, de 1c a 1b; São José da Barra, de 1b a 1c. Régua: 45 parciais, 48 entradas (2e com 5). População com Tarifa Zero universal: 7.393.227 (3,6%). Curva: 9,3% dos 1.488 municípios com indício de sistema (139). Destinatário: 82 das 173 universais pagas pela oferta (47,4%). Quadro 28 da r103: fundo 13 · dotação 70 · orçamento geral 59, e 45 sem fonte apurada.

**Classe por hipótese.** A coleta de e-SIC terminou em 11/11/2026; os 26 pedidos sem resposta que feche o caso viraram **lacuna declarada**, com a classe da hipótese mantida e ressalvada. A marca ◇ passa a vir da coluna da lacuna (26: 24 na camada 1, uma parcial e uma encerrada), e não mais da coluna da hipótese, que segue preenchida em dois casos já fechados (Lagoa da Prata e Sertanópolis, 04/11). Card, régua, leitura, glossário e notas trocam "classificação provisória" por "classe por hipótese".

**Dados pessoais.**
- `build_fichas.py` troca o nome da sócia da Bamonte Transportes pelo cargo nos três trechos da ficha de Alumínio/SP que a nomeiam (o texto do autor: "pela representante legal da Bamonte Transportes Ltda."), e qualquer outro nome completo de sócio PF que sobre fora de razão social e nome de mercado vira "[pessoa física]". O nome não volta no build.
- `scripts/pessoas_fisicas.py` (novo) faz a varredura das páginas geradas contra o quadro de sócios recortado (fora do repositório). No painel, sobram 5 ocorrências, todas na coluna do **prefeito eleito em 2024** (TSE), por homonímia possível com sócios; são dado público de cargo eletivo e ficam.
- Duas fichas do Apêndice H da r103 trazem células truncadas na própria tese (Wenceslau Braz e Carmo: "c", "n", "f", "p" no lugar de régua, ato, verificação e remuneração). As linhas saem do quadro-resumo no painel e o build avisa; a correção é na tese.

**Textos.** Data da base em todas as páginas ("base de 11/11/2026"); notas metodológicas recalculadas (fora de arranjo 97 de 4.632; prestação direta 19,0%, 45 de 237); a nota do denominador deixa de dizer que o índice "ainda não está no painel"; RSL com a r103 (92 dos 173 sem citação: 87 verificados e 5 que entraram depois; a separação 59/22 sai do [A CONFIRMAR], porque o Apêndice C, Seção C.4, a traz item a item); remissões aos apêndices da r103 (fichas no H, RSL no C, Análise XII no B.12); o card do município deixa de citar o "Score de população", que saiu na v0.15. O ano de início passa a ler "dez/2014" e "~2021"; uma nota como "a apurar (MUNIC 2020…)" não vira início em 2020.

**Contrapartida no painel** (decisão do autor, 13/11/2026: "atualizar tudo para base nova", revendo a 12.6). Novo painel na seção 3 do Panorama, "A contrapartida — o que a política exige em troca do recurso": os três estados da regra B.1.3 (com, sem, não apurada) sobre a camada 1 do recorte, os itens (controle social, transparência, desempenho), os municípios com controle social escrito e o cruzamento com os contratos pagos pela oferta (Seção 7.2). Nacional: apurada em 125 das 173, 31 com alguma e 94 sem; controle social em 8, transparência em 12, desempenho em 19, as três só em Cianorte; nos 82 pagos pela oferta, apurada em 67 (6 com controle social, 15 só com transparência ou desempenho, 46 sem) — os números do Volume I r103. A linha entra na ficha do município (com a leitura do ato no ⓘ), na leitura da seção 3 e no quadro-resumo das fichas do Apêndice H; o filtro das fichas passa a cortar só a **posição no plano** analítico (gestão do comum, garantia de receita sem controle, "Bolsa-Empresário"), que segue fora do site. Fonte: `dados/5_arranjo_contratos/destinatario_contrapartida.csv`.

**Resultados das duas réguas no painel** (decisão do autor, 13/11/2026: "deveríamos ter seções nos painéis com os resultados das duas"). A seção 2 passa a se chamar "Como funciona: a régua descritiva" e a seção 3, "A quem serve: a régua analítica". Na seção 3, dois painéis novos depois da contrapartida: **o alvo** (Figura 24 da tese) — setores pelo destinatário do recurso, anéis pela distância da gestão do comum, um ponto por política, branco quando a classe é por hipótese — e **as duas réguas cruzadas** (Quadro 29), destinatário × subtipo de portão, com a coluna "por hipótese". Os dois respondem aos filtros. A regra de posição segue a Seção 7.1: controle social escrito = gestão do comum; só transparência ou desempenho = controle parcial; sem contrapartida = operação pública sem controle, garantia de receita sem controle (pago pela oferta) ou "Bolsa-Empresário" (pago pela demanda); fora do alvo quando o destinatário ou a contrapartida não foram apurados. Nacional, base de 11/11/2026: 110 de 173 posicionadas — gestão do comum 6 (Agudos, Brodowski, Capão Bonito, Cianorte, Irati, São João Del Rei), controle parcial 20, operação pública sem controle 36, garantia de receita sem controle 46, "Bolsa-Empresário" 2; cruzamento 1a × oferta 71, 1a × pública 63, 1a × demanda 2, 24 por hipótese — os números da Seção 7.6 do Volume I r103. A ficha do município ganha a linha "Posição no plano"; o filtro de frases de posição nas fichas do Apêndice H foi desligado (`RE_ANALITICA` fica só como registro); o verbete da régua analítica, o glossário e as notas deixam de dizer que a posição está fora do painel.

**Base legal na base de 11/11/2026** (pedido do autor). `scripts/build_legislacao_base.py` (novo) substitui a cadeia `build_legislacao.py` + `build_legislacao_padrao.py`, que lia o levantamento de 18/09 e uma tabela consolidada que saiu do cofre. Lê a base congelada (ato vigente, legislação, link, confiabilidade, norma lida, mecanismo de custeio) e o catálogo das normas padronizadas do depósito: 187 políticas — 123 com a norma lida, 46 políticas sem norma, 18 com a norma não localizada —, e a ficha de cada município passa a linkar as 301 notas padronizadas das 148 políticas que as têm (no GitHub, já formatadas). O texto de trabalho da base (alertas, marcas de edição) é limpo no build. O glossário troca os números de julho pelos de 11/11.

**Saída da fase de teste:** sai a faixa "Versão de teste"; selo `painel · v1.0.0`; rodapé com a era e a base; "protótipo de trabalho" vira "instrumento exploratório da pesquisa"; links para a página de dados no cabeçalho e no rodapé; menu com **Dados**.

**Rodada de revisão geral (13/11/2026, a pedido do autor: "aplique/corrija o que for possível").**
- **Painel mais leve, autocontido** (decisão do autor: "manter autocontido, mas limpar dados pesados"): de 7,6 MB para 4,7 MB. Sai a **matriz origem-destino** (726 KB; as linhas de desejo no mapa e as listas de destinos na ficha — fica a parcela de ocupados que trabalha fora do município); saem do bloco de dados as **22 colunas que o painel não usa** (`scripts/exportar_colunar.py`, que falha se uma delas voltar a ser usada) e os números com casas demais ficam com 5 algarismos significativos; a partição modal vai em colunas. O que ainda pesa: geometria (1,2 MB), base municipal (1,9 MB), fichas (0,5 MB).
- **Grupo do operador na ficha** (decisão do autor): onde o operador é empresa de grupo (Maricá, Forquilhinha), o texto fica com o nome do grupo e um link para ele na Rede de empresas; o código GE sai.
- **Levantamentos de casos na ficha:** quais levantamentos anteriores registram cada política (Santini, NTU, inventários acadêmicos), da base de 11/11 — ou que nenhum registra, quando o caso entrou pela busca da pesquisa (Seção 5.1). Substitui o crosswalk de fontes de julho, que cobria 63 das 187 políticas.
- **Literatura por município:** a contagem que vale passa a ser a da linha "Literatura (revisão sistemática)" de cada ficha do Apêndice H (81 dos 173 universais citados, como na tese); a lista de trabalhos é a que o painel consegue ligar a um item do corpus.
- **Acessibilidade:** os sete filtros ganham rótulo ligado ao campo; nenhum texto abaixo de 11 px.
- **Build:** `scripts/build_tudo.sh` monta o site inteiro na ordem certa e para no primeiro erro, com a conferência automática contra o congelamento (`scripts/conferir_congelamento.py`: 193 linhas e 18 números canônicos) e a varredura de nomes de sócios. Números do hub e dos verbetes passam a sair dos dados (`scripts/atualizar_numeros.py`). Scripts que herdariam dado antigo vão para `scripts/_aposentados/`. As 34 entradas do registro de decisões anteriores a 23/10 vão para `ROADMAP-arquivo.md`.
- **Regra de atualização** (decisão do autor, em `VERSIONING.md`): o site fica no congelamento que a tese cita; o que chega depois vai para o Registro de alterações pós-congelamento e entra com o próximo congelamento e a próxima release.
- A revisão semanal automática das sextas foi **pausada até a defesa** (decisão do autor), porque o roteiro dela era o da fase de teste.

**Conferência painel × congelamento** (`03 - Dados/Congelamento da base — 11-11-2026.md` e `dados/1_politicas/tz_base_mestre_2026-11-11.csv`):

| Indicador | Congelamento de 11/11 | Painel v1.0.0 | Leitura |
|---|---|---|---|
| Linha a linha (193 linhas) | situação, aba e subtipo | iguais nas 193 | = |
| Em escopo · ativas · encerradas | 187 · 181 · 6 | 187 · 181 · 6 | = |
| Camada 1 | 173: 1a 152 · 1b 9 · 1c 8 · 1d 4 | idem | = |
| Parciais ativas na base | 8 (Dom Silvério, Jeceaba, Monte Mor 2a; Casimiro de Abreu, Guapimirim, Rio das Flores 2b; Palmas 2c; Colina 2e) | idem | = |
| Encerradas | Ubiratã, Porto Real, Jaboticabal, Paulínia, Pirapora do Bom Jesus, Getulina | idem | = |
| Aba 2 da régua | 45: 2a 4 · 2b 10 · 2c 28 · 2d 1 · 2e 5 | idem | = |
| Regulamentadas não implantadas · pistas | 2 · 2 | 2 · 2 | = |
| Lacuna declarada | 26 | 26 (◇) | = |
| UF dos 187 | SP 65 · MG 36 · PR 25 · RJ 20 · SC 13 · RS 6 · GO 5 · CE 4 · ES 3 · MS 3 · BA 2 · RO 2 · MT 1 · PI 1 · TO 1 | idem | = |
| População dos 187 | 21 · 45 · 76 · 29 · 16 | idem | = |
| Ano de início dos 187 | ≤2000 7 · 2001–12 13 · 2013–19 31 · 2020–22 40 · 2023 40 · 2024 9 · 2025 30 · 2026 12 · NA 5 | igual, salvo 2020–22 39 e NA 6 | **diferença de 1:** Mandirituba ("a apurar (MUNIC 2020 já declara isenção…)"): o script do congelamento lê 2020 dentro da nota; o painel não |
| Prestação (eixo 2) | direta 63 · contrato 82 · locação 21 · não apurada 21 | não exibida; o painel mostra o arranjo A1–A6 do levantamento harmonizado: A1 61 · A2 6 · A3 26 · A4 43 · A5 32 · A6 5 · não apurado 14 | classificações diferentes; o A1–A6 é o do Volume I (Seção 5.6). A tese diz 32 concessões no quadro-resumo e 31 no texto da Seção 5.6 (o texto conta só as ativas) |
| Operador com CNPJ · operador em grupo | 99 · 20 (21 na Tabela 6, com Maricá) | não exibidos: grupo econômico fica na Rede de empresas, sem cruzamento grupo × Tarifa Zero | — |
| Contrapartida (camada 1) | com 31 · sem 94 · não apurada 48 | idem (painel novo na seção 3) | = |
| Prova de operação, norma lida, PlanMob, nº de levantamentos | no congelamento | não exibidos | — |
| Quadro 28 (r103) | fundo 13 · dotação 70 · orçamento 59 · não apurada 45 | idem | = |
| Curva por porte (r103, Seção 5.4) | 139 de 1.488 (9,3%); 34 abaixo do corte | idem | = |
| RSL (r103, Seção 5.2) | 143 municípios; 92 dos 173 sem citação | idem; o cruzamento próprio do painel acha 70 universais citadas, a tese 81 | diferença conhecida, [A CONFIRMAR] |

## v0.15 (2026-10-30)

**O Panorama vira cinco perguntas.** Parecer externo colado pelo autor para começar a versão: a aba reunia régua, linha do tempo, UF, porte, contratos, remuneração, custeio e população numa fileira longa, e o leitor precisava percorrer quase tudo para achar uma pergunta.

- **"Quem é alcançado" reformulada** (pedido do autor, 30/10: "colocar as pessoas que estão no piso e as que são alcançadas nas parciais"): a seção 5 vira uma escada **do piso à Tarifa Zero universal**, por portão de acesso, na ordem da Seção 4.4 da tese. Piso federal (65+ 22,3 mi; dia de votação 154,3 mi) e patamar estadual/metropolitano (idosos no intermunicipal até 13,0 mi; passe estudantil até 2,1 mi; BRT Metropolitano de Belém até 2,2 mi) vêm da Tabela 3 (Apêndice A.19), fixos e nacionais; as parciais por subtipo (tetos) e a universal (7,4 mi) são calculadas da base e respondem aos filtros. Selos de **quem** e **quando** em cada linha, todas as barras na escala da população do Brasil, nada somado (as populações se sobrepõem), o DF tratado como município (Vai de Graça em 2c), fecho com a citação da tese. Sai o painel de população v1 (proxy "estudo_total" de BH e Uberlândia, que já não tinha casos na base).
- **Dispersão quadrada e com as parciais** (pedido do autor, 30/10): a área do gráfico é sempre quadrada (até 620 px de largura, centralizada; no celular ocupa a largura) e os 44 municípios com Tarifa Zero parcial entram em laranja, entre a nuvem e as universais, com contagem própria na legenda.
- **Literatura do município numa lista única** (pedido do autor, 30/10): na tabela e na ficha, os trabalhos que só mencionam o município deixam de ficar num bloco recolhido à parte; vêm na mesma lista, depois dos que estudam ou analisam, com o selo de grau.
- **Cabeçalho com síntese:** uma frase de abertura ("O painel mostra onde a Tarifa Zero existe, como é operada e quem financia o serviço") e **quatro destaques com denominador e data no próprio cartão** — 174 políticas universais em vigor (de 187 verificadas, retrato de 21/10/2026); 7,4 mi de moradores (3,6% da população); 74 de 174 (42,5%) com operador privado pago pela oferta; 3,1% dos 5.570 municípios e, em linha menor, 9,4% dos 1.488 com indício de sistema de ônibus (140 casos — outro denominador). Os 44 parciais ficam fora da fileira: são levantamento exploratório. Os destaques respondem ao recorte; a linha do indício de sistema só existe no nacional.
- **Panorama em cinco seções** (a barra de atalhos saiu na rodada de observações): 1 Onde e quando (UF, linha do tempo, porte) · 2 Como funciona (a régua) · 3 Quem opera e recebe (arranjo e remuneração) · 4 Quem paga e quanto custa (quilômetro, custo por habitante e custeio) · 5 Quem é alcançado (população, que volta de Sobre os dados).
- **Leitura em três partes em cada seção — o que mostra, resultado, ressalva.** O resultado é sempre o do Brasil e é **calculado dos mesmos dados dos gráficos**, não digitado; cada contagem diz se é de políticas, de municípios ou de entradas na régua, e o arranjo conta as 187 verificadas enquanto a remuneração conta as 174 universais em vigor, como os gráficos de cada uma. As notas longas ficam em "Como ler este gráfico", recolhidas.
- **Duas escalas, dois nomes:** "Condição de acesso à gratuidade" (a régua descritiva) e "Segurança do custeio" (a escala de compromisso, Quadro 28) — antes, "régua" sozinha fazia parecer uma escala só.
- **Corrige a população:** o bloco de população somava as 6 encerradas como se tivessem Tarifa Zero (7,7 mi); agora soma só as universais em vigor e bate com o cartão (7,4 mi).
- **7,4 mi conferido com a tese:** mesma base do Capítulo 5 (174 municípios, mediana de 26,1 mil habitantes, maior Caucaia com 355,7 mil; Censo 2022, 203,1 mi no país). A tese não publica o total; o painel o deriva.
- **Cartão de presença:** no nacional, o número principal passa a ser a fração dos **sistemas de ônibus** — 9,4% (140 dos 1.488 municípios com indício de sistema); na linha menor, 3,1% de todos os municípios e os 34 casos abaixo do corte do índice (autor: "quantos % dos sistemas de ônibus?"). Pela declaração à MUNIC seriam 143 de 1.727 (8,3%).
- **Aba nova, Literatura** (autor: "RSL não está incorporada"): a revisão sistemática da Seção 5.2 e do Apêndice B — funil (183 registros → 121 fichados → 81 no corpus), os quatro estratos (23/12/28/18), itens por ano, a matriz de fatores do Quadro 7 (impulsionam × limitam, com achado próprio) e os 81 trabalhos com busca. `build_rsl.py` lê o pacote 6 e a matriz de fatores e **falha se as contagens não baterem com a tese**. Os municípios citados (143; São Paulo 23, Maricá 17…) vêm do texto da tese: o cruzamento item a item não está no pacote e não foi refeito. [A CONFIRMAR: a classificação empírico × teórico (59/22) item a item.]
- **Dispersão com variáveis à escolha** (autor: "queria que fosse possível selecionar variáveis"): os dois eixos escolhem entre as métricas da comparação e a população, com botão de troca; escala log para PIB, receita própria e população; corte só da cauda extrema.
- **Rodada de observações do autor (24/10), parcelada:**
  - **Navegação com a hierarquia certa:** as abas (navegação principal) ganham peso — maiores, em blocos, a ativa em amarelo; os atalhos das seções do Panorama perdem o amarelo e viram links discretos ("Ir para 1. Onde e quando…"); os números das seções ficam neutros.
  - **A literatura de cada município passa a ser a da RSL** (autor: "literatura aqui não responde à RSL"): a coluna "Literatura · fontes" da lista e a ficha listam os trabalhos do corpus cujo fichamento menciona o município, com o grau da menção (estuda o caso · analisa · menciona de passagem); as fontes do levantamento de casos (inventário FFPT, notícias) ficam ao lado, com esse nome. Ligação fichamento → item pelo `rsl_id` do cabeçalho da ficha e, na falta dele, por sobrenome + ano quando único. Por esse cruzamento, 70 dos 174 municípios com TZ universal aparecem em algum trabalho; a tese, pelo Apêndice B, conta 88 [A CONFIRMAR].
  - **Ficha do município compacta** ("muito longo e tornou a página desproporcional"): altura limitada ao lado do mapa, com rolagem própria, e cinco blocos recolhidos — ficha da política (Apêndice D), contrato e arranjo, indicadores, deslocamentos, literatura e fontes.
  - **Um nome só: "Universal"** ("diversos nomes para mesma coisa" · "um nome só: Universal"): as categorias são **Universal**, **Parcial** e **Encerrada** em etiquetas, legendas, lista e ficha-resumo (a situação "Ativa" do Apêndice D aparece como "Universal em vigor" ou "Parcial em vigor"); nas frases, "Tarifa Zero universal". Saem "TZ ativa", "Ativa" e "TZ universal".
  - **De volta à identidade visual da pesquisa** ("excessivamente amarelo"): a regra é preto + uma cor de destaque, com preto e rosa como universais. Estrutura e navegação passam ao **rosa** (aba ativa, marcadores, bordas de ênfase, resultado de cada seção, selo da versão) e as linhas estruturais ficam neutras; o amarelo fica só onde a identidade o põe — alerta (faixa de versão de teste) e uma palavra do título. Nos dados, **uma cor por categoria em todos os gráficos**: Universal = verde (o acesso), Parcial = laranja, Encerrada = rosa — antes o universal era verde no mapa e amarelo na régua, na dispersão e na adoção por porte. O sublinhado da página atual no menu passa a rosa nas cinco páginas.
  - **Amarelo e rosa dividem o destaque** (autor: "podemos manter o amarelo, gosto dele, mas não só ele como destaque"): o amarelo marca navegação e títulos — aba ativa, página atual no menu, marcador dos títulos, topo dos destaques, selo da versão; o rosa marca as ênfases de conteúdo — resultado de cada seção, quadros de nota, etiquetas, bloco aberto da ficha. Os dados seguem com uma cor por categoria (Universal verde, Parcial laranja, Encerrada rosa).
  - **Só a RSL na literatura** ("podemos eliminar o fonte e deixar só o RSL"): a coluna da lista vira "Literatura (RSL)" e a ficha deixa de listar as fontes do levantamento de casos (inventário FFPT, notícias de origem); o bloco da ficha passa a "Literatura e legislação".
  - **Sai a barra de atalhos do Panorama** ("pode tirar essa barra"): as cinco seções ficam numeradas no próprio título; cada uma tem "↑ topo" para voltar ao início da aba.
  - **Aba Literatura mais enxuta:** sai o quadro dos quatro estratos de busca e a coluna "Estrato" da lista ("para o leitor comum isso não importa"); o detalhe fica no Apêndice B.
- **Explorar com uma ficha só** (autor: "muito ruim termos duas fichas"): a ficha do Apêndice D deixa de abrir numa gaveta à parte e entra no card do município, recolhível, com os indicadores num segundo bloco. **Linhas de desejo desligadas por padrão** ("estão atrapalhando"): ligam pela caixa "mostrar as linhas de desejo no mapa", na parte de deslocamentos.

## v0.14 (2026-10-24)

Correções da análise crítica do site publicado (pedido do autor, 24/10: "faça as correções").

- **Menu único** em todas as páginas (Painel Brasil, Rede de empresas, Verbetes, Contribua), com a página atual marcada; saem os "← voltar ao site" de cada página.
- **O painel ganha título próprio — "Painel Brasil"** —; antes repetia o título do hub ("Transporte Público em Crise"), e quem vinha do hub não percebia que tinha mudado de página.
- **Prévia de link:** ícone, descrição e imagem de compartilhamento (`assets/og/compartilhar.png`) em todas as páginas.
- **Aviso de carregamento** enquanto os dados dos 5.570 municípios chegam (o painel embute vários MB).
- **Cartões em duas colunas no celular.**
- **Textos:** "3,2% % com histórico" vira "3,2% dos municípios com histórico"; a linha "n" quebrada do Comparar vira "Municípios comparados: TZ universal 174 · Não-TZ, mesmo porte 5.337"; o vocabulário passa a ser **TZ universal** (saem "TZ ativa", "Ativa (universal)").
- **O bloco "Score: população abrangida"** sai do Panorama e vai, recolhido, para Sobre os dados — era nota de método, não achado.
- **Parecer externo (GPT, 24/10), incorporado:**
  - **"Como os números se relacionam"**, sob os cartões e respondendo ao recorte: a base verificada tem 187 políticas (174 universais, 7 parciais, 6 encerradas); os 44 casos parciais da régua são essas 7 mais 37 municípios da busca exploratória da camada 2, fora da base; 2 regulamentadas não implantadas e 2 pistas ficam fora das duas contagens. Antes o leitor precisava cruzar abas e notas.
  - **Denominador no cartão de percentual** ("3,2% dos 5.570 municípios do Brasil têm ou tiveram TZ universal (180)"); o PIB per capita sai dos cartões (fica no Comparar) e os seis cartões ficam numa linha só, sem cartão órfão.
  - **"⚠ n pequeno"** na comparação por faixa de porte quando há menos de 5 municípios com TZ na faixa (em Santa Catarina, três faixas têm um caso só).
  - **Lista municipal em ordem alfabética** por padrão, com ▲▼ no cabeçalho ordenado.
  - **Ponte para a Rede de empresas** na ficha de cada município ("Que grupos econômicos têm endereço em …?"), com a ressalva de que endereço não comprova operação. O painel continua sem nomes de grupo (decisão de 23/10); o link abre a busca por município da Rede.
  - **Apresentação resumida também no computador**, com "ler mais".

## v0.13 (2026-10-23, lançamento de teste, Era Bicicleta)

**Rodada de alinhamento com a tese (r92) para o lançamento de teste.** O painel deixa de ser uma página longa e vira **quatro abas** — Panorama, Explorar, Comparar TZ × Não-TZ e Sobre os dados —, com o filtro fixo no topo e o recorte ativo em etiquetas removíveis (decisão do autor). Toda a página ganha a faixa de "versão de teste".

- **Verbetes, glossário e notas reescritos contra a r92.** Saem os números de julho e a numeração antiga das camadas; a régua analítica volta a ser o plano de dois eixos, só como conceito, sem município (12.6, adiado até a defesa).
- **Régua:** Embu volta (chave por código IBGE; o build falha se um município não casar) e a contagem de parciais fecha com a tese (44); os 31 subtipos por hipótese pré-e-SIC ganham ◇ (12.2); o piso da régua (gratuidade de 65+ e no dia da eleição) aparece sob o gráfico (12.8); a prosa do card passa a ser escrita pelo portão de acesso — o card de São Caetano do Sul dizia "gratuito para qualquer usuário", falso desde 15/07/2026.
- **Arranjo contratual** (12.4), **adoção por porte** entre todos os municípios e entre os 1.488 com indício de sistema (12.9, só agregados — o índice é de artigo inédito), **ficha lateral do município** (12.10, Apêndice D) e **remuneração do operador e custeio** (12.11, Capítulo 7 e Seção 7.5), sem contrapartida nem posição no plano analítico.
- **Comparar:** tudo responde ao recorte, e o controle "comparar dentro da mesma faixa de porte", ligado por padrão, reproduz o Gráfico 15 da tese (de 100 a 500 mil habitantes, 11,8% × 19,2% de uso do ônibus).
- **Região e UF redesenhadas** (UFs dentro da região; camada 1 — o Sudeste passa de 118 para os 113 da tese).
- **Os grupos econômicos saem do painel** e vão para a Rede da ARS (decisão do autor), inclusive a lista no card do município: o bloco `data-grupos` deixou de ser embutido.
- **Celular verificado** (4.3): sem rolagem lateral; a apresentação rola 427 px antes da primeira aba, contra 1.271 px antes.
- **RSL:** Cardozo et al. (2024 e 2025) entram nas referências; NTU 2023 → 2024 em 25 entradas.
- **Colunas novas na base:** `tz_prov` e `tz_prov_txt` (subtipo provisório e a hipótese pré-e-SIC). A base sai de 61 para **63 colunas**.

## v0.12 (2026-10-23)

**A régua descritiva passa a ter gráfico próprio, no cabeçalho.** Pedido do autor: *"mudamos a lógica da régua de classificação, o gráfico da régua deveria aparecer logo aqui no cabeçalho"*, com a seta sobre a faixa de cartões do topo. O gráfico entra exatamente ali — abaixo dos cartões, acima da barra de filtros — e não dentro de um painel recolhível no meio da página, porque a régua é o critério que organiza todo o resto do painel: quem lê os números de capa precisa ver, na mesma tela, de que universo eles saem.

- **A barra é a escala, não um ranking.** Os segmentos vão, da esquerda para a direita, do desenho sem nenhum portão de acesso (1a, ausência) até o desenho em que um portão decide quem viaja ou quando (2e, finalidade), na ordem da régua e com a cor esquentando junto — amarelo nos universais, laranja e rosa nos parciais, cinza nas encerradas. Reordenar por tamanho destruiria a única informação que a figura carrega.
- **Classifica o desenho, não o status.** Por isso as 6 encerradas aparecem à parte, em cinza, e os 4 casos fora da escala (`Regulamentada — não implantada` e `Pista (a verificar)`) não entram: não há desenho em operação para classificar. A v0.11 tinha uma nota que os contava como "sem subtipo apurado" — era falso e saiu.
- **A barra e o cartão "TZ parciais" fecham o mesmo número, de propósito.** As duas contagens passam a sair da mesma função (`camadasFor()`): **43 parciais** no cartão e **43** na régua. Na primeira versão a régua lia o subtipo direto da base-mestre e exibia **7** — o leitor via 7 aqui e 43 ali, sem nenhum jeito de saber qual valia.
- **46 entradas de subtipo para 43 municípios**, e a nota embaixo do gráfico diz por quê: Belo Horizonte e Brasília acumulam mais de uma camada, e contam uma vez como município e uma vez em cada camada.
- Responde ao recorte dos filtros como os cartões (Brasil 174 universais / 43 parciais → MG 34 / 2).
- **Coluna nova na base:** `tz_regua_sub` (`Régua — subtipo` da base-mestre) passa a ser exportada pelo `build_data.py` junto de `tz_regua_aba`, que já vinha da v0.11. A base sai de 60 para **61 colunas**.

## v0.11 (2026-10-22)

Sincronização com o cofre depois de 20 dias (a base-mestre foi editada em 22/10; o painel rodava com a fotografia de 02/10) **e uma correção de taxonomia que muda o número de capa**: 187 casos na planilha, mas **174 ativas + 6 encerradas = 180 no universo universal**, porque 7 ativas são parciais pela régua.

**A correção de taxonomia (decisão do autor, 22/10/2026):**

- A coluna `Situação` da base-mestre **mudou de sentido** em out/2026: hoje diz que a *política* está ativa, e são as colunas `Régua — aba`/`Régua — subtipo` que dizem se o desenho é universal ou parcial. O `build_data.py` lia `Situação` direto, então 7 casos parciais entravam na contagem de TZ **universal**: Palmas/TO (domingos e feriados, 2c), Monte Mor/SP (Tarifa do Bem, 2a), Dom Silvério/MG (2a), Colina/SP (2a), Jeceaba/MG (2b), Casimiro de Abreu/RJ (2b) e Guapimirim/RJ (2b). Passam a `tz_status = 'Parcial (ativa)'` e migram para a régua descritiva.
- Efeito: **ativas de 181 para 174**, universo de 187 para 180, população com TZ universal ativa de 7,9 mi para **7,4 mi**, e os casos parciais no painel de 33 para **42**.
- Isso dissolve, de quebra, a contradição de Monte Mor (`Situação = Ativa` **com** `Fim = 2025-11-01`): lida pela régua, a linha é coerente — o fim marca o encerramento da fase *universal*, e desde 01/11/2025 o desenho é 2a.

**A régua estava com a numeração errada no painel — os códigos significavam o oposto:**

- A régua foi renumerada no cofre em 13/09/2026 e propagada em 20/09, mas o `camadas_tz.json` do painel era de 04/09. Resultado: o painel exibia **`2a = Temporal (dias)`** enquanto a régua vigente chama **2a de grupo social** e temporal-dias de **2c**. Mesmos códigos, sentidos trocados.
- Novo `scripts/build_camadas.py`: a camada passa a ser gerada da aba "2 Parcial" de `Tipologias TZ - consolidado.xlsx` (arquivo canônico da régua, lido do congelamento mais recente, que tem manifesto SHA256), na numeração vigente — 2a grupo social, 2b espacial, 2c temporal-dias, 2d eventos, 2e finalidade. De 36 municípios na numeração velha para **44 na atual** (46 entradas). A aba eleitoral fica fora, como decidido em 07/10.
- O filtro "Régua descritiva (camada)" e os rótulos do card passam a usar os 5 subtipos atuais.

**Status novos da base-mestre, tratados explicitamente (decisão do autor, 22/10/2026):**

- `Regulamentada — não implantada` (2 casos — Aparecida/SP): o card diz que **há norma aprovada e a operação não começou**, e que o caso entra na contagem quando houver início comprovado.
- `Pista (a verificar)` (2 casos — São Sebastião da Grama/SP, rebaixada em 16/10): o card diz que é **indício sem prova de operação**, nem TZ nem negativa.
- Antes, as duas caíam no texto de fechamento "nenhuma política mapeada" — falso justamente nelas.

**Ano início em texto livre:** a base passou a usar o campo para anotar pendência (`[A CONFIRMAR]`, `não apurado`, `a apurar (MUNIC 2020 já declara isenção a toda a população)`). O painel imprimia cru ("tem Tarifa Zero universal desde a apurar (MUNIC 2020…)"). Agora a prosa usa só ano de 4 dígitos e, quando não há, diz que a data não está determinada; a tabela mostra "a apurar" com o valor original no *title*; o card de detalhe mantém o texto da base, rotulado como anotação.

**O que mudou no universo, com origem:** 11 entradas (entre elas **São Caetano do Sul/SP de volta como universal**, 1c, decisão do autor de 20/09), 2 saídas (Aparecida/SP e São Sebastião da Grama/SP), 4 encerradas que voltaram a ativas (Palmas/TO, Picos/PI, Tijucas do Sul/PR e Monte Mor/SP — as três primeiras com log de decisão entre 24/09 e 06/10) e 7 correções de ano/fim (Holambra/SP de 2007 para 1994, Paulínia/SP com fim de 1997 para 2018, Tarumã/SP de 2025-08 para 2019, entre outras). Conferido linha a linha contra a coluna `Status no log`: **toda mudança tem decisão datada na fonte** — nenhuma é artefato de edição.

**Pendência aberta:** os dois arquivos canônicos do cofre divergem em **Guapimirim/RJ** — `Tipologias TZ - consolidado.xlsx` lista o município em "1 Universal" sem subtipo, enquanto a base-mestre diz "2 Parcial / 2b" com log "em verificação". O painel segue a base-mestre (que é o que produz os 174 aprovados) e marca a camada com flag de divergência. Não resolvido aqui.

**Também nesta versão:** a duplicata de Palmas-TO no arquivo-mestre, pendência aberta desde a v0.1 e repetida em toda nota metodológica desde então, **não existe mais** — o build acusa zero duplicatas de `cod_ibge`.

## v0.10 (2026-10-02)

**Pederneiras/SP entra como Tarifa Zero universal ativa.** Achado da revisão semanal de 02/10: o município zerou a tarifa do transporte coletivo em **25/09/2026**, gratuidade para toda a população em todas as linhas municipais, **custeada integralmente com recursos próprios da prefeitura**, dentro de um **contrato de transição de um ano firmado por licitação** que antecede a concessão definitiva. Operadora: **Futura Transportes**. No painel constava como `Não TZ`, sem entrada em nenhum crosswalk.

- `tz_status` `Não TZ` → **`Ativa`**; `tz_ano` → **2026**; `tz_operador` → **Futura Transportes (Privada)**.
- **Universo universal: 177 → 178 municípios** (168 ativas + 10 encerradas, era 167 + 10).
- População vivendo com TZ universal ativa: **7.068.026 → 7.112.853** (Pederneiras, 44.827 hab., Censo 2022).
- `build/stats.json` regerado por `build_stats.py` (102,4 → 102,8 KB); `painel.html` 6.235.188 → 6.235.647 bytes.
- Estrutura de banco intacta — 59 colunas, mesmas de v0.9. É enriquecimento de dado, que na fase de prototipagem soma +0.1 como qualquer mudança (ver `VERSIONING.md`).

**Fontes.** Notícia regional (JCNET/SAMPI Bauru e 96FM Bauru, 25/09/2026) e DBTV, todas descrevendo o mesmo ato: início em 25/09, gratuidade total, custeio municipal próprio, contrato de transição de um ano. **Não foi localizado número de lei ou decreto** — por isso `legislacao_tz.json` **não recebeu entrada**, em vez de receber uma norma presumida. A norma fica como lacuna declarada, não como dado inventado.

**Build canônico pela segunda vez consecutiva.** `build_stats.py` → `montar_html.sh` rodaram de ponta a ponta com os JSONs intermediários já presentes em `build/` desde a v0.9. Verificação pós-build: `head.html` é prefixo exato de `painel.html`, `logic.js` embutido sem alteração, os **9 blocos de dados** validam com `json.loads`, e os **38 `id` de elemento são exatamente os mesmos de v0.9** — nenhum perdido, nenhum ganho.

**⚠️ A correção precisa subir para o cofre.** O patch desta versão foi aplicado em `build/municipios_dados.json`, que é **produto** de `build_data.py` a partir da base-mestre `Municípios TZ - consolidado.xlsx`. Enquanto Pederneiras não entrar na planilha do cofre, **o próximo rebuild completo desfaz esta versão**. Mesma natureza da pendência de `Presidente Kennedy|RJ` registrada em 25/09.

**⚠️ O que continua fora, sem mudança:** a **régua descritiva** (camada preenchida em 178/178 linhas na tabela consolidada contra 36 publicadas em `camadas_tz.json`) e as **notas metodológicas**, que seguem citando "169 municípios (159 ativas + 10 encerradas)" — agora a **três** correções de distância do dado (175 em v0.6, 177 em v0.9, 178 aqui) —, "33 municípios com TZ parcial" contra 34 no cartão da própria página, os percentuais de sede × satélite, modelo de prestação e REGIC nível 5, a descrição de São Caetano do Sul como "Ativa", e a contradição interna sobre Teresina/PI (excluída do universo num parágrafo, usada como exemplo de cidade-polo com TZ no parágrafo seguinte). É texto do autor; a revisão semanal registrou em 11/09, 18/09 e 25/09 e segue aguardando autorização para reescrever.

## v0.9 (2026-09-18)

**Sincronização com o cofre.** O painel estava rodando com a base-mestre de 09/09; a planilha `Municípios TZ - consolidado.xlsx` foi editada em 17 e 18/09 e o painel não tinha acompanhado. Rodada de rebuild completo pelo pipeline canônico (`build_data.py` → `build_stats.py` → `montar_html.sh`), com o cofre montado ao lado do repositório como os scripts esperam. Estrutura de banco intacta — 59 colunas, mesmas de v0.8; é enriquecimento de dado, que na fase de prototipagem soma +0.1 como qualquer mudança (ver `VERSIONING.md`).

**Universo universal: 175 → 177 municípios** (167 ativas + 10 encerradas, era 165 + 10).

- **Santa Cruz Cabrália/BA — nova, Ativa desde 2025.**
- **Águas da Prata/SP — nova, Ativa desde 2025.**
- **Agudos/SP — ano de início corrigido de 2002 para 2003.**
- **Seis operadores identificados** onde o campo estava vazio: Bela Vista do Toldo/SC (execução direta, locação de micro-ônibus sem motorista), Brotas/SP (frota própria, em terceirização — Pregão 66/2026), Cantagalo/RJ (Sagres → Infinito, contratação emergencial, pregão de longo prazo publicado em 24/04/2026), Lauro Muller/SC (não identificado nas fontes; a lei admite três regimes), Santo Antônio de Posse/SP (Ghilardi Transportes, contratada por licitação — não execução direta) e Tietê/SP (Tieteense, Pregão 39/2022, 7,59% de desconto sobre R$ 7,25/km).
- População vivendo com TZ universal ativa: **7.031.472 → 7.068.026**.
- `build/stats.json` regerado (100,5 → 102,4 KB); `painel.html` 6.194.048 → 6.196.948 bytes.
- **Arthur/Artur Nogueira-SP: duplicata resolvida na fonte** (backup `pre-dedup-arthur-nogueira` de 17/09 no cofre). Resta **Palmas-TO**, com dois episódios de universalidade — o dedup por código IBGE segue tratando sem quebrar.

**O build canônico voltou a rodar.** Desde 26/07/2026 toda mudança vinha sendo replicada à mão em `head.html` e `painel.html` porque os JSONs intermediários não estavam disponíveis no ambiente da tarefa. Nesta rodada `montar_html.sh` rodou de ponta a ponta: `painel.html` é agora produto do build, não de replicação manual, e os dois lados são idênticos por construção. Verificação pós-build: 9 blocos presentes e validados com `json.loads`, cada um idêntico ao arquivo de origem; `head.html` é prefixo exato do painel; `logic.js` embutido sem alteração; e os **38 `id` de elemento são exatamente os mesmos de v0.8** — nenhum perdido, nenhum ganho.

**Verificação em navegador** (Chromium headless, o painel montado carregado de arquivo local): renderiza 5.570 municípios, 167 ativas e 177 no universo universal; mapa desenhado (5.599 paths) e os três SVGs de gráfico presentes; busca por município responde; `auditarReferencias()` devolve 0 citações sem referência e 0 referências sem citação; nenhum erro de console além dos 404 dos logos, que só existem porque o teste carregou o HTML sem a pasta `assets/`.

### 2ª passagem, mesmo dia — legislação padronizada e tabela consolidada incorporada

Mesma rodada de v0.9, não versão nova (mesmo critério do v0.4 em 27/07/2026: nada foi publicado entre as duas passagens). A pedido do autor: **deixar a norma padronizada para consulta ao selecionar o município.**

**O problema, medido.** As 173 strings de norma disponíveis (65 do painel + 108 da tabela consolidada do cofre) usavam **11 grafias para 3 tipos normativos** — "Lei", "Lei Municipal", "Lei Ordinária", "Lei Ordinária Municipal", "Lei Municipal Nº" são todas lei ordinária municipal —, número com e sem separador de milhar ("2199" e "5.149") e data em três formatos (28 por extenso, 5 em DD/MM/AAAA, 30 apenas `/ano`), com meses ora capitalizados ora não.

**`scripts/build_legislacao_padrao.py` (novo).** Roda depois do `build_legislacao.py`, que segue sendo a fonte de mecanismo, fundo e ressalvas. Decompõe cada norma em `tipo` / `numero` / `ano` / `data` e grava também a string curta de exibição (`norma`) e a de citação (`norma_ext`), mais `norma_orig` para auditoria. **Decompor em vez de limpar a string** é o ponto: um campo por informação faz a exibição virar decisão do painel, não da planilha.

- **108 municípios com norma** (era 65) — **+42**, e nenhum dos 65 anteriores se perde: a tabela é superconjunto.
- **107 das 108 decompostas** em tipo/número/ano, todas conferindo com o padrão `Tipo nº N/AAAA` (verificado por expressão regular contra os dados publicados, 0 fora do padrão). A única exceção é legítima e fica exibida como veio: *"Ordenança municipal de 1995" (nº não identificado)*, em Paulínia/SP — não há número para padronizar.
- **64 com data completa**; as demais exibem número/ano, que é o que a fonte tem.
- **63 com link para o texto da norma**, que passam a abrir direto da ficha.
- **64 marcadas como `buscada`** — a tabela diz explicitamente "não encontrei". O painel deixa de tratá-las como lacuna de levantamento e passa a dizer que **a ausência é resultado de busca**, que é uma afirmação diferente e mais forte.
- **Confiabilidade separada em rótulo e nota.** O campo da tabela misturava as duas coisas: além de alta/média/baixa, cerca de 30 células traziam frases inteiras ("alta (texto integral lido — Diário Oficial Municipal, edição 2.340, 04/07/2025); ⚠️ operação ainda não confirmada"). O rótulo vai para `conf` (65 alta, 21 média, 11 baixa; "média-alta" e "baixa-média" colapsam para o rótulo mais conservador) e o resto para `conf_nota`, que aparece no tooltip.
- **Norma complementar ganhou campo próprio** (`extra`): casos como Itapeva/SP, onde a célula trazia duas normas na mesma string, deixavam a segunda cair no chão.

**Exibição (decisão do autor, 18/09/2026): formato curto e uniforme.** A ficha mostra sempre `Tipo nº NÚMERO/ANO` — toda linha do mesmo tamanho, para varrer muitos municípios em sequência. A data completa e a grafia de citação vão para o `title` do elemento, junto com a nota de confiabilidade; quando há link, o próprio nome da norma é o link.

**Verificação em navegador:** Maricá exibe `Lei Complementar nº 244/2014` com tooltip "de 11 de setembro de 2014"; Aquiraz, `Lei Ordinária nº 1.279/2018` com link para o portal da prefeitura; Itapeva, `Decreto nº 11.829/2021` mais "Também citada: Lei nº 4.039/2017"; e os dois municípios novos desta versão já entram com norma — Santa Cruz Cabrália com `Lei Ordinária nº 766/2025` e Águas da Prata com `Lei Ordinária nº 2.518/2025`. Sem erro de console; `auditarReferencias()` segue limpa.

**⚠️ Ressalva de dado, não corrigida:** em Itapeva/SP o link da base-mestre aponta para a Lei 4.039/2017, que é a norma secundária, enquanto a norma exibida é o Decreto 11.829/2021. É divergência da fonte, não do build.

**⚠️ O que continua fora:** a **régua descritiva**. A mesma tabela traz camada preenchida em 178/178 linhas (uma ainda como "a classificar") e o painel publica `camadas_tz.json` com **36** municípios. Incorporar exige decisão de vocabulário: os rótulos da tabela ("universal", "procedimento", "espacial (periférico)", "grupo social (residência)", "universal (histórico — encerrado)") não são a régua 2a/3/4 do painel, e o mapeamento entre as duas é escolha de método. Fica para v0.10.

**⚠️ Também não corrigido, pelo mesmo motivo de sempre:** as notas metodológicas seguem citando "169 municípios (159 ativas + 10 encerradas)" — agora a **duas** correções de distância do dado (175 em v0.6, 177 aqui) —, além dos percentuais de sede × satélite, modelo de prestação e REGIC nível 5, e da nota que descreve São Caetano do Sul como "Ativa". É texto do autor; a revisão semanal registrou em 11/09 e 18/09 e aguarda autorização para reescrever.

## v0.8 (2026-09-09)

Entrada da **matriz origem-destino de trabalho** do Censo 2022: duas listas na ficha de cada município, linhas de desejo no mapa e uma variável nova de coloração. Adiciona coluna ao banco e um bloco de dados — na fase de prototipagem qualquer mudança soma +0.1 (ver `VERSIONING.md`).

**Dado novo (`build_data.py` → `data-muni`):**

- `trab_fora` — % dos ocupados que trabalham em **outro município** (`md22_trab_outro_munic_pct`). Cobertura 5.570/5.570. É a parcela da mão de obra que uma gratuidade municipal, por definição, não atende inteira; nova opção de coloração do mapa, em escala RdPu, distinta das já usadas.

**Bloco novo (`build_od.py` → `data-od`, 726 KB):** matriz origem-destino por município, nas duas direções, com a relação de cada par com o arranjo populacional (◆ polo do próprio arranjo · ◇ mesmo arranjo).

**⚠️ A matriz sai SUPRIMIDA, e a supressão é parte do dado — não detalhe de conformidade.** A origem é a versão de **acesso controlado** dos microdados da amostra, vinculada a termo de compromisso assinado; o painel é público. Dos 120.435 pares origem-destino do Brasil (fora 3.434 com destino sentinela — exterior e "mais de um município"), **57,6% se apoiam em uma única pessoa amostrada**: a mediana de registros por célula é **1** e o terceiro quartil é 3. Publicar essas células estaria errado duas vezes:

1. **Custódia.** Cruzar município de residência com município de trabalho a partir de um respondente é informação rara o bastante para ser identificável. É o que o termo trata.
2. **Estatística.** Célula com um registro tem coeficiente de variação da ordem de 100%. Num painel, ela entra na leitura como se fosse fato. A supressão é a mesma disciplina do piso de CV que já vale para os agregados do SIDRA.

Corte adotado (decisão do autor, 09/09/2026): **top-5 destinos por município e no mínimo 5 registros amostrados por célula**, aplicado à **célula** — portanto igual nas duas direções, para que nenhum par apareça numa visão e desapareça na outra por regra diferente.

| | |
|---|---|
| pares publicados (saída) | **16.560** de 120.435 |
| fluxo retido | **80,3%** do total de pessoas representadas |
| municípios com alguma saída | **5.167** de 5.570 (93%) |
| municípios em branco | **403** — ali a ausência é ausência de medição, não de deslocamento |

Os totais exibidos ("X pessoas trabalham fora") são os de **antes** da supressão, e cada lista declara que fração do fluxo os cinco destinos cobrem — 57% em Sorocaba na direção de saída, 71% na de entrada. O percentual de cada linha **não** vai no arquivo: é `pessoas / total`, calculado no navegador, para não existirem duas versões do mesmo número (e são ~175 KB menos no bloco embutido).

**Interface:** seção "Deslocamento para trabalho" na ficha do município, com as duas listas e o botão "ver no mapa" por direção; **linhas de desejo** no mapa (arco de Bézier, espessura pela **raiz** do fluxo — em escala linear a segunda linha seria invisível ao lado de São Paulo), que enquadram a bacia de deslocamento do município ao clique explícito; dois verbetes novos no glossário (matriz OD e arranjo populacional) e a ressalva de supressão nas notas metodológicas.

**A direção de ENTRADA é a que carrega o argumento.** Num município com Tarifa Zero, quem chega de fora paga tarifa intermunicipal para acessar um sistema gratuito; num polo sem TZ, o volume que entra é a mão de obra dos satélites que a gratuidade dos vizinhos não alcança. Sorocaba: 25.582 pessoas saem para trabalhar (São Paulo é o principal destino, 20,6%) contra **40.582 que entram** (Votorantim sozinho responde por 45,8%).

**Dois bugs corrigidos, ambos encontrados em teste de navegador antes de publicar:**

- **O botão "ver no mapa" não respondia ao primeiro clique real.** Depois de escolher o município pela busca, o campo continua com o foco; o primeiro clique em qualquer lugar tira o foco, dispara `change`, que chama `selecionaMunicipioBuscado()` → `renderDetail()`, que reescreve o `innerHTML` da ficha. Entre o `mousedown` e o `click` o botão deixava de existir. Um `.click()` programático funcionava — o que quase deixou o bug passar no teste automatizado. Corrigido em dois níveis: o gatilho passa a escutar `pointerdown` (antes do blur) e `renderDetail` **não reconstrói a ficha quando o município já é o que está na tela**, o que era desperdício a cada tecla digitada e é a causa raiz.
- **Os marcadores de destino engoliam o mapa ao enquadrar.** Eram `<circle>`, e `r` está em unidades do usuário — cresce com o zoom do `viewBox`, ao contrário de `stroke-width` com `vector-effect="non-scaling-stroke"`. Ao enquadrar a bacia de um município, quatro dos cinco destinos desapareciam sob as manchas. Passaram a ser traços de comprimento zero com ponta redonda, que ficam em pixels de tela em qualquer zoom.

**Nota de build:** `build/municipios_dados_col.json` foi regravado sem espaços (`separators`), então **encolheu** de 3,56 MB para 3,20 MB mesmo ganhando uma coluna. O painel montado ficou em **6,19 MB** (era 5,73 MB).

## v0.7 (2026-09-06)

Entrada do **CadÚnico** na base municipal: quatro variáveis novas, uma opção de mapa e uma barra comparativa. Adiciona coluna ao banco — na fase de prototipagem qualquer mudança soma +0.1 (ver `VERSIONING.md`).

**Dados novos (`build_data.py` → `data-muni`), fonte MDS/SAGI (API MI Social):**

- `cadunico_cobertura` — pessoas inscritas / população × 100, competência **ago/2025**. Cobertura 5.570/5.570.
- `cadunico_cobertura_2022` — mesma medida em **set/2022**, a competência que Gonçalves e Santini (2023) usam em Mariana.
- `cadunico_pes` — pessoas inscritas (ago/2025), valor absoluto.
- `cadunico_taxa_atualizacao` — % de famílias com cadastro dentro da janela oficial de atualização; é a medida do **estoque ativo** e o antídoto contra a leitura ingênua da cobertura.

**Interface:** nova opção de coloração do mapa (escala YlGnBu, distinta das já usadas); nova barra na comparação TZ × não-TZ; três linhas na ficha do município; valor no tooltip quando o mapa está colorido por CadÚnico; verbete no glossário.

**Validação antes de publicar:** o agregado nacional bate com o oficial da competência (90,5 mi / 203,1 mi = 44,6% em set/2022). As identidades internas do CadÚnico — faixa 1 + faixa 2 = até ½ SM, e + faixa 3 = total — fecham em 5.570/5.570 municípios nas duas competências.

**Três ressalvas gravadas nas notas metodológicas do painel** (não só aqui): (1) o CadÚnico mede inscrição mediada por capacidade de busca ativa do CRAS, não pobreza; (2) é estoque de cadastros, não fotografia — 62 municípios pequenos passam de 100% de cobertura, e aplicar a taxa de atualização derruba isso para 3; (3) as duas competências não são diretamente comparáveis: desde jun/2023 a renda vem do CNIS quando maior que a autodeclarada (IN nº 1/SAGICAD/MDS), e as réguas se moveram em direções opostas em termos reais — linha da pobreza R$ 210 → R$ 218 (+3,8%), meio salário mínimo R$ 606 → R$ 759 (+25,2%).

**⚠️ A barra comparativa exige cautela e a nota diz isso na cara do leitor.** Mediana bruta: 40,3% (TZ) contra 58,6% (não-TZ). Boa parte é composição — a cobertura cai com o PIB per capita (correlação de postos −0,69) e a TZ se concentra no Sudeste/Sul, de menor cobertura. Controlando por região a diferença encolhe (Sudeste −6,7 p.p.), inverte no Sul (+4,2 p.p.) e persiste no Nordeste (−12,4 p.p.). Não é achado; é ponto de partida para o recorte.

**Correções de ferramenta (dívida técnica, sem efeito no publicado):**

- `montar_html.sh` estava **sem os blocos `data-modal`, `data-grupos` e `data-legislacao`**, que o painel usa desde as Fases 11 e 8.4 — rodá-lo como estava geraria um painel quebrado. Corrigido.
- `remontar_de_painel.py` passa a **preferir a pasta `build/`** quando ela existe, em vez de sempre herdar os blocos pesados do `painel.html`. Sem isso não havia como regerar a base municipal com colunas novas.
- `build_data.py` aceita a variável de ambiente `TZ_VAULT` para apontar o cofre, sem editar o script.

**⚠️ Pendências herdadas, não resolvidas nesta rodada:**

- O badge da interface exibia **v0.5** enquanto o CHANGELOG registrava v0.6 — corrigido agora para v0.7, mas fica o registro de que a v0.6 não atualizou o rótulo.
- A duplicata **Arthur/Artur Nogueira-SP** foi resolvida no cofre em `Tipologias TZ - consolidado.xlsx`, mas **persiste em `Municípios TZ - consolidado.xlsx`** (a fonte deste painel). O dedup por código IBGE segue tratando sem quebrar; é pendência de qualidade na planilha-mestre.
- A nota metodológica sobre São Caetano do Sul ("consta aqui como Ativa") está **desatualizada** — o painel já o classifica como parcial/grupo social. Texto do autor, não reescrito.

## v0.6 (2026-09-04)

Patch de dados — auditoria completa das 208 fichas municipais contra a base-mestre (cofre), com achados gravados e investigação dirigida (WebSearch/WebFetch) de divergências abertas. Estrutura de banco intacta (mesmo schema) — enriquecimento de dados, sem feature nova, entra como patch (ver `VERSIONING.md` § hierarquia de precedência).

**Correções na base municipal (`build_data.py` → `data-muni`):**

- **Itararé/SP:** ano de início corrigido de 2021 para 2022 (nenhuma evidência de operação antes da lei sancionada).
- **Santo Antônio de Posse/SP:** ano de início corrigido de 2024 para 2021 (fonte jornalística especializada + prefeitura, mesma data, 30/06/2021).
- Total de municípios com TZ universal no painel passa de **169 (159 ativas + 10 encerradas)** para **175 (165 ativas + 10 encerradas)** — reflete adições canônicas já feitas ao cofre desde a última atualização do painel (26/08/2026), não só as duas correções acima.
- ⚠️ Confirmada, sem alteração: a duplicata de código IBGE identificada em julho (Palmas-TO, dois episódios de universalidade) tem uma **segunda ocorrência do mesmo tipo**, achada nesta rodada — Arthur Nogueira/Artur Nogueira-SP (mesmo município, duas grafias, ambas "Ativa"/2021). O dedup por código IBGE (`keep='first'`) já tratava isso sem quebrar o pipeline; registrado aqui para constar — é uma pendência de qualidade de dado da planilha-mestre, não deste painel.

**Legislação (`data-legislacao`, 8.4 — 10 de 137 registros resolvidos ou corrigidos):**

- **Resolvidos com fonte nova (norma confirmada ou trocada):** Maricá/RJ (LC 244/2014, não a Lei 2.185/2006), Aquiraz/CE (Lei 1.279/2018, não a Lei 1.174/2016), Itapeva/SP (Decreto 11.829/2021, não a Lei 4.039/2017 — que é só reorganização geral), Eusébio/CE (Lei 1.024/2011, não a Lei 960/2010 — que trata de transporte intermunicipal), Piumhi/MG, Ilha Comprida/SP e Ijaci/MG (normas localizadas onde antes constava "não encontrei").
- **Corrigidos (ano ou data):** Itararé/SP (ano 2021→2022), Santo Antônio de Posse/SP (ano 2024→2021), Pitanga/PR (data da lei: 11/nov→22/dez/2011).
- Cobertura do crosswalk sobe de 62 para **65 normas identificadas em 137** (confiabilidade alta 37→40).
- ⚠️ **O que NÃO foi feito nesta rodada:** a sincronização de 137 para os 155(+) municípios canônicos do levantamento legal — pendência já registrada em `Pendências.md` do cofre, meramente confirmada como ainda aberta, não fechada aqui. Aparecida/SP e Igaratá/SP, por exemplo, têm norma confirmada na base-mestre do cofre mas não entraram neste crosswalk por não estarem nos 137 originais.

**Camadas da régua descritiva (`data-camadas`):**

- **São Caetano do Sul/SP adicionado** (camada 4, grupo social) — universalidade revogada em 15/07/2026; a base principal já registrava isso desde então (`tz_status = "Reclassificada (parcial — grupo social)"`), mas o crosswalk de camadas nunca tinha sido atualizado para refletir a mudança. Antes desta correção, o card do município não mostrava nenhuma camada da régua descritiva para São Caetano.
- Florianópolis continua com o flag "REVER" registrado em v0.4.02 (conflito de status não resolvido) — fora do escopo desta rodada.

**Infraestrutura de build (achado, corrigido nesta rodada):**

- 🔴 **`montar_html.sh` estava desatualizado desde a v0.5 (26/08/2026) — não incluía os blocos `data-modal`, `data-grupos` e `data-legislacao`.** Rodar o script tal como documentado no README teria remontado o `painel.html` **sem partição modal, sem grupos econômicos e sem legislação** — uma regressão silenciosa de três eixos de dado inteiros. Detectado por verificação pós-build (checagem dos 9 blocos esperados) antes de qualquer publicação; corrigido nesta rodada remontando com um script equivalente ao `remontar_de_painel.py` (mesma ordem de 9 blocos), mas alimentado com `build/` fresco em vez de herdar os blocos pesados do painel anterior. **`montar_html.sh` precisa ser atualizado para incluir os 3 blocos que faltam** — não corrigido aqui para não misturar mudança de infraestrutura de build com patch de dados; registrar como pendência.
- Geometria (`geo.topojson`) reaproveitada do `painel.html` anterior — não mudou desde a última publicação, então `preparar_geometria.sh` não foi executado.

**Verificação:** todos os 9 blocos JSON validados individualmente (`json.loads`) e todas as marcas estruturais esperadas (`#grupos`, `#regiaoUf`, `#dispersao`, `#muniSearch`, `#clearAll`) conferidas no arquivo remontado antes de sobrescrever `painel.html`. Sem navegador disponível neste ambiente para verificação visual em Chromium headless (diferente da v0.5) — spot-check feito lendo os blocos de dados diretamente (Itararé, Santo Antônio de Posse, São Caetano do Sul, Teresina, Maricá, Aquiraz, Eusébio, Itapeva).

## v0.5 (2026-08-26)

Fase 11 completa (Blocos 1–3) **mais três itens de dívida antiga** — 3.3, 3.4 e 8.4, abertos desde v0.3 e julho/2026. Ao todo: 5 correções, 5 mudanças de navegação, 2 gráficos que nunca tinham sido feitos e **três dados novos** — partição modal por município, legislação municipal e grupos econômicos do transporte. Este último é o eixo central da hipótese da tese, que até esta versão o painel registrava como "variável ainda ausente". Iteração nova por direito próprio, não sub-patch de v0.4.

**Dado novo — grupos econômicos por município (11.10, 11.11):**

- `scripts/grupos_por_municipio.json` — 796 municípios, 327 grupos, 1.603 pares, chave = código IBGE. Derivado de `_data/Cruzamento GE x TZ (ago-2026)/municipio_x_grupo.csv` (cofre).
- Painel novo "Grupos econômicos do transporte — concentração territorial": top 15 por alcance, responde ao recorte (Brasil 327 grupos → RJ 51 → SE 8 → AC 4), mostrando quantos municípios de cada grupo têm TZ. Maiores alcances: Viação Santa Cruz 58, Eurovida Holding 56, Expresso São Luiz 56, Lessa Carvalho/Aguiar-Carvalho 54, Maldonado 52, Gurgacz 51, Barata 44.
- Seção no card do município. Quando não há grupo mapeado, o card **diz** que o levantamento cobre 796 dos 5.570 e que ausência ali não é ausência de operador.
- **Exposição mínima, por decisão do autor (26/08/2026):** só nome e contagem. Ficam fora do painel CNPJ, capital, porte e qualquer narrativa de caso. O escore `cnpj_nucleo_*` embargado em 26/07/2026 **continua fora** — a decisão não o libera.
- **Homônimos (achado):** 20 nomes são sobrenomes usados por grupos distintos ("Santos" são 7 grupos). O alcance é contado por id de grupo, não por nome, e os ambíguos ganham o código no rótulo. Os 12 maiores não são homônimos, então o topo do gráfico não muda. Ver Pendência 11.15.
- Nota metodológica reescrita: a que dizia "variável ainda ausente" foi substituída por três ressalvas de leitura — cobertura não aleatória, homônimos, e o que o dado não prova (presença societária mapeada ≠ opera hoje ≠ atuou contra a TZ).

**Dado novo — partição modal por município (11.9):**

- `scripts/modal_por_municipio.json` — **5.570 municípios**, cobertura total, chave = código IBGE. Derivado de `_data/sidra_censo2022/censo2022_matriz_modal_por_municipio.csv`.
- Barra empilhada no card do município nos mesmos 5 baldes do gráfico nacional (ônibus, automóvel, motocicleta, ativo, outros), mais a frase do modo principal.
- A soma bruta dos percentuais do Censo varia (mediana 98,75%): os valores são normalizados para 100% e a soma bruta fica no campo `t`. Nos 123 municípios com soma < 95%, o card avisa que normalizou.

**Correções (Bloco 1):**

- **11.2 — ano errado ao lado das citações.** O campo `ano` do crosswalk guarda o ano de adoção da TZ no município, não o de publicação; era exibido colado na citação, de modo que as 5 fontes de Itatiaiuçu apareciam como "(2015)" e "Santini 2019 (2015)" se lia como se fosse a data da obra. O ano saiu da citação e continua onde faz sentido (linha "Início TZ", coluna "Início").
- **11.14 — 10 citações sem referência (regressão de v0.4.05).** A rodada anterior somou 15 fontes ao crosswalk mas deixou `REFERENCIAS_ABNT` com 5 entradas. A lista agora tem 15 e cobre todas as citações em uso; e ficou uma trava: `auditarReferencias()` roda no carregamento e denuncia órfãs no console e na própria seção. Foi a ausência dessa checagem que deixou a regressão passar.
- **11.3 — seção de referências.** Lista única, movida para o fim da página. A segunda lista ("Referências adicionais") saiu: expunha notas internas de trabalho ao leitor ("a conferir antes de citar", "⚠ possível duplicata") e 3 fontes de dado que não são bibliografia de TZ. As pendências bibliográficas em si continuam abertas (Pendência 11.13).

**Navegação e leitura (Bloco 2):**

- **11.4** botão "✕ Limpar tudo" — zera filtros, busca, seleção e enquadramento de uma vez; desabilitado quando não há nada a limpar. O `↺ Brasil` que já existia reseta só o mapa.
- **11.5** busca de município cobrindo os 5.570 — antes, os 5.401 não-TZ só eram acessíveis clicando no mapa. `datalist` preenchido sob demanda (máx. 40 sugestões), não 5.570 `<option>` no DOM.
- **11.6** nomes de fonte de dado saíram dos rótulos de menu e do card; a atribuição vive no glossário (verbete novo "Modelo de prestação") e no rodapé.
- **11.7** camada da régua descritiva virou tag no topo do card, ao lado do status de TZ.
- **11.8** card novo "Com sistema de ônibus declarado" (nacional 1.727), com a ressalva de amostra de 31% no próprio rótulo.

**Dívida antiga quitada — 3 itens que nunca tinham sido implementados:**

- **3.3 — TZ por região e por UF** (aberto desde v0.3). Dois blocos de barras horizontais com a proporção de municípios com TZ *dentro de* cada categoria, o `n` (TZ/total) junto de cada %, respondendo ao recorte. Deixou visível uma assimetria que o painel não mostrava: **RJ com 20,7% dos municípios em TZ (19/92)**, mais que o dobro de SP (9,0%); Nordeste com 0,3% (6/1.794) e 9 UFs zeradas.
- **3.4 — dispersão PIB per capita × motorização** (aberto desde v0.3). Os 5.570 municípios do recorte em SVG: não-TZ em cinza tênue, TZ por cima em amarelo (ativa) e rosa (encerrada). Eixo X em escala log — em escala linear quase todos virariam uma mancha à esquerda. Mostra o que a comparação de medianas comprimia em duas barras: os municípios TZ **não** estão no aglomerado de menor PIB; concentram-se na faixa média-alta, e a sobreposição com os não-TZ é grande.
- **8.4 — legislação da TZ por município** (pedido de 27/07/2026). `scripts/legislacao_tz.json`, extraído do levantamento legal do cofre (jul/2026). Os 137 municípios casaram por código IBGE sem exceção, e os totais batem com o resumo executivo da própria fonte (62 com norma, 75 sem; confiabilidade alta=37, média=22, baixa=3). No card: seção "Base legal" com a norma, etiqueta de confiabilidade, mecanismo de gratuidade (23 casos, extraídos da análise de conteúdo das 62 normas) e fundo municipal criado na própria lei (7 casos). 136 dos 169 municípios TZ têm verbete; nos 33 que entraram depois do levantamento, o card **diz** que não foi verificado, em vez de deixar o silêncio sugerir ausência de norma. Não entram no painel a coluna "Zotero" (controle bibliográfico interno) nem os fragmentos de tarefa das observações; as ressalvas substantivas entram — mostrar "Lei 2.185/2006" para Maricá sem dizer que a fonte aponta a LC 244/2014 seria pior que não mostrar.

**Infraestrutura de build:**

- `scripts/remontar_de_painel.py` (novo) — remonta `painel.html` a partir de `head.html` + `logic.js` + os crosswalks, herdando do painel atual os 3 blocos pesados que só o build gera (`geo.topojson`, `stats`, base colunar). Fecha a brecha que o CHANGELOG registrava desde 26/07/2026: sem a pasta `build/`, cada rodada vinha sendo replicada à mão em `head.html` e `painel.html`, e essa réplica manual é a origem de qualquer divergência entre fonte e publicado. Valida cada bloco como JSON e confere marcas esperadas antes de gravar. Quando a `build/` existir, o `montar_html.sh` segue sendo o fluxo canônico.
- Esta versão foi verificada em navegador (Chromium headless): zero erro de página, os 5.570 registros de modal e 796 de grupos carregados, auditoria de bibliografia sem órfãs, e o "Limpar tudo" restaurando o estado inicial.

## v0.4.05 (2026-08-26)

Sub-patch de v0.4 (mesma exceção do v0.x.NN — precedente v0.4.01, "referências bibliográficas adicionais", ver `VERSIONING.md`): 15 novas entradas de fonte acadêmica no crosswalk `scripts/casos_por_fonte.json`, extraídas do artigo de revisão sistemática do próprio autor sobre a literatura de Tarifa Zero no Brasil (Gomes, 2026 — trabalho da disciplina PGT-092/UFABC, evolução do artigo apresentado no XXIV CLATPU). Estrutura de banco intacta (mesmo schema de fonte) — sub-patch, não patch inteiro.

**Novas fontes linkadas por município** (só onde o artigo nomeia o município explicitamente — nada extrapolado de contagens agregadas):

- Mariana/MG: + Campos et al. 2023, Gonçalves \& Santini 2023, Santini 2023 (dissertação)
- Vargem Grande Paulista/SP: + Landin 2022, Costa \& Sampaio 2024, Gomes et al. 2023
- São Caetano do Sul/SP: + Santini et al. 2024
- Monte Carmelo/MG: + Lopes \& Muniz 2021
- Agudos/SP: + Angelo 2023 (o TCC já cobria o município, mas a entrada nunca tinha sido crosswalkada)
- Maricá/RJ: + Lima \& Kraus Junior 2021
- Caeté/MG, Caucaia/CE, Itapeva/SP: + Pereira 2024 (dissertação — obra diferente do já existente "Pereira 2023")
- Cerquilho/SP: + Gomes et al. 2023
- **Guararema/SP (novo no crosswalk — não tinha nenhuma fonte antes desta rodada):** + Gomes et al. 2023

**Divergências de dado encontradas na checagem cruzada, sinalizadas e não corrigidas nesta rodada** (mesma cautela do caso São Caetano do Sul/Florianópolis, v0.4.02 — ver Pendência 8.7 e nova 8.9 no ROADMAP):

- **Araçoiaba da Serra/SP** é citada no artigo do próprio autor (Gomes, Baiardi \& Zioni, 2023) como um dos 4 casos da macrometrópole paulista, mas `tz_status` no painel é **"Não TZ"** — nenhuma fonte foi adicionada para esse município até confirmação do autor contra a fonte primária.
- **Guararema/SP** — o mesmo artigo (publicado mar/2023) já trata o município como caso de TZ, mas o painel registra `tz_ano=2025` — a fonte foi adicionada, com a divergência anotada na própria descrição exibida no card.
- Cardozo et al. (2024, 106 municípios) e Cardozo et al. (2025, 44 municípios) citam volume de casos via PCA/clusterização, mas não os nomeiam individualmente no artigo disponível — não deu para crosswalkar sem o artigo/dataset completo.
- NTU citado no artigo do autor como "NTU, 2024" pode ou não ser a mesma publicação já crosswalkada como "NTU 2023" — ano diverge, não confirmado.

## v0.4.04 (2026-08-03)

Ampliação do universo canônico da pesquisa (155→170 municípios TZ universal) + parágrafo descritivo de TZ por município. Estrutura de banco intacta (mesmas colunas) — patch, não minor.

**Ampliação do universo canônico:**

- A pesquisa somou **16 casos próprios** de duas varreduras (141 candidatos verificados em 31/07/2026; funil orçamentário via SICONFI em 03/08/2026): **15 municípios com TZ universal ativa** (Maracaí/SP, Jucás/CE, Centenário do Sul/PR, Lidianópolis/PR, Venda Nova do Imigrante/ES, Brodowski/SP, Engenheiro Beltrão/PR, Tarumã/SP, Pains/MG, Rio das Flores/RJ, São Sebastião da Grama/SP, Águas de São Pedro/SP, Pedregulho/SP, Quaraí/RS, Colina/SP) e **1 encerrada** (Getulina/SP, programa "AMIGÃO", 13/04/2026→27/07/2026, encerrado por baixa demanda). Nenhum desses 16 usa a expressão "tarifa zero" nas fontes — todos usam nome próprio de programa, o que já era invisível às buscas usadas até agora.
- **5 novos casos de TZ parcial** (régua descritiva): Andrelândia/MG e Embu das Artes/SP (temporal-dias); Áurea/RS e Magé/RJ (espacial); Parauapebas/PA (grupo social, caso de transição legislativa). Áurea e Magé têm reclassificação sinalizada como **provisória** (a confirmar pelo autor) — a régua descritiva original as descrevia como "TZ ativa" bruta, mas o serviço não é circular intraurbano típico; o painel mostra a ressalva no card de detalhe do município.
- **Teresina/PI excluída do universo universal**: é um programa **estadual** de Metrô/VLT, não Tarifa Zero de ônibus municipal — a pesquisa cobre só sistemas de ônibus (decisão do autor, 03/08/2026). O registro **não foi apagado** dos dados (`tz_status` passa a `"Excluída (Metrô/VLT estadual — fora de escopo, 03/08/2026)"`, uma string que não bate com `'Ativa'`/`'Encerrada'` e por isso não conta em `tz_bin`), só sai da tabela pública e dos destaques — critério que já vinha sendo usado para casos como o de São Caetano do Sul (base desatualizada vs. cofre). Teresina era, até então, o maior "sede TZ" do painel (866 mil hab.) — o destaque agora passa para Itapetininga/SP.
- Totais recalculados com a mesma lógica de `scripts/build_stats.py` (medianas, crosstabs, cortes por faixa/REGIC/arranjo/modelo, destaques) — não só os números do topo. Painel: **159 ativas + 10 encerradas = 169** municípios TZ universal (número um pouco abaixo do canônico do cofre, 170, por uma divergência pré-existente e não resolvida nesta rodada — Palmas-TO aparece 2× no arquivo-fonte como "Encerrada" com datas diferentes, mas o modelo de dados do painel tem uma linha por município). **33 municípios** com TZ parcial (era 28).
- **Achado de qualidade de dado, registrado:** o dataset municipal do painel (base MUNIC/IBGE) usa o nome pré-2007 "Embu" para o que hoje é oficialmente Embu das Artes/SP (mesmo código IBGE, 3515004) — `camadas_tz.json` ganhou uma chave duplicada (`"Embu|SP"`) só para não perder o cruzamento; o nome exibido no painel é o do dataset ("Embu"), o vault da tese mantém o nome atual correto.
- Genealogia completa, ressalvas e decisões (inclusive as 3 reclassificações provisórias) documentadas em `CLAUDE.md` e `Pendências.md` do cofre da tese — não duplicadas aqui, ver lá para o detalhe acadêmico.

**Novo: parágrafo descritivo de TZ por município:**

- O card "Município selecionado" ganhou um parágrafo gerado por template (não escrito à mão — cobre todos os municípios do painel, TZ ou não) logo abaixo do nome, explicando a situação de Tarifa Zero daquele município: universal ativa (com início e operador, se houver), encerrada (com período), parcial (com a(s) camada(s) e ressalva de reclassificação provisória, se houver), excluída por escopo (caso Teresina) ou sem TZ mapeada (com a ressalva de que o painel já mediu subnotificação em varreduras anteriores, então ausência aqui não é prova de ausência real). Implementado em `gerarParagrafoTZ()`, reaproveitando os mesmos campos já estruturados (`tz_status`, `tz_ano`, `tz_fim`, `tz_operador`, `camadasFor()`).

## v0.4.03 (2026-07-29)

Sub-patch de v0.4 (mesma exceção do v0.x.NN, ver `VERSIONING.md`): rodada de 8 pontos de melhoria pedidos pelo autor sobre o v0.4.02 ("Tudo nesta rodada (v0.4.03)"), cobrindo rodapé, identidade visual do mapa, régua descritiva, uma página nova de conceitos e um primeiro score de população.

**Rodapé — logo do Laplan + hiperlinks:**

- Logo do Laplan processado a partir do arquivo fornecido pelo autor (recorte + conversão seletiva de preto/cinza para branco, preservando o vermelho e a transparência) e adicionado ao rodapé de `painel.html`, `index.html` e `pesquisa.html`, no mesmo tratamento negativo já usado para PGT/UFABC. **Limitação conhecida:** o arquivo de origem é um recorte de thumbnail do WordPress que trunca o texto "LABORATÓRIO DE" antes do nome completo do instituto — usado assim por falta de um arquivo-fonte melhor.
- Todos os logos do rodapé (UFABC, PGT, Laplan, POLO) ganharam hiperlink para o site oficial de cada instituição, nas três páginas.

**Régua descritiva — gradação por saturação (substitui o contorno tracejado do v0.4.02):**

- O contorno tracejado amarelo (`.tzparcial`) do v0.4.02 foi identificado pelo autor como uma visualização ruim e foi substituído por **preenchimento em variação de saturação do amarelo** (`corParcial()`): quanto mais camadas parciais (2a/3/4) um município acumula, mais perto do amarelo pleno ele fica — sem nunca chegar lá, para não ser confundido com a universal. Gradação por **contagem de camadas**, não por tipo (não há hierarquia documentada entre 2a/3/4 na régua). Fica dentro da família do amarelo já usado para TZ ativa — não introduz cor nova, mantém a regra da identidade visual.
- Legenda do mapa (quando colorido por status de TZ) passa a mostrar 3 amostras de gradação (1/2/3 camadas) em vez do símbolo de contorno tracejado.

**Filtro por camada da régua:**

- Novo seletor "Régua descritiva (camada)" nos controles do painel — filtra o mapa e a tabela por universal (1), temporal-dias (2a), espacial-periférica (3) ou grupo social (4). Reage junto com os demais filtros (UF, faixa, REGIC, arranjo, modelo).

**Seção "TZ × Não-TZ" redesenhada:**

- Sai da coluna lateral do mapa e vira uma caixa de largura total, abaixo do mapa, com as métricas organizadas em **colunas** (grid responsivo) em vez de empilhadas — mesmo conteúdo (medianas por indicador), só reorganizado.

**Nova página `verbetes.html`:**

- Página pública nova, no mesmo padrão visual do site, com os 5 verbetes já liberados no cofre da tese: **Tarifa Zero**, **Grupos econômicos** (os dois pilares da hipótese) e **A Régua da Tarifa Zero** / **Régua Descritiva** / **Régua Analítica** (o instrumento de medição, Eixo 3). Lista, sem linkar, os outros 12 verbetes já escritos mas ainda represados pelo autor — mesma decisão de liberação progressiva já adotada no cofre (`Verbetes - MOC.md`).
- Link para a página adicionado no cabeçalho de `painel.html` e `pesquisa.html`, e como novo card na página inicial (`index.html`).

**Score: população abrangida pela Tarifa Zero (v1):**

- Nova seção no painel somando quantas pessoas têm algum acesso a alguma camada de TZ. Metodologia v1 aprovada pelo autor (29/07/2026): camada universal soma 100% da população residente do município; camada 4/grupo social soma uma **estimativa** só quando há dado defensável — hoje só Belo Horizonte e Uberlândia (passe estudantil), usando "estudo_total" do Censo 2022 (proxy de deslocamento para estudo, carregado em `camadas_tz.json`) como aproximação do número de beneficiários, não a contagem real.
- **Deliberadamente não somado:** as demais camadas parciais sem dado sub-municipal defensável (temporal-dias/2a, espacial/3, e o caso de Curitiba/desempregados na camada 4) — o painel lista esses municípios como "sem estimativa" em vez de estimar sem base. Gratuidades por lei federal (idoso/PcD) também não somadas nesta v1: a base municipal não tem população idosa/PcD por município (pendência registrada em `Pendências.md` do cofre, 29/07/2026).
- Card de detalhe do município passa a mostrar a população estimada (quando existente) junto de cada camada da régua descritiva.

**Ajustes pós-uso (mesmo dia, dois pontos pedidos pelo autor depois de ver o v0.4.03 em uso):**

- Tabela "Municípios com Tarifa Zero universal" renomeada para "Municípios com Tarifa Zero (universal + parcial)": além dos 155 registros/154 municípios únicos da base-mestre universal, agora lista os **28 municípios com camada parcial** (2a/3/4, `camadas_tz.json`) que ainda não estavam no bucket universal — mesma regra de exclusividade já usada no card "TZ parciais" e no mapa (evita duplicar, por exemplo, Palmas e São Caetano do Sul, que a base principal já classifica como Ativa/Encerrada). Nova tag "Parcial" (amarelo) na coluna Situação; coluna "Início" usa uma extração best-effort de ano a partir do texto de "detalhe" de cada camada — 14 dos 28 municípios têm um ano identificável, os demais ficam "—" (sem inventar data).
- Cor de TZ ativa volta a ser **verde** (era amarelo desde a Fase 9) — mapa, tags, tabela e linha do tempo; amarelo fica reservado à gradação de TZ parcial (`corParcial`, acima), rosa continua em Encerrada/revogação. **Nota de identidade visual:** essa combinação usa verde + amarelo + rosa no mesmo painel, o que a princípio conflita com a regra de "nunca combinar duas das três cores (amarelo/azul/verde) entre si" da nota "Identidade Visual da Pesquisa" — regra pensada para peças gráficas isoladas (cartaz, slide), não para um painel com várias camadas de informação simultâneas que precisam ser distinguíveis. Registrado aqui como exceção deliberada, a formalizar na nota de identidade visual se o autor confirmar o critério para painéis multi-camada.
- Linha do tempo ganha o início das TZ parciais (amarelo), **empilhado** sobre a barra da universal (verde) em cada ano, com uma única escala vertical compartilhada — usa o mesmo `camadaAnoInicio()` da tabela. Primeira tentativa desenhou as duas séries lado a lado com escala própria cada uma; o autor notou que isso distorcia a leitura (uma barra pequena parecia tão alta quanto uma grande de outra série) — corrigido para empilhado/escala única no mesmo dia. Casos sem data identificável (passe estudantil de BH/Uberlândia, desempregados de Curitiba) não entram no gráfico. Revogações continuam abaixo do eixo, em rosa.
- Ordem de empilhamento das camadas no mapa reorganizada: não-TZ (base) → ativa → parcial → encerrada (topo) → limites de UF, cada uma em seu próprio grupo SVG (antes, ativa e encerrada dividiam um grupo único e parcial ficava junto do não-TZ). Legenda reordenada para acompanhar: Ativa, Parcial (1/2/3 camadas), Encerrada, Não TZ.
- Rampa de cor do parcial invertida: amarelo mais forte com **1** camada, decaindo (mais próximo do neutro) conforme acumula camadas — antes era o oposto (mais fraco com 1, mais forte com 3+).
- Linha do tempo ganha tooltip customizado (reaproveita o mesmo `#tooltip` do mapa) que lista os municípios ao passar o mouse sobre qualquer segmento da barra (universal, parcial ou revogação) — antes só mostrava a contagem via `<title>` nativo do SVG.
- Rodapé reestruturado em `painel.html`, `index.html`, `pesquisa.html` e `verbetes.html`: nomes (autor + orientadora) agora ficam agrupados de um lado (`.fnames`, empilhados), logos institucionais do outro (`.flogos`) — antes o autor ficava misturado com os logos de um lado e só a orientadora do outro, layout assimétrico. Logo da UFABC trocado da variante "sigla-lateral" (proporção ~1,64, lia-se pequena/quadrada) para a "extenso" (proporção ~4,95), agora com peso visual comparável a PGT/Laplan na mesma altura fixa de 46px.
- `verbetes.html`: removido o bloco de observação "Mais 12 verbetes escritos, ainda represados" — a decisão de liberação progressiva continua válida, só a caixa de aviso sobre os não publicados saiu da página pública.
- `FEEDBACK.md` e `ROADMAP.md`: identidades dos 5 leitores que deram feedback (nomes reais) substituídas por rótulos de papel (Colega 1-5, por ordem de 1ª aparição cronológica) em ambos os arquivos — são rastreados num repositório público (github.com/tvzgomes-2/painel_tz). A checklist de status que existia em `FEEDBACK.md` (desatualizada, parava em 25/07) foi removida de lá para não duplicar/divergir do que já é mantido aqui e no `ROADMAP.md`; `FEEDBACK.md` agora guarda só os relatos brutos, e o `ROADMAP.md` ganhou colunas de Status nas tabelas das Fases 1-3 (Fase 4 já tinha) para centralizar o que foi/não foi implementado.

## v0.4.02 (2026-07-29)

Sub-patch de v0.4 (mesma exceção do v0.x.NN, ver `VERSIONING.md`): leva a régua descritiva ampliada — além da universal — para o painel, a pedido do autor. Mesma estrutura de banco (novo crosswalk à parte, `camadas_tz.json`, mesmo padrão de `casos_por_fonte.json`/`casos_por_noticia.json`).

**Régua descritiva ampliada no mapa e no card de município:**

- Novo crosswalk `camadas_tz.json` — 30 municípios com camada 2a (temporal-dias, 24), 3 (espacial-periférica, 4) ou 4 (grupo social, 4) = 32 entradas (Belo Horizonte tem as três). Fontes: `camada2a_temporal_dias_analise.csv` e `tz_bairros_perifericos.csv` (cofre, `03 - Dados/_data/`) + a nota "Tipologias de Tarifa Zero (4 camadas)" para a camada 4 (sem CSV dedicado ainda).
- **Exclui de propósito a camada 2b/temporal-eventos** (324 gratuidades eleitorais/pontuais, decisão do STF) — mesma decisão já tomada para o card "TZ parciais" na Fase 8: é adesão por obrigação judicial, não escolha municipal, misturar inflaria o número e mudaria o sentido do que está sendo medido.
- **Mapa:** município com camada parcial e sem TZ universal ganha contorno tracejado amarelo (`.tzparcial`) — visualmente distinto do contorno sólido de TZ universal (`.tzpath`), sem introduzir cor nova (mesmo amarelo da identidade). Legenda atualizada quando o mapa está colorido por status de TZ.
- **Card de município:** nova seção "Camada da régua descritiva", ao lado de Fontes/Notícias, com o detalhe de cada camada e, quando existente, um alerta de conflito com a base principal.
- **Card "TZ parciais":** deixa de ser um número estático nacional (32, sem recorte por município) e passa a contar dinamicamente pelo crosswalk, reagindo ao filtro atual (UF/faixa/REGIC/arranjo/modelo) como os demais cards.
- **Achado de consistência (não resolvido aqui):** 2 dos 30 municípios têm conflito com a base principal — **São Caetano do Sul** ainda consta "Ativa" (universal) na base, mas já é grupo social desde a revogação de 15/07/2026; **Florianópolis** consta "Encerrada" (universal) na base, mas os dados novos sugerem que era, na verdade, temporal-dias (camada 2a) — sinalizado como "REVER" no crosswalk, não alterado no `tz_status` principal sem confirmação do autor. Por isso o card "TZ parciais" (28) exclui esses 2 para não contar duas vezes — ver comentário no código.

## v0.4.01 (2026-07-28)

Sub-patch de v0.4 (decisão do autor — ver `VERSIONING.md` § Exceção sub-patch v0.x.NN): terceira passagem, incorpora os achados da consolidação de referências (bibliografia + notícias mapeadas) feita no cofre a pedido do autor. Mesma estrutura de banco (nenhuma coluna nova na base municipal — dados novos entram como crosswalks à parte, no mesmo padrão do `casos_por_fonte.json` da Fase 8).

**Referências bibliográficas:**

- Bloco ABNT ganha uma segunda lista, **"Referências adicionais"**, com as 8 referências acadêmicas levantadas na consolidação de 3 documentos do autor (artigo ANPET/versão cega, PGT092, Observatório de Tarifa Zero) que **não têm citekey no Zotero** (`biblioteca.bib`) — confirmado por leitura completa do `.bib` via `bibtexparser` + similaridade de título (não só sobrenome+ano, método refinado a pedido do autor após a primeira tentativa ter gerado falsos positivos). Mantida separada da lista original (que é só sobre os 5 estudos citados no crosswalk de Fontes) porque essas 8 ainda não estão vinculadas a um município específico.
- Uma delas (Kębłowski 2024, "Fare-free public transport: An international perspective") está sinalizada com ⚠ como possível duplicata/versão anterior de `keblowski2025a` (já no Zotero, título 2025 diferente) — decisão deixada para o autor, não resolvida aqui.
- Uma referência (Campos; Santini, 2024) está com dados de publicação incompletos na fonte de origem — sinalizado no próprio texto da citação, "a conferir antes de citar".

**Notícias por município (nova seção, separada de Fontes):**

- Novo crosswalk `casos_por_noticia.json`, gerado a partir de `05 - Referências/Reportagens por município` (cofre) — 42 municípios, 70 matérias de imprensa.
- Card de detalhe do município ganha seção **"Notícias"**, ao lado (não junto) da seção "Fontes" — mantém a separação decidida na Fase 8 entre estudo acadêmico (citação pública em "Fontes") e reportagem de jornal/revista/site (agora com seção própria, sem se misturar com a citação acadêmica).
- Não altera a tabela principal nem a coluna "Fontes" (que segue restrita a estudo acadêmico) — notícias aparecem só no card expandido do município selecionado.

## v0.4 (2026-07-27)

Rodada de ajustes estéticos + Fase 8 (repositório de estudos), em duas passagens no mesmo dia — a segunda corrige e substitui partes da primeira a partir do primeiro uso real do painel (feedback direto do autor). Mesma estrutura de banco (nenhuma coluna nova na base municipal em si — os dados novos usam agregados pré-computados à parte; ver nota abaixo).

**Identidade visual:**

- Paleta corrigida dos hex antigos (`#f43f6f`/`#ffd400`/`#2b50d9`) para os oficiais (`#FF2D6B`/`#F5E400`/`#1A54C7`), com `--verde` (`#6FBE44`) adicionado — alinhado com `pesquisa.html`/`index.html` (Fase 9.1 do ROADMAP).
- Status "Ativa" passou por verde e voltou para **amarelo** (mapa, tags, tabela, linha do tempo) — decisão final do autor após ver as duas opções; rosa marca só "Encerrada".
- Tema claro removido — painel passa a ser **só escuro**; toggle, CSS e lógica de tema retirados.
- Logo do PGT trocado da sigla (raster) para o logotipo extenso oficial (SVG); todos os logos do rodapé ampliados (34px → 46px).

**Estrutura e grandes números:**

- Seções colapsáveis (comparação TZ×Não-TZ, % por eixo, notas metodológicas — glossário já era) — permite ver mapa + tabela juntos (Fase 4.1).
- CTA de contribuição ("não achou seu município? envie um caso ou estudo") como rodapé da tabela de casos, apontando para `pesquisa.html` (Fase 6.1).
- Card "TZ ativas" agora deixa explícito que é sobre a camada **universal**; novo card "TZ parciais" (32 = 24 temporal-dias + 4 espacial-periférico + 4 grupo social — exclui de propósito as 324 gratuidades eleitorais/eventuais, fenômeno distinto). Card "TZ encerradas" e o filtro "Sede × satélite" removidos do topo.

**Card "Município selecionado":**

- "PDMU (2025)" renomeado para **"PlanMob (2025)"**; "Tarifa reconciliada" renomeado para **"Tarifa"**, mostrando "Gratuito (TZ universal)" nos municípios com TZ ativa em vez de "sem dado".

**Fase 8 — repositório de estudos:**

- Crosswalk estudo/fonte → município construído a partir de 11 arquivos de `casos por fonte` (Santini 2019, Pereira 2023, Angelo 2023, Vermander 2021, brinco 2017, NTU 2023/2025, reportagens por município, TZ fim de semana, TZ bairros periféricos, municípios com FFPT) — 88 municípios, 181 entradas no crosswalk bruto (`casos_por_fonte.json`). Ainda faltam incorporar outros arquivos da pasta (ver Pendências.md).
- **Citação pública restrita a artigos acadêmicos** (decisão do autor, 27/07/2026): a coluna "Fontes" da tabela e o card de detalhe do município mostram só entradas com tipo "Estudo acadêmico" (38 municípios, 69 entradas) — relatórios institucionais (NTU), reportagens de jornal/revista e levantamentos de coleta própria (ex.: planilha "Municípios com FFPT") ficam de fora da citação, mesmo constando no crosswalk bruto.
- Nova coluna "Fontes" na tabela de municípios, com expansão inline por linha, e seção "Fontes" no card de município selecionado. Das 3 formas de exibição testadas, o painel separado "Repositório de fontes por município" foi descartado (ficaram só coluna+expansão e card).
- Novo bloco **"Referências bibliográficas"** em formato ABNT NBR 6023 para os 5 estudos acadêmicos citados no crosswalk de fontes (Santini 2019, Pereira 2023, Angelo 2023, Vermander 2021, Brinco 2017) — citekeys conferidos em `biblioteca.bib`.

**Gráfico de partição modal:**

- Testados dois gráficos novos com dados do Censo 2022/DENATRAN (evolução da motorização em linha; meio de transporte em 5 barras separadas por modo); ambos foram descartados e substituídos por um único gráfico **"Partição modal — TZ × Não-TZ"**, uma barra 100% empilhada por grupo (TZ/Não-TZ), destacando Ônibus (azul) e Ativo = a pé + bicicleta (rosa) — únicas cores da identidade usadas, sem combinar com amarelo/verde; Automóvel/Motocicleta/Outros em neutros.
- ⚠️ Os agregados usados no gráfico foram **pré-computados à parte** (script avulso, não o pipeline `montar_html.sh`/`build_stats.py` — que não roda neste ambiente) — mover para o build regular quando rodar localmente, para não depender de números "congelados" na próxima atualização de dados.

**Dois gráficos novos** (dados novos de `base_municipal_v3.csv`, adicionados fora deste ambiente — ver Pendências.md 26/07):

- **Evolução da motorização (DENATRAN, 2013-2022), TZ × Não-TZ** — grupo TZ restrito, em cada ano, aos municípios já adotantes até aquele ano (mesma correção cronológica da Análise II do Cap. 2).
- **Meio de transporte (Censo 2022), TZ × Não-TZ** — % de deslocamentos por modo, mesmo critério de corte (TZ até 2022, n=73).
- ⚠️ Os dois gráficos usam **agregados pré-computados à parte** (script avulso, não o pipeline `montar_html.sh`/`build_stats.py` — que não roda neste ambiente) — mover para o build regular quando rodar localmente, para não depender de números "congelados" na próxima atualização de dados.

## v0.3 (publicada 2026-07-24)

Release de melhorias guiada pelo feedback de 5 leitores (ver `FEEDBACK.md`) e pelo pedido da orientação (mais gráficos e grandes números). Mesmos dados da v0.2 — nenhuma mudança de base.

**Mapa:**

- Bordas estaduais sempre visíveis (camada de UFs dissolvida dos municípios, +17 KB) — o item mais pedido do feedback.
- Bordas municipais mais visíveis; contorno claro destacando os municípios TZ (decisão: contorno em vez do "glow" pedido — ver ROADMAP, registro de decisões).
- Auto-encaixe: selecionar UF no filtro enquadra o estado; duplo clique num município aproxima; botão "↺ Brasil" reseta. Strokes com `vector-effect: non-scaling-stroke` (espessura constante em qualquer zoom).
- Tooltip completo nos municípios TZ (situação, início/fim, REGIC, arranjo, população, PIB pc, motorização, operador); tooltip suprimido fora do recorte quando há filtro ativo.

**Grandes números e gráficos (pedido da orientadora):**

- Cards do topo agora são dinâmicos — recalculam conforme o recorte (UF/faixa/REGIC/arranjo/modelo), com aviso de "amostra pequena" quando há <5 municípios TZ no recorte. Novo indicador: **pessoas vivendo com TZ ativa** (soma da população dos municípios ativos; nacional: ~7,6 milhões).
- Novo gráfico: **linha do tempo das adoções** (por ano de início, com revogações abaixo do eixo), reagindo aos filtros — evidencia a aceleração recente (37 adoções só em 2023).

**Leitura e estrutura:**

- Cabeçalho reescrito: título oficial da tese ("Tarifa Zero e Grupos Econômicos no Brasil"), resumo da pesquisa (pergunta, hipótese e método — redigido a partir do projeto de qualificação, a revisar pelo autor) e link para este repositório. Sigla "(TZ)" definida na primeira menção do resumo.
- Títulos de seção maiores; cards e controles no mesmo grid (alinhados).
- Bloco "% por eixo": subtítulo explicando que a % é dentro de cada categoria; rótulo agora fica acima da própria barra (sem ambiguidade barra↔legenda).
- Glossário de siglas (IBEU, IDH, PDMU, REGIC, NTU, MUNIC, FINBRA, arranjo metropolitano, motorização) em bloco colapsável.
- **Toggle tema claro/escuro** (preferência salva no navegador); paleta neutra do mapa acompanha o tema.

**Identidade visual da pesquisa** (aplicada 24/07/2026, a partir da base de identidade do autor — rosa `#f43f6f` · amarelo `#ffd400` · azul `#2b50d9` sobre preto):

- Cores semânticas: **amarelo = TZ ativa**, **rosa = encerrada/revogação**, azul = interface (links, barras, filtros) — no mapa, na linha do tempo, nas tags e na legenda.
- Título em caixa alta com "Tarifa Zero" destacado (amarelo + sublinhado rosa); títulos de seção em caixa alta com filete amarelo; selo "painel · v0.3" no estilo do adesivo da identidade.
- Rodapé no padrão da capa: autor/programa à esquerda, orientadora à direita.
- No tema claro, os textos em amarelo usam tom escurecido para manter contraste (fills do mapa não mudam).
- Título do trabalho no cabeçalho: "Transporte Público em Crise — A influência dos grupos econômicos nas experiências de Tarifa Zero" (com "Crise" destacado, como na capa da identidade).
- Ajustes do autor: "Mapa coroplético" → "Mapa"; municípios com TZ encerrada têm contorno rosa (ativas seguem com contorno amarelo); caixa "Município selecionado" separada do bloco de comparação TZ×Não-TZ (painéis independentes).

## v0.2 (2026-07-23)

Reconstruído sobre `base_municipal_v3.csv` (234 variáveis), no lugar da v0.1 (`base_municipal_integrada_v2.csv`, 131 variáveis). Mesma geometria municipal (topojson simplificado) e mesmo cruzamento com a base-mestre de Tarifa Zero — só a base de atributos mudou.

Eixos novos:

- **Hierarquia urbana (REGIC 2018)** — nível 1 (Metrópole) a 5 (Centro Local), como proxy de centralidade/interesse comercial.
- **Sede × satélite de arranjo metropolitano** — deriva de `arranjo_pop_2018` + nome do município: "sede" quando o nome do município aparece no nome do arranjo, "satélite" caso contrário.
- **Modelo de prestação do serviço (MUNIC 2020)** — concessão / permissão / autorização / prestação direta / não regulamentado / misto. Cobertura parcial: só 1.727/5.570 municípios (31%) responderam esse módulo da pesquisa do IBGE.
- **Tarifa de ônibus reconciliada** (PEMOB > SIMU > ANTP/SIMOB) — cobertura muito baixa (111/5.570, 2%).
- **% do custo subsidiado (NTU)** — cobertura muito baixa (80/5.570, 1,4%).

### Achado descritivo (a interpretar com cautela)

Olhando só a hierarquia REGIC, municípios de nível 1 (Metrópole) têm a *maior* proporção de TZ (14,5%) — à primeira vista, o oposto do que a hipótese de bloqueio pelos grupos econômicos sugeriria. Decompondo por sede × satélite, porém: dos 31 municípios de nível 1 com TZ, **nenhum é a cidade-polo do arranjo metropolitano** — todos são satélites (ex.: Caucaia/Fortaleza, Canoas/Porto Alegre, seis municípios do entorno do Rio de Janeiro, São Caetano do Sul/São Paulo, Brumadinho/Belo Horizonte). Nenhuma das ~15-20 maiores metrópoles do país tem TZ na cidade-polo. Em arranjos menores, esse padrão não se sustenta (ex.: Teresina/PI, Itapetininga/SP e São João del Rei/MG são cidades-polo com TZ).

Isso é uma correlação descritiva, não um teste da hipótese central da tese — falta a variável de presença/atuação de grupo econômico por município (rede ARS/CNPJ) para isso.

## v0.1 (2026-07-20, preservada como histórico — não publicada neste repositório)

Primeira versão, construída sobre `base_municipal_integrada_v2.csv` (131 variáveis: FINBRA, PIB, frota, Censo 2022, Passe Livre eleitoral). Mapa coroplético + filtros por UF/faixa populacional/situação TZ + comparação TZ×não-TZ + lista dos municípios TZ. Guardada no cofre de pesquisa (não neste repositório).

## Pendências de qualidade de dados (v0.1 e v0.2, não corrigidas)

- **Duplicata no arquivo-mestre de TZ:** `Municípios TZ - consolidado.xlsx` tem 155 linhas (145 Ativa + 10 Encerrada), mas Palmas-TO aparece duas vezes como "Encerrada" (períodos 2023-02-02 e 2025-01-01/2025-02-03) — são 154 municípios únicos (145 ativas + 9 encerradas distintas). Não reconciliado ainda: pode ser duplicata de digitação ou dois episódios reais de implantação/revogação.
- **Desatualização pontual:** São Caetano do Sul consta como "Ativa" (a base-fonte é de abr/2026); a universalidade foi revogada em 15/07/2026. A planilha-mestre ainda não reflete essa mudança.

## Pipeline / reprodutibilidade

Scripts em `scripts/` (`build_data.py`, `build_stats.py`) documentam como os dados embutidos no `painel.html` foram gerados a partir das fontes brutas. As fontes brutas (CSVs/XLSX) são parte do cofre de pesquisa privado do autor e **não estão incluídas neste repositório público** — os scripts servem como documentação do método, não para execução direta por terceiros. Ver `ROADMAP.md` (Fases 1-5) para o status de cada pendência de visualização; `FEEDBACK.md` guarda só os relatos brutos que originaram esses itens.
