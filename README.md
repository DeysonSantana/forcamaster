# 🪓 ForcaMaster Pro — Documentação Técnica e Arquitetura do Sistema

<p align="center">
  <img src="assets/icons/icon-192x192.png" alt="ForcaMaster Pro Logo" width="110" style="border-radius: 22px; box-shadow: 0 8px 24px rgba(0,0,0,0.2);" />
</p>

<p align="center">
  <strong>Jogo da Forca PWA 100% Offline-First, construído com Vanilla ES6+ Modules (Zero Build Step), áudio procedural via Web Audio API, suporte pleno à língua portuguesa, login com Google Firebase, salas multiplayer em tempo real e geração de desafios com Google Gemini AI.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Arquitetura-Vanilla_ES6%2B_Modules-f7df1e?style=for-the-badge&logo=javascript&logoColor=black" alt="Vanilla ES6+" />
  <img src="https://img.shields.io/badge/PWA-100%25_Offline--First-10b981?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA Ready" />
  <img src="https://img.shields.io/badge/Multiplayer-Firestore_Real--Time-f72585?style=for-the-badge&logo=firebase&logoColor=white" alt="Multiplayer" />
  <img src="https://img.shields.io/badge/Auth-Google_Sign--In-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Auth" />
  <img src="https://img.shields.io/badge/Audio-Web_Audio_API_(0kb)-00f2fe?style=for-the-badge" alt="Web Audio API" />
  <img src="https://img.shields.io/badge/AI-Google_Gemini-3b82f6?style=for-the-badge&logo=google&logoColor=white" alt="Gemini AI" />
  <img src="https://img.shields.io/badge/License-MIT-gray?style=for-the-badge" alt="MIT License" />
</p>

> **Propósito deste documento:** Este `README.md` é a **fonte única de verdade** (*Single Source of Truth*) do projeto. Ele foi estruturado para fornecer contexto completo sobre funcionamento, arquitetura, dependências, contratos de dados e decisões de design para que **qualquer humano, desenvolvedor ou agente de IA** possa compreender, auditar e evoluir a aplicação sem fricção. **Regra de manutenção:** toda alteração realizada no código-fonte deve ser registrada na seção [📜 Histórico de Alterações (Changelog)](#-histórico-de-alterações-changelog).

---

## 📋 Índice

1. [Visão Geral e Princípios de Construção](#-visão-geral-e-princípios-de-construção)
2. [Stack, Bibliotecas e Dependências](#-stack-bibliotecas-e-dependências)
3. [Arquitetura de Arquivos e Mapa de Módulos](#-arquitetura-de-arquivos-e-mapa-de-módulos)
4. [Fluxo de Dados e Ciclo de Vida](#-fluxo-de-dados-e-ciclo-de-vida)
5. [Contratos de Dados e Persistência](#-contratos-de-dados-e-persistência)
6. [Como Cada Funcionalidade Foi Construída](#-como-cada-funcionalidade-foi-construída)
7. [Design System, Temas e Responsividade](#-design-system-temas-e-responsividade)
8. [Como Executar Localmente e Fazer Deploy](#-como-executar-localmente-e-fazer-deploy)
9. [Histórico de Alterações (Changelog)](#-histórico-de-alterações-changelog)

---

## 🌟 Visão Geral e Princípios de Construção

O **ForcaMaster Pro** é uma *Single-Page Application* (SPA) e *Progressive Web App* (PWA) inspirada na arquitetura descentralizada do ecossistema **QuizMaster**.

### Pilares Arquiteturais
- **Zero Build Step (Sem Bundler / Sem `node_modules`):** Escrita integralmente em **HTML5 semântico**, **CSS3 moderno** (Variáveis CSS + `clamp()` + Grid/Flexbox) e **JavaScript ES6+ Modules nativos** (`<script type="module" src="js/app.js">`). Qualquer servidor de arquivos estáticos (como GitHub Pages) serve a aplicação diretamente.
- **100% Offline-First:** Um Service Worker (`service-worker.js`, cache `forcamaster-v4`) pré-armazena todos os assets locais essenciais com estratégia *Cache-First*, permitindo jogar, sintetizar som, gerar QR Codes e consultar estatísticas sem conexão com a internet.
- **Dual-Mode (Local Fallback + Cloud Sync):**
  - **Modo Local/Convidado:** Sem internet ou sem login, todas as estatísticas, tema, áudio e até simulações locais funcionam usando `localStorage` e memória.
  - **Modo Nuvem (Firebase):** Quando online, conecta-se ao projeto Firebase (`quizmaster-f9388`) para login social com Google (`Firebase Auth`) e partidas multiplayer em grupo sincronizadas em tempo real (`Cloud Firestore`).
- **Roteamento Baseado em Hash (`window.location.hash`):** Permite compartilhar salas multiplayer (`#room=PIN`) e desafios assíncronos (`#challenge=BASE64_JSON`) sem exigir reescrita de rotas no servidor.

---

## 📦 Stack, Bibliotecas e Dependências

O projeto **não possui dependências de compilação ou pacotes npm** (`package.json` inexistente propositalmente). Todas as capacidades são providas por **APIs nativas do navegador** e **importações ES Modules via CDN oficial**.

### 1. Dependências Externas (CDNs e APIs Cloud)
| Dependência | Versão / Endpoint | Finalidade | Onde é carregada |
| :--- | :--- | :--- | :--- |
| **Firebase App SDK** | `10.13.0` (`gstatic.com/firebasejs/10.13.0/firebase-app.js`) | Inicialização do app Firebase no cliente | `js/firebaseConfig.js` |
| **Firebase Auth SDK** | `10.13.0` (`gstatic.com/firebasejs/10.13.0/firebase-auth.js`) | `getAuth`, `GoogleAuthProvider`, `signInWithPopup`, `onAuthStateChanged`, `signOut` | `js/firebaseConfig.js`, `js/authManager.js` |
| **Firebase Firestore SDK** | `10.13.0` (`gstatic.com/firebasejs/10.13.0/firebase-firestore.js`) | `getFirestore`, `doc`, `setDoc`, `getDoc`, `updateDoc`, `onSnapshot` | `js/firebaseConfig.js`, `js/roomManager.js` |
| **Google Gemini API** | `v1beta` (`models/gemini-1.5-flash:generateContent`) | Geração sob demanda de palavras e dicas em JSON (arquitetura BYOK — *Bring Your Own Key*) | `js/aiService.js` |
| **Google Fonts** | `Poppins` (pesos `400, 600, 700, 800`) | Tipografia principal da interface | `index.html` |

### 2. APIs Nativas do Navegador Utilizadas (Zero Overhead)
| API Nativa | Finalidade | Onde é utilizada |
| :--- | :--- | :--- |
| **Web Audio API** (`AudioContext` / `OscillatorNode`) | Síntese procedural de efeitos sonoros (0 KB de arquivos `.mp3`/`.wav`) | `js/audio.js` |
| **Canvas 2D API** | Geração algorítmica local de QR Codes (matriz `25x25` com *Finder Patterns*) | `js/shareManager.js` |
| **Service Worker & Cache Storage API** | Cache *Cache-First* e funcionamento offline completo | `service-worker.js`, `js/app.js` |
| **Web Storage API (`localStorage`)** | Persistência de perfil, histórico, tema, mudo, API Key Gemini, ID de convidado e config Firebase | `statsManager.js`, `themeManager.js`, `audio.js`, `aiService.js`, `authManager.js`, `firebaseConfig.js` |
| **Clipboard & History API** | Cópia de links de sala/desafio e limpeza de hash na URL sem reload | `js/shareManager.js` |
| **FileReader API** | Leitura e restauração de backup de estatísticas em arquivo `.json` | `js/app.js`, `js/statsManager.js` |
| **Unicode Normalization (`String.prototype.normalize('NFD')`)** | Remoção de diacríticos para comparação transparente de letras acentuadas | `js/words.js` |

---

## 🗺️ Arquitetura de Arquivos e Mapa de Módulos

```text
app-forca/
├── index.html                   # Estrutura semântica SPA, SVG da forca, teclado e 7 modais acessíveis
├── style.css                    # Design System, 5 temas via [data-theme], layout fluido e contenção mobile
├── manifest.json                # Manifesto PWA (display: standalone, ícones 192/512)
├── service-worker.js            # Cache-First resiliente (forcamaster-v4) ignorando APIs externas
├── README.md                    # Documentação técnica completa e registro vivo de alterações
├── assets/
│   ├── icons/
│   │   ├── icon-192x192.png     # Ícone PWA 192x192
│   │   └── icon-512x512.png     # Ícone PWA 512x512
│   └── sounds/                  # Diretório reservado (áudio é 100% sintetizado em js/audio.js)
└── js/
    ├── app.js                   # AppController: orquestrador central, DOM, eventos, modais e PWA
    ├── firebaseConfig.js        # FirebaseService: inicialização v10 CDN, status online/offline e BYOC
    ├── authManager.js           # AuthManager: Google Sign-In, fallback convidado e perfil
    ├── roomManager.js           # RoomManager: salas multiplayer (coleção forca_rooms) via onSnapshot
    ├── gameEngine.js            # GameEngine: regras da forca, pontuação, slots e padrão Observer
    ├── words.js                 # WORD_BANK (pt-BR), removeAccents(), normalizeChar() e filtros
    ├── keyboard.js              # VirtualKeyboard: teclado ABNT2, teclado físico e sincronia C/Ç
    ├── audio.js                 # AudioEngine: sintetizador Web Audio API
    ├── themeManager.js          # ThemeManager: 5 temas visuais + meta theme-color
    ├── statsManager.js          # StatsManager: métricas, histórico (30 jogos) e export/import JSON
    ├── shareManager.js          # ShareManager: links Base64 UTF-8 (#challenge=) e QR Code em Canvas
    └── aiService.js             # AIService: integração REST com Google Gemini (BYOK)
```

### Contrato de Módulos (`js/`)

| Módulo | Classe / Exports Principais | Responsabilidade | Dependências Internas |
| :--- | :--- | :--- | :--- |
| `js/app.js` | `AppController` | Cacheia elementos DOM, conecta teclado, jogo, auth, salas, modais, menu toggle mobile e registra o Service Worker | Todos os módulos em `js/` |
| `js/firebaseConfig.js` | `DEFAULT_FIREBASE_CONFIG`, `firebaseService` | Inicializa Firebase App, Auth e Firestore; detecta rede (`online`/`offline`); suporta config customizada (`BYOC`) e migra configs dummy antigas | Nenhuma |
| `js/authManager.js` | `authManager` | Gerencia login/logout Google (`signInWithPopup`), escuta `onAuthStateChanged`, gera ID anônimo local (`guest_*`) e trata erros de popup/domínio | `firebaseConfig.js`, `statsManager.js`, `audio.js` |
| `js/roomManager.js` | `RoomManager`, `roomManager` | Cria salas com PIN de 6 dígitos no Firestore (`forca_rooms/{pin}`), entra em salas, sincroniza palpites em tempo real (`onSnapshot`) e avança rodadas | `firebaseConfig.js`, `authManager.js`, `words.js`, `audio.js` |
| `js/gameEngine.js` | `MAX_ERRORS` (`6`), `GameEngine`, `game` | Controla estado da partida (`idle`, `playing`, `won`, `lost`), chutes, pontuação por dificuldade/tempo/erros e gera grupos de slots | `words.js`, `audio.js` |
| `js/words.js` | `WORD_BANK`, `removeAccents`, `normalizeChar`, `getRandomWord`, `getCategories` | Banco de palavras em pt-BR com acentos e hífens; normalização Unicode `NFD` e conversão `Ç -> C` | Nenhuma |
| `js/keyboard.js` | `VirtualKeyboard` | Renderiza teclado QWERTY ABNT2 em 3 linhas, captura teclado físico (`keydown`), ignora inputs de formulário e sincroniza estado visual de `C` e `Ç` | `audio.js`, `words.js` |
| `js/audio.js` | `sound` | Sintetiza sons (`playKeyTick`, `playCorrect`, `playWrong`, `playWin`, `playLose`, `playHint`) com `OscillatorNode` | Nenhuma |
| `js/themeManager.js` | `THEMES`, `themeManager` | Aplica e persiste um dos 5 temas via atributo `data-theme` no `<html>` e atualiza `<meta name="theme-color">` | Nenhuma |
| `js/statsManager.js` | `StatsManager`, `statsManager` | Persiste vitórias, derrotas, sequência atual/máxima, pontuação total, últimas 30 partidas e backup `.json` | Nenhuma |
| `js/shareManager.js` | `ShareManager`, `shareManager` | Codifica/decodifica desafios em Base64 UTF-8 na URL (`#challenge=...`), copia links e desenha QR Codes no `<canvas>` | Nenhuma |
| `js/aiService.js` | `AIService`, `aiService` | Armazena API Key Gemini localmente e consulta `gemini-1.5-flash` para gerar `{ word, category, hint, difficulty }` | Nenhuma |

---

## 🔄 Fluxo de Dados e Ciclo de Vida

```mermaid
flowchart TD
    User([Usuário / Navegador]) --> HTML[index.html + style.css]
    HTML --> App[js/app.js - AppController]

    App -->|Registra| SW[service-worker.js - Cache forcamaster-v4]
    App -->|Solo / Desafio / IA| Engine[js/gameEngine.js - Observer]
    App -->|Teclas virtuais e físicas| KB[js/keyboard.js]
    KB -->|handleGuessAction| App

    Engine -->|Normaliza letras| Words[js/words.js]
    Engine -->|Efeitos sonoros| Audio[js/audio.js - Web Audio API]
    Engine -->|Fim de partida| Stats[js/statsManager.js - LocalStorage]

    App -->|Login Google| Auth[js/authManager.js]
    App -->|Sala em Grupo| Room[js/roomManager.js]
    Auth --> FB[js/firebaseConfig.js - quizmaster-f9388]
    Room --> FB
    FB -->|Auth + Firestore onSnapshot| Cloud[(Google Firebase)]

    App -->|Tema IA| AI[js/aiService.js] -->|POST REST| Gemini[(Google Gemini API)]
    App -->|Link / QR| Share[js/shareManager.js] -->|Canvas + Hash| HTML
```

### Sequência de Inicialização (`AppController.init()`)
1. `cacheDomElements()` mapeia todos os elementos interativos, botões, modais e partes do SVG da forca.
2. `initPWA()` registra `./service-worker.js` no evento `window.load`.
3. `themeManager.init()` aplica o tema salvo (`nintendo` por padrão).
4. `initVirtualKeyboard()` instancia `VirtualKeyboard` e conecta o callback de chute.
5. `populateCategorySelects()` preenche os `<select>` de categoria para filtro solo e criação de sala.
6. `bindEvents()` registra listeners de clique, modais, menu toggle mobile, backup JSON, IA e `Escape`.
7. `setupGameSubscription()`, `setupAuthSubscription()` e `setupRoomSubscription()` inscrevem a UI nos estados reativos.
8. `authManager.init()` inicializa o Firebase em background sem bloquear a renderização inicial.
9. Verifica roteamento por hash:
   - Se houver `#room=XXXXXX`, abre o modal de salas na aba **Entrar com PIN** preenchida.
   - Se houver `#challenge=...`, decodifica e inicia o desafio remoto.
   - Caso contrário, chama `startNewGame()` no modo solo.

---

## 🗄️ Contratos de Dados e Persistência

### 1. Estado do Jogo Solo (`GameEngine.state`)
```typescript
interface GameState {
  originalWord: string;       // Ex: "PÃO DE QUEIJO"
  normalizedWord: string;     // Ex: "PAO DE QUEIJO"
  category: string;           // Ex: "Gastronomia"
  hint: string;
  mode: 'solo' | 'challenge' | 'ai' | 'pvp';
  difficulty: 'facil' | 'medio' | 'dificil';
  guessedLetters: Set<string>; // Letras normalizadas A-Z
  wrongGuesses: number;       // 0 a 6 (MAX_ERRORS)
  status: 'idle' | 'playing' | 'won' | 'lost';
  startTime: number | null;
  endTime: number | null;
  score: number;
}
```

### 2. Sala Multiplayer no Cloud Firestore (`forca_rooms/{pin}`)
```typescript
interface RoomData {
  pin: string;                // 6 dígitos numéricos (ex: "849201")
  hostId: string;             // UID Firebase ou "guest_xxxxxxx"
  hostName: string;
  status: 'waiting' | 'playing' | 'round_end';
  word: string;               // Palavra original em caixa alta
  normalizedWord: string;     // Palavra normalizada sem acentos
  category: string;
  hint: string;
  difficulty: 'facil' | 'medio' | 'dificil';
  guessedLetters: string[];   // Array de letras normalizadas já tentadas
  wrongGuesses: number;
  maxErrors: number;          // Padrão: 6
  currentRound: number;
  createdAt: number;          // Timestamp em ms
  players: Record<string, {
    name: string;
    score: number;
    avatar: string;           // URL da foto Google ou emoji ('👑' / '🎮')
    isHost: boolean;
    joinedAt: number;
  }>;
}
```

### 3. Chaves de Persistência (`localStorage`)
| Chave | Módulo | Conteúdo |
| :--- | :--- | :--- |
| `forcamaster_profile_v2` | `statsManager.js` | Nome do jogador, total de jogos, vitórias, derrotas, streaks, pontuação e últimas 30 partidas |
| `forcamaster_theme` | `themeManager.js` | ID do tema ativo (`nintendo`, `dark-neon`, `cyberpunk`, `emerald`, `midnight`) |
| `forcamaster_muted` | `audio.js` | String `'true'` ou `'false'` |
| `forcamaster_gemini_api_key` | `aiService.js` | Chave pessoal da API Google Gemini (BYOK) |
| `forcamaster_guest_id` | `authManager.js` | Sufixo aleatório do UID anônimo local (`guest_<id>`) |
| `forcamaster_firebase_custom_config` | `firebaseConfig.js` | JSON opcional de projeto Firebase customizado (BYOC) |

---

## ⚙️ Como Cada Funcionalidade Foi Construída

### 1. Suporte Integral ao Português (Acentos, Cedilha e Caracteres Especiais)
- Em `js/words.js`, `removeAccents()` e `normalizeChar()` utilizam `.normalize('NFD').replace(/[\u0300-\u036f]/g, '')` e convertem `Ç` para `C`.
- A palavra é mantida em duas versões: `originalWord` (exibida ao jogador com acentos reais) e `normalizedWord` (usada na lógica de acerto/erro).
- Ao digitar `A`, todas as ocorrências de `A`, `Á`, `À`, `Â` e `Ã` são reveladas com sua grafia original.
- Em `js/keyboard.js`, os botões são indexados em `Map<normChar, Set<HTMLButtonElement>>`, permitindo que `C` e `Ç` sejam marcados simultaneamente como acerto ou erro.
- Espaços separam `.word-group` distintos e caracteres não-alfabéticos (`-`, `'`, etc.) recebem a classe `.slot.special`, aparecendo revelados sem contabilizar erro.

### 2. Cálculo de Pontuação
- **Modo Solo (`GameEngine.calculateScore`)**:
  - Pontuação base por dificuldade: `facil` (`100`), `medio` (`250`), `dificil` (`500`).
  - Bônus de tempo: `Math.max(0, 120 - timeSeconds) * 2`.
  - Penalidade por erro: `wrongGuesses * 25`.
  - Mínimo garantido na vitória: `50` pontos (`0` na derrota).
- **Modo Multiplayer (`RoomManager.guessLetter`)**:
  - Cada letra acertada soma `60` pontos ao jogador autor do palpite, ou `200` pontos caso o palpite complete a palavra.

### 3. Salas Multiplayer em Tempo Real (`#room=PIN`)
- Gerenciadas por `js/roomManager.js` na coleção `forca_rooms` do Firestore.
- Ao criar a sala, o Host recebe um PIN de 6 dígitos, link direto `#room=PIN` e QR Code desenhado no `<canvas id="lobby-qr-canvas">`.
- Todos os participantes assinam o documento via `onSnapshot`. Quando qualquer jogador clica em uma letra, o tabuleiro, os corações de vida, o desenho SVG da forca, o teclado e os placares individuais atualizam em tempo real em todos os dispositivos.
- Ao final da rodada (`status === 'round_end'`), `showMultiplayerEndgame()` exibe o pódio ordenado (`🥇`, `🥈`, `🥉`).

### 4. Autenticação Google e Credenciais Compartilhadas com o QuizMaster
- `js/firebaseConfig.js` utiliza as credenciais ativas do projeto Firebase `quizmaster-f9388`.
- `getStoredConfig()` realiza migração automática caso detecte configurações placeholder antigas (`Dummy` ou `forcamaster-pro`) no `localStorage`.
- `js/authManager.js` usa `signInWithPopup` com `GoogleAuthProvider` (`prompt: 'select_account'`) e mapeia erros comuns (`auth/popup-closed-by-user`, `auth/popup-blocked`, `auth/unauthorized-domain`) para mensagens claras em português.
- Usuários também podem inserir credenciais próprias no acordeão *Configuração Personalizada do Firebase (Opcional)*.

### 5. Síntese Sonora Procedural (Web Audio API)
- `js/audio.js` gera 6 perfis sonoros usando `OscillatorNode` (`sine`, `triangle`, `sawtooth`) e rampas exponenciais de ganho (`GainNode`), com lazy-initialization segura para políticas de autoplay dos navegadores.

### 6. Desafios com IA Generativa (Google Gemini)
- `js/aiService.js` envia um prompt estruturado para `gemini-1.5-flash` solicitando resposta estrita em JSON `{ word, category, hint, difficulty }`, faz extração tolerante de blocos JSON via regex e inicia a partida no modo `ai`.

---

## 🎨 Design System, Temas e Responsividade

### 5 Temas Semânticos (`[data-theme]`)
Definidos em `style.css` e gerenciados por `js/themeManager.js`:
1. 🔴 **Nintendo Arcade** (`nintendo` — padrão)
2. ⚡ **Dark Neon** (`dark-neon`)
3. 🟣 **Cyberpunk** (`cyberpunk`)
4. 🟢 **Emerald Matrix** (`emerald`)
5. 🌑 **Midnight AMOLED** (`midnight`)

### Engenharia de Responsividade Extrema (Zero Rolagem Lateral)
- **Contenção de Viewport:** `html` e `body` aplicam `width: 100%; max-width: 100%; overflow-x: hidden; box-sizing: border-box;`, com `min-height: 100dvh` e `env(safe-area-inset-*)` para entalhes (*notches*).
- **Menu Toggle Mobile (`< 600px`):** No desktop (`>= 600px`), as ações aparecem em barra horizontal; no mobile, o botão `#btn-menu-toggle` (`☰` / `✕`) abre um dropdown retrátil acessível (`aria-expanded`, fechamento automático ao clicar fora, pressionar `Escape` ou selecionar um item).
- **Cabeçalho Compacto (`<= 400px`):** `.brand-title` usa `text-overflow: ellipsis` e `.brand-subtitle` é ocultado para preservar espaço dos controles.
- **Slots de Palavras Contidos:** `.word-slots` possui `overflow-x: hidden`, `.word-group` permite `flex-wrap: wrap` e `.slot` escala fluidamente (`width: clamp(18px, 5.2vw, 38px); min-width: 0; flex-shrink: 1;`) para que palavras de 12–18 caracteres não estourem telas de 320px.
- **Teclado Virtual Fluido:** `.virtual-key` utiliza `flex: 1 1 0; min-width: 0; touch-action: manipulation;` para caber confortavelmente em linhas de 10 teclas até em 320px.
- **Action Bar em Grid Mobile (`<= 520px`):** Os 4 botões inferiores se reorganizam em um grid `2x2` (`grid-template-columns: repeat(2, 1fr)`).
- **Modais Seguros:** `.modal-card` limita-se a `width: min(100%, 480px); max-width: calc(100vw - 20px); overflow-x: hidden;`.

---

## 🚀 Como Executar Localmente e Fazer Deploy

### Execução Local
Como a aplicação usa **ES6 Modules** nativos, abra via servidor HTTP estático (não via `file://`):

```bash
# Opção 1: Node.js (npx)
npx serve .

# Opção 2: Python 3
python -m http.server 8000
```
Acesse `http://localhost:8000` (ou a porta indicada pelo `serve`).

### Deploy no GitHub Pages
1. No repositório GitHub, acesse **Settings > Pages**.
2. Em **Source / Branch**, selecione `main` e a pasta `/ (root)`.
3. Salve e aguarde a publicação.
4. *(Opcional para Google Sign-In)* Certifique-se de que o domínio do GitHub Pages (ex: `deysonsantana.github.io`) esteja listado em **Firebase Console > Authentication > Settings > Authorized domains**.

---

## 📜 Histórico de Alterações (Changelog)

> **Convenção Obrigatória:** Sempre que qualquer alteração funcional, visual, arquitetural ou de configuração for realizada neste projeto, adicione uma nova entrada no topo desta lista informando a data, o escopo e os arquivos impactados.

### `[2026-12-02]` — Documentação Viva e Contexto Completo para Humanos e IAs
- **Alteração:** Reescrita completa do `README.md` consolidando stack, dependências (CDNs e APIs nativas), mapa de módulos, diagrama Mermaid de fluxo de dados, contratos de dados (`GameState`, `RoomData`, `localStorage`), detalhamento construtivo das funcionalidades, regras de responsividade e protocolo obrigatório de Changelog.
- **Arquivos impactados:** `README.md`.

### `[2026-09-16]` — Integração das Credenciais Firebase do QuizMaster (`fc5bc7b`)
- **Alteração:** Substituição das credenciais placeholder pelas credenciais ativas do projeto Firebase `quizmaster-f9388` em `DEFAULT_FIREBASE_CONFIG`, adição de migração automática de configs dummy no `localStorage` (`getStoredConfig()`) e tratamento de erros amigável em português no login com Google (`popup-closed-by-user`, `popup-blocked`, `unauthorized-domain`).
- **Arquivos impactados:** `js/firebaseConfig.js`, `js/authManager.js`.

### `[2026-09-16]` — Eliminação de Rolagem Lateral e Contenção Mobile (`4f4fd08`)
- **Alteração:** Correção de `overflow-x` em viewports estreitas (320px–420px): contenção em `html`/`body`, quebra fluida em `.word-group` e `.slot`, `min-width: 0` e `flex: 1 1 0` nas teclas do teclado virtual, grid `2x2` na `.action-bar` (`<= 520px`), truncamento do título no cabeçalho (`<= 400px`) e contenção de `.modal-card` e `.form-input`.
- **Arquivos impactados:** `style.css`.

### `[2026-09-16]` — Menu Toggle Retrátil no Mobile (`e134fef`)
- **Alteração:** Implementação do botão `#btn-menu-toggle` e menu dropdown retrátil `#nav-menu` para telas `< 600px`, com suporte a `aria-expanded`, fechamento por clique externo, tecla `Escape` e seleção de ação.
- **Arquivos impactados:** `index.html`, `style.css`, `js/app.js`.

### `[2026-09-16]` — Autenticação Google, Salas Multiplayer em Tempo Real e Responsividade (`9ccde93`)
- **Alteração:** Adição de login com Google via Firebase Auth (`js/authManager.js`), criação/entrada em salas multiplayer com PIN de 6 dígitos e sincronização via Cloud Firestore (`js/roomManager.js`), pódio ao vivo, banner multiplayer, atualização do Service Worker para `forcamaster-v4` e ajustes responsivos iniciais.
- **Arquivos impactados:** `index.html`, `style.css`, `service-worker.js`, `js/app.js`, `js/firebaseConfig.js`, `js/authManager.js`, `js/roomManager.js`.

### `[2026-09-16]` — Documentação Inicial (`941622e`)
- **Alteração:** Criação do `README.md` inicial do ForcaMaster Pro com visão geral, funcionalidades, estrutura de pastas e instruções de execução/deploy.
- **Arquivos impactados:** `README.md`.

### `[2026-09-16]` — Lançamento Inicial da Arquitetura Modular (`e4798e7`)
- **Alteração:** Estrutura base do ForcaMaster Pro em ES6 Modules: motor de jogo com suporte a acentos e diacríticos (`js/gameEngine.js`, `js/words.js`), teclado ABNT2 (`js/keyboard.js`), áudio procedural Web Audio API (`js/audio.js`), 5 temas (`js/themeManager.js`), estatísticas com backup JSON (`js/statsManager.js`), compartilhamento via hash + QR Code (`js/shareManager.js`), gerador via Gemini AI (`js/aiService.js`) e PWA (`manifest.json`, `service-worker.js`).
- **Arquivos impactados:** `index.html`, `style.css`, `manifest.json`, `service-worker.js`, `js/*`, `assets/icons/*`.

---

## 📄 Licença

Distribuído sob a licença **MIT**.

<p align="center">
  Desenvolvido por <strong>Deyson Santana</strong>.
</p>
