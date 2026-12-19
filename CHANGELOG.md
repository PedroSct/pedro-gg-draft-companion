# Changelog

Todas as mudanças relevantes do **Pedro.gg Draft Companion** estão documentadas neste arquivo, da versão mais recente para a mais antiga.

---

## [0.15.1]
### Correções
* **Itens exclusivos de Summoner's Rift:** bloqueados itens de outros modos (como Arena); entram apenas itens válidos de SR no Data Dragon que aparecem em builds reais do meta.
* **Filtro de modos no Pós-jogo:** analisa somente partidas de Summoner's Rift (Normal, Ranqueada, Partida Rápida e Clash), excluindo ARAM, Arena e remakes (menos de 5 min), inclusive do histórico antigo.
* **Deduplicação no Treino e na Pool:** corrigida a repetição de partidas na fronteira entre páginas do histórico e filtrados remakes.
* **Virada de patch no meta:** a junção das coletas passa a promover o patch mais novo ao atingir 15 mil partidas (configurável com `--min-patch-matches`), descartando coletas com mais de um patch de atraso.
* **Integridade de checkpoints:** builds completas e duplas usam somente dados efetivamente coletados, evitando distorção ao retomar checkpoints antigos.

---

## [0.15.0]
### Adicionado
* **Continuidade do Draft até a partida:** build, ordem de habilidades e itens escolhidos em Bans/Picks seguem para o Overlay, Plano de jogo e importação no cliente (último draft salvo por 6 horas).
* **Build completa de 6 itens:** expandida de 3 para 6 itens (principais + *"Depois dos principais"*, do 4º ao 6º mais comprado).
* **Itens situacionais reais:** o cartão *Itens para esta partida* analisa o time inimigo para sugerir penetração, escudo, anticura, anti-escudo, tenacidade, armadura e resistência mágica respeitando o estilo do campeão (AD, AP ou tanque), podendo indicar a troca de um item principal (*"Troque o item 3 por este"*).
* **Detecção automática de efeitos e diagnóstico:** reconhecimento de anticura e anti-escudo via texto dos itens do patch, com contagem exibida no relatório de diagnóstico.
* **Coleta de duplas com rotas e taxa de ban:** duplas passam a armazenar as duas rotas exatas; a tela Meta ganhou a coluna **Ban** e campeões com 5% ou mais de ban deixam de ser classificados como de nicho.

---

## [0.14.0]
### Adicionado
* **Visão Sinergias na aba Meta:** melhores combos para todos os 10 pares de rotas, exibindo taxa de vitória da dupla, ganho de sinergia (em pontos percentuais acima dos campeões isolados), número de jogos e fixação de campeão. Regras conservadoras de amostra (mínimo 30 jogos; abaixo de 100 jogos teto de tier B).
* **Modo Grupo no Draft:** permite marcar aliados como Duo, Trio, Squad ou Time fechado nas etapas de Bans e Picks, exibindo relações entre o grupo, nota geral, melhor combo, ponto fraco e encaixe para vagas abertas.

---

## [0.13.2]
### Melhorado
* **Tier List com margem de erro estatística:** nota baseada em winrate suavizado menos margem de erro; campeões de nicho (menos de 0,5% das partidas da rota ou menos de 100 jogos) ficam limitados ao tier B, e apenas campeões com 1,5%+ de presença podem alcançar tier S.
* **Aba Meta:** adicionadas visões *Lista* e *Tier List*, filtro *"Esconder campeões de nicho"* e explicação *"Como o tier é calculado"*.
* **Combo da dupla nos Picks:** jogadores de Suporte e Atirador passam a ver o combo da dupla (e pontos fortes/fracos) também na etapa de Picks.

---

## [0.13.1]
### Alterado
* **Identidade visual em vetor:** redesenho da logo do Pedro (hexágono, P isométrico a 30° e traço inferior) com versão grande e versão compacta (16–32 px), kit completo em `brand/` (SVG, PNG 1024, `.ico`) e componente `Logo.tsx` com abertura animada.

---

## [0.13.0]
### Alterado
* **Redesign completo da interface:** fundo liso sem grade/brilho, paleta semântica fixa (dourado = você/ação principal, azul = aliados, vermelho = inimigos/ban/alerta, verde = vantagem), tipografia **Space Grotesk** para títulos e números, navegação com abas sublinhadas, layout em linhas finas, barra de duelo no confronto, radar dourado na Evolução, cabeçalho de perfil com últimas 10 partidas na aba Pools, checklist de prontidão na tela de espera, overlay limpo e abertura animada de ~2 s.

---

## [0.12.1]
### Adicionado
* **Pontuação geral por área (Pós-jogo › Evolução):** nota de 0 a 100 e conceito para farm, rota, lutas, visão, objetivos e sobrevivência calculados sobre as últimas 20 partidas, com radar, tendência (últimas 5 vs. 5 anteriores), médias numéricas e destaque *"Foque aqui"* nas duas áreas mais fracas.
### Melhorado
* **Tutorial atualizado:** inclui preferências de ban, Draft em 3 etapas, seletor de servidor no Meta, Pós-jogo/Evolução, Treino e Overlay.

---

## [0.12.0]
### Adicionado
* **Draft em 3 etapas (`1 · Bans`, `2 · Picks`, `3 · Build`):** transição automática conforme o estado do draft, com navegação manual temporária pelas abas superiores.
* **Preferências de ban na tela de espera:** permite definir campeões que você não gosta de enfrentar ou costuma banir para incorporá-los às sugestões com justificativa.
* **Seletor de servidor na aba Meta:** troca direta entre os servidores publicados com fallback automático se não houver dados.
* **Diagnóstico de habilidades (`skill-diagnostics.json`):** tratamento específico para Aphelios (sem ordem de habilidades tradicional) e publicação de amostras rejeitadas de Jayce, Udyr e Zeri na branch `data`.
### Corrigido
* **Menu superior responsivo:** layout em flex impede sobreposição entre o chip de perfil e o indicador de conexão (testado de 1000 a 1920 px).

---

## [0.11.0]
### Adicionado
* **Reconexão resiliente em partida:** valida a fase do jogo antes de aceitar dados de seleção (evitando draft "fantasma"), monitora quedas silenciosas da LCU, persiste o último pick em disco e mantém o overlay ativo por até 30 s durante oscilações da API.
* **Overlay com itens iniciais e cálculo de sub-peça por ouro:** exibe itens iniciais com check de compra e indica em tempo real se o ouro fecha o item inteiro ou qual maior componente da receita cabe no bolso (considerando peças já compradas).
* **Card *"Seu confronto de rota"* e busca com simulação de Oponente:** exibe veredito de vantagem no confronto, bans voltados ao campeão desejado e busca sem acento/maiúscula com opção de simular oponente para adaptar runas e build.
### Melhorado
* **Menu superior em 3 blocos:** exibe foto de perfil do LoL da conta logada (com inicial como fallback) e elimina compressão de texto em janelas estreitas.

---

## [0.10.0]
### Adicionado
* **Aba Treino:** analisa partidas recentes e maestria (somente leitura) para identificar perfil de jogo, emitir alerta de *one-trick*, sugerir campeões compatíveis com o estilo/meta, resgatar campeões de alta maestria parados e exibir fundamentos por momento da partida.
* **Coleta expandida para 15 servidores:** `BR, NA, LAN, LAS, EUW, EUNE, TR, KR, JP, OCE, PH, SG, TH, TW, VN` (com suporte manual a `RU`).
* **Destaque de turno no Draft:** aviso animado *"Sua vez de banir"* / *"Sua vez de escolher"* no topo com ações confirmáveis.
### Melhorado
* **Tela de partida rolável** e **Plano de jogo** posicionado logo após build e envio para o LoL.
* **Meta:** botão `X` para limpar busca, aviso quando ordem de habilidades não existe e correção no coletor para eventos duplicados de habilidades (Jayce, Udyr, Aphelios, Zeri).

---

## [0.9.2]
### Corrigido
* **Estabilidade dos testes em máquinas lentas:** `vitest.config.ts` limitado a 3 workers simultâneos fora do GitHub Actions, eliminando timeouts do `jsdom` no `publicar.sh`.

---

## [0.9.1]
### Corrigido
* **Confirmação real de Pick/Ban na LCU:** o app passa a reler o estado da seleção antes de confirmar travamento, usa dois caminhos de conclusão e exibe códigos HTTP em caso de erro; checagem de disponibilidade baseada diretamente na sessão ativa.
### Melhorado
* **Plano de jogo redesenhado:** grade de habilidades por nível com faixas de Início, Meio e Fim e cartões de compra, situacionais e orientações gerais de rota.

---

## [0.9.0]
### Adicionado
* **Banir e escolher pelo app:** botões contextuais apenas na sua vez (com confirmação obrigatória para banir e travar, e dupla validação no processo principal).
* **Plano de jogo estruturado:** divide a build travada em *Início (níveis 1–5)*, *Meio (6–11)* e *Fim (12–18)*, mantido visível na aba Draft durante a partida para consulta via Alt+Tab.
### Melhorado
* **Lista de bans mais limpa:** mostra as 3 principais sugestões em uma linha cada, com motivos extras em `+N` e expansão sob demanda.

---

## [0.8.3]
### Adicionado
* **Atalhos configuráveis do overlay:** padrões alterados para `Ctrl+Shift+F9` (recuado/estendido) e `Ctrl+Shift+F10` (modo mover) para evitar conflito com o painel AMD Radeon, com status de registro no relatório de diagnóstico.
### Alterado
* **Cálculo de conforto na importação de Pool:** prioriza volume (20+ partidas), maestria (até 600k) e bônus de *mono* (40%+ na rota), deixando taxa de vitória apenas como ajuste secundário.
* **Conjunto de itens opcional no envio ao LoL:** caixa de itens desmarcada por padrão em *"Enviar para o LoL"* (mantendo runas e feitiços marcados).

---

## [0.8.2]
### Adicionado
* **Coleta contínua a cada 8 horas:** agendamento automático no GitHub Actions (01:00, 09:00 e 17:00 UTC), teto ampliado para 200k partidas e 100k timelines por servidor, múltiplas voltas por execução e teste prévio da `RIOT_API_KEY`.
* **Holdout e Backtest (`pnpm meta:backtest`):** 10% das partidas vão para `holdout.json` para medir objetivamente a acurácia de cada fator e dos modos Equilibrado/Meta.
* **Autoteste do cliente:** verifica em modo somente leitura cada recurso LCU e o Live Client do overlay, integrando o resumo ao diagnóstico.
* **Gate de testes no `publicar.sh`:** impede publicação se `pnpm test` falhar.
### Corrigido
* **Suavização de sinergias:** amostras pequenas passam a convergir para o winrate do próprio campeão (em vez de 50%), com exibição do tamanho da amostra nas recomendações.

---

## [0.8.1]
### Adicionado
* **Runas e feitiços por confronto:** coleta escolhas específicas por oponente de rota (20+ partidas, até 15 oponentes por campeão/rota) e aplica automaticamente no draft (*"Contra X"*).
* **Overlay recuado e estendido:** alternância rápida entre modo compacto (próximo item + habilidade) e completo (habilidades, ordem de compra e situacionais reativos ao dano/tanques inimigos).

---

## [0.8.0]
### Adicionado
* **Importar Pool da conta:** leitura automática de partidas recentes e maestria via LCU para sugerir campeões, rotas principais e estrelas iniciais de conforto sem sobrescrever edições existentes.
### Corrigido
* **Erro HTTP 413 nos conjuntos de itens:** app mantém apenas os 12 conjuntos próprios mais recentes no cliente (preservando conjuntos do jogador e de outros apps) com retentativa automática.

---

## [0.7.4]
### Melhorado
* **Overlay redesenhado:** destaque para a próxima habilidade a upar (com indicação das 5 seguintes), ouro atual no topo, itens em ordem de compra e seção *"Se precisar"*.
* **Posicionamento livre do overlay:** modo arrastar via Configurações ou atalho `Ctrl+Shift+F10`, com opção *"Voltar ao canto"*.

---

## [0.7.3]
### Melhorado
* **Overlay focado apenas no jogo:** oculta automaticamente ao sair do LoL (Alt+Tab) via monitoramento de janela ativa no Windows e reduz a frequência de leitura para 2,5 s.

---

## [0.7.1]
### Adicionado
* **Diagnóstico do overlay e suporte à Ferramenta de Treino.**
* **Limite seguro de tempo na coleta (`--max-minutes`):** encerra o coletor antes do teto de 350 min do GitHub Actions preservando e publicando os dados coletados.

---

## [0.7.0]
### Adicionado
* **Overlay no jogo:** painel transparente *click-through* usando a Live Client Data API para exibir ordem de habilidades (corrigindo desvios) e progressão de itens em Summoner's Rift.
* **Coleta multi-elo e corte por data de patch:** suporte a `--tiers` (Challenger a Emerald/Platinum) e `--entry-pages`, parando de baixar partidas anteriores à data de início do patch atual.
### Melhorado
* **Normalização de builds:** os mesmos 3 itens comprados em ordens diferentes são agrupados como uma única build; padrão passa a ser a build mais jogada e amostras com menos de 40 timelines exibem aviso *"Poucos dados"*.

---

## [0.6.0]
### Adicionado
* **Counters do meta no Draft** com adição rápida à Pool (conforto 1).
* **Palpite automático de rota** em filas sem atribuição de posição.
* **Aba Evolução no Pós-jogo** com histórico de notas, desempenho por campeão/rota e padrões de erro com números de origem.
* **Faixa de mudanças de patch** destacando impactos nos campeões da sua Pool.
* **Backup e restauração de perfis/Pools** em arquivo.
* **Teste de conexão e exportação do diagnóstico.**
### Melhorado
* **Draft com rolagem independente** na coluna central.
* **Otimização de bundle:** código da interface minificado de 666 kB para 280 kB.

---

## [0.5.4]
### Alterado
* **Pools promovida a aba principal** com perfis em abas internas, edição recolhível e alerta de alterações não salvas.
### Adicionado
* **Tutorial interativo de primeira abertura** (revisável em Configurações › Geral).

---

## [0.5.3]
### Melhorado
* **Fluxo de pick travado e envio para o LoL:** oculta sugestões após travar e centraliza o bloco *"Enviar para o LoL"* no topo da build.
* **Aceite automático contínuo:** volta a aceitar automaticamente novas filas após recusa de outro jogador.

---

## [0.5.2]
### Adicionado
* **Sugestões de banimento** na fase de bans (protegendo campeões de conforto 4–5 da Pool e do grupo).
* **Seletor de região de dados** (Global, BR, EUW ou KR).
* **Layout responsivo** com tamanho mínimo de janela 760 × 560.
### Melhorado
* **Aba Meta expandida:** ordenação por Tier, Vitórias, Presença ou Jogos, múltiplas opções de runas/feitiços/itens com taxa de escolha e vitória, fallback de confrontos fora da rota e suporte a campeões com ordens de habilidades incomuns.

---

## [0.5.1]
### Adicionado
* **Coleta enriquecida multi-servidor:** tipo de dano real (físico/mágico/verdadeiro), perfil de tanque/CC, desempenho contra qualquer campeão inimigo e builds alternativas de vitórias.
* **Recomendação ciente de composição:** sugestões passam a explicar ganhos de dano, frontline e CC para o time.
* **Cartão *"Para esta partida"*:** recomenda foco defensivo/ofensivo e build alternativa conforme o dano do time adversário.
