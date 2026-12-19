<div align="center">
  <img src="brand/logo-horizontal.svg" alt="Pedro.gg Draft Companion" width="320" />

  <h3>Analista de draft, build adaptativa e pós-jogo em tempo real para League of Legends</h3>

  <p>
    Cruza dados reais do meta com a <strong>Champion Pool</strong> de você e dos seus amigos diretamente pelo cliente local do LoL.
  </p>

  <p>
    <a href="https://github.com/PedroSct/pedro-gg-draft-companion/releases">
      <img src="https://img.shields.io/github/v/release/PedroSct/pedro-gg-draft-companion?style=flat-square&color=d4af37" alt="Release" />
    </a>
    <img src="https://img.shields.io/badge/platform-Windows-0078d4?style=flat-square" alt="Windows" />
    <img src="https://img.shields.io/badge/pnpm-10+-f69220?style=flat-square" alt="pnpm" />
    <a href="./CHANGELOG.md">
      <img src="https://img.shields.io/badge/changelog-v0.15.1-2ea043?style=flat-square" alt="Changelog" />
    </a>
  </p>
</div>

<!-- Substitua pelos prints reais da interface (v0.13.0+) em docs/screenshots/ -->
<!--
<p align="center">
  <img src="docs/screenshots/draft.png" alt="Tela de Draft em etapas" width="820" />
</p>
-->

---

## Por que o Pedro.gg?

A maioria dos apps de LoL sugere apenas o campeão com maior winrate global. O **Pedro.gg Draft Companion** cruza estatísticas reais de 15 servidores com o **nível de conforto (1 a 5)** da sua Champion Pool e reconhece automaticamente os amigos no seu lobby, equilibrando domínio pessoal, confrontos de rota, sinergia de grupo e composição do time.

---

## Principais recursos

### Draft em etapas (`Bans` → `Picks` → `Build`)
* **Bans inteligentes:** destaca quem mais pune os campeões de conforto alto (4–5) de você e dos amigos, além dos seus alvos pessoais ("não gosta de enfrentar" / "costuma banir") e ameaças do meta.
* **Sugestão por composição e modo:** escolha entre **Equilibrado**, **Conforto** ou **Meta**. O cálculo combina winrate, confronto de rota, sinergia com aliados, desempenho contra o time inimigo, equilíbrio de dano (AD/AP), frontline, CC e risco de counter.
* **Modo Grupo e Duplas:** marque quem está em Duo, Trio, Squad ou Time fechado para avaliar combinações entre rotas e preencher vagas abertas.
* **Reconhecimento automático de amigos:** identifica a conta logada e os amigos pelo Riot ID (salvando o `puuid` localmente) para gerar sugestões individuais por jogador.
* **Counters do meta e simulação de oponente:** lista counters fora da sua Pool (com botão para adicioná-los) e permite simular o oponente de rota para ajustar runas e builds.

### Build adaptativa e Overlay em jogo
* **Build que segue até a partida:** escolhas de runas, feitiços, ordem de habilidades e 6 itens (principais + 4º ao 6º) acompanham você para o **Plano de jogo** (*Início / Meio / Fim*) e para o **Overlay**.
* **Runas e itens situacionais reais:** adapta runas/feitiços por confronto quando há amostra suficiente e sugere respostas contra o time inimigo (armadura, RM, penetração, anticura, anti-escudo, tenacidade), indicando quando trocar um item da build principal.
* **Overlay leve em Summoner's Rift e Ferramenta de Treino:** painel transparente *click-through* nos modos recuado e estendido (`Ctrl+Shift+F9` e `Ctrl+Shift+F10` configuráveis), visível apenas com o jogo em foco. Indica qual habilidade upar e qual a maior sub-peça da receita que cabe no seu ouro atual.

### Meta, Pools, Pós-jogo e Treino
* **Meta & Sinergias:** visões em *Lista*, *Tier List* (com penalização estatística para amostras pequenas/nicho) e *Sinergias* entre pares de rotas, filtráveis por 15 servidores ou Global.
* **Gestão de Pools:** importe automaticamente das suas partidas recentes e maestria, compartilhe com amigos via código (`PGG1:...`) ou arquivo e faça backup completo dos perfis.
* **Pós-jogo & Evolução:** analisa as últimas 40 partidas de Summoner's Rift com radar de 6 pilares (farm, rota, lutas, visão, objetivos, sobrevivência), gráficos de CS/ouro minuto a minuto, tendências e padrões de erro.
* **Aba Treino:** identifica estilo de jogo, alerta de *one-trick*, sugere novos campeões compatíveis com sua Pool e lembra campeões de alta maestria fora de uso.

---

## Interação com o cliente do LoL (Transparência)

Por padrão, o app atua em **modo somente leitura** na LCU e na Live Client Data API oficial da Riot. Qualquer escrita no cliente é **opcional** e explícita:

| Ação | Comportamento | Endpoints LCU utilizados |
|---|---|---|
| **Aceite automático** | Desligado por padrão; atraso configurável (0–8 s); cancela se você interagir antes. | `/lol-matchmaking/v1/ready-check/accept` |
| **Enviar para o LoL** | Executa apenas ao clicar; atualiza somente a página/conjunto `"Pedro.gg"` (itens opcionais). | `/lol-perks/v1/pages`, `/lol-perks/v1/currentpage`, `/lol-champ-select/v1/session/my-selection`, `/lol-item-sets/v1/item-sets/{id}/sets` |
| **Banir / Selecionar / Travar** | Executa apenas na sua vez, ao clicar e confirmar, validando o estado real no cliente. | `/lol-champ-select/v1/session/actions/{id}` (e `/complete`) |

> O overlay lê exclusivamente a Live Client Data API oficial (dados já visíveis na tela), não injeta código no processo do jogo e requer o LoL em modo **Janela** ou **Sem bordas**.

---

## Como funciona o pipeline de dados

Os dados reais de meta são coletados diretamente da API Match-v5 da Riot via GitHub Actions sem custo de servidor e validados estatisticamente antes da publicação:

```mermaid
flowchart LR
  A[Riot Match-v5 API<br/>15 servidores / 4 clusters] --> B[GitHub Actions<br/>Coleta a cada 8h com checkpoint]
  B --> C[Validação + Holdout 10%<br/>meta:check --strict / meta:backtest]
  C --> D[Branch data<br/>meta.json + meta-região.json]
  D --> E[App Desktop<br/>Atualização automática de dados]
```

* **Validação empírica (`holdout.json`):** 10% das partidas coletadas ficam reservadas fora das médias para testar com `pnpm meta:backtest --meta meta.json --holdout holdout.json` se os pesos do recomendador superam o winrate puro.
* **Virada rápida de patch:** o meta publicado migra para o novo patch assim que ele atinge 15 mil partidas (ajustável via `--min-patch-matches`).

---

## Instalação e uso

### Para usuários (Windows)
1. Baixe o instalador `Pedro.gg-Setup-<versão>.exe` na aba **[Releases](https://github.com/PedroSct/pedro-gg-draft-companion/releases)**.
2. Como o executável ainda não possui certificado pago de assinatura de código, o Windows SmartScreen pode exibir um alerta: clique em **Mais informações → Executar assim mesmo**.
3. Abra o League of Legends: o indicador superior mudará de *"Procurando o LoL"* para *"Conectado ao cliente"*. Caso a pasta não seja detectada automaticamente, configure em **Configurações → Escolher pasta**.
4. O instalador não exige privilégios de administrador, não apaga suas Pools ao desinstalar e verifica atualizações nos Releases ao abrir e a cada 4 horas.

### Para desenvolvimento local

O projeto utiliza **pnpm** (o `npm` apresenta falhas com bindings nativos do Vite/rolldown no Windows). Evite clonar o repositório em pastas sincronizadas pelo OneDrive (prefira algo como `C:\pedro.gg`).

```bash
npm install -g pnpm      # apenas uma vez (ou: corepack enable)
pnpm install
pnpm dev                 # inicia o app com recarga automática
pnpm typecheck           # verificação de tipos TypeScript
pnpm test                # executa a suíte Vitest
```

#### Gerar o instalador `.exe`

