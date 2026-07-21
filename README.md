# Velozes & Furiosos - Álbum Oficial Colecionador

O **Velozes & Furiosos Album** é um tributo interativo à lendária saga cinematográfica de ação e automobilismo. O projeto simula a experiência física de colecionar e folhear um álbum de figurinhas de forma digital e dinâmica.

---

## 🎯 Objetivo do Projeto

O objetivo principal deste projeto é consolidar uma interface interativa rica em animações, efeitos sonoros sintetizados e integração com uma API de backend para gerenciar a coleção de figurinhas sobre a franquia Velozes e Furiosos (envolvendo membros da Família Toretto, parceiros e agentes federais, rivais marcantes e carros icônicos).

---

## 🚀 Funcionalidades e Recursos

- **Folheamento Interativo (Page Flip):** Efeito realista ao arrastar e virar as páginas do álbum usando o mouse ou gestos em telas de toque (touch screens), além de botões de navegação.
- **Sintetizador de Áudio (Web Audio API):** Geração dinâmica via código do som de folhas de papel roçando e virando ao alternar as páginas, oferecendo uma experiência imersiva e livre de arquivos pesados de áudio estático.
- **Integração com API Backend:** Preenchimento dinâmico dos slots vazios com as artes das figurinhas consumidas diretamente a partir do endpoint de um servidor backend.
- **Estética Premium & Moderna:** Efeitos de Glitch, mini-cards flutuantes tridimensionais, gradientes e transições refinadas projetadas especificamente no estilo dark mode futurista com tons de verde.

---

## 📂 Estrutura de Arquivos

O projeto é constituído por três arquivos principais interconectados no frontend:

### 1. `index.html`
Responsável pela estruturação geral e indexação de dados do álbum. 
- Contém a declaração semântica de todas as páginas físicas (da capa à contracapa) e os respectivos slots (`sticker-slot`) associados a cada figurinha de personagem ou carro.
- Importa as folhas de estilos externas, a biblioteca de terceiros `page-flip` via CDN, e as fontes personalizadas diretamente do Google Fonts.

### 2. `app.js`
Centraliza a lógica de interatividade e comunicação.
- Inicializa a API `St.PageFlip` configurando dimensões, limites de estiramento e sombras do livro.
- Implementa o comportamento de arraste (drag) personalizado para as páginas.
- Cria os filtros e o nó de sintetização de ruído branco da Web Audio API para reproduzir o efeito sonoro de papel.
- Faz requisições HTTP (`fetch`) no backend e insere dinamicamente as fotos nos espaços adequados após a verificação de carregamento.

### 3. `style.css`
Controla a estética, o layout e o design responsivo do projeto.
- Define a paleta de cores institucional baseada em tons de verde esmeralda, verde neon e fundo dark florestal profundo.
- Gerencia o alinhamento das páginas em perspectiva (3D) no viewport central.
- Controla as animações chave, incluindo o tremor de glitch no logotipo, a rotação e oscilação dos cartões nas laterais da capa, e a transição suave de "colagem" gradual das figurinhas.

---

## 🛠️ Como Executar o Projeto

1. **Backend:** Assegure-se de que a API de figurinhas esteja em execução. Por padrão, o frontend busca as imagens em `http://localhost:8000`.
   *(Geralmente iniciado com: `cd backend/dia-3 && uvicorn main:app --reload`)*
2. **Frontend:** Sirva a pasta raiz de forma local utilizando extensões como Live Server (no VS Code) ou pelo terminal rodando o Python:
   ```bash
   python -m http.server 3000
   ```
3. Acesse `http://localhost:3000` no seu navegador de preferência para interagir com o álbum.
