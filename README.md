# 🚗 Velozes & Furiosos - Álbum Oficial Colecionador

O **Velozes & Furiosos Album** é um tributo interativo à lendária saga cinematográfica de ação e automobilismo. O projeto simula a experiência física de colecionar e folhear um álbum de figurinhas de forma digital e dinâmica.

---

## 🎯 Objetivo do Projeto

O objetivo principal deste projeto é consolidar uma interface interativa rica em animações, efeitos sonoros sintetizados e integração com uma API de backend para gerenciar a coleção de figurinhas sobre a franquia Velozes e Furiosos, envolvendo membros da Família Toretto, parceiros, agentes federais, rivais marcantes e carros icônicos.

---

## 🚀 Funcionalidades e Recursos

- **Folheamento Interativo (Page Flip):** Efeito realista ao arrastar e virar as páginas utilizando o mouse ou gestos em dispositivos com tela sensível ao toque.
- **Sintetizador de Áudio (Web Audio API):** Geração dinâmica de efeitos sonoros que simulam o atrito e a virada das páginas, proporcionando uma experiência imersiva sem a necessidade de arquivos de áudio.
- **Integração com API Backend:** Preenchimento dinâmico dos slots do álbum consumindo os dados diretamente de uma API desenvolvida em FastAPI.
- **Estética Premium & Moderna:** Interface em modo escuro, efeitos de glitch, mini cards flutuantes, animações e transições suaves.

---

## 📂 Estrutura de Arquivos

### 📄 `index.html`

Responsável pela estrutura geral do álbum.

- Define todas as páginas do álbum.
- Contém os slots (`sticker-slot`) onde as figurinhas serão inseridas.
- Importa a biblioteca **PageFlip**, folhas de estilo e fontes.

### ⚙️ `app.js`

Centraliza toda a lógica da aplicação.

- Inicializa o **PageFlip**.
- Controla a navegação entre as páginas.
- Gera os efeitos sonoros utilizando a **Web Audio API**.
- Realiza requisições HTTP (`fetch`) para a API.
- Insere dinamicamente as imagens das figurinhas.

### 🎨 `style.css`

Responsável pelo design da aplicação.

- Define a paleta de cores.
- Controla o layout responsivo.
- Implementa animações, efeitos visuais e transições.

---

## 🛠️ Como Executar o Projeto

### 1. Clone este repositório

```bash
git clone https://github.com/iam-luan/Album-Velozes-e-furiosos.git
```

### 2. Execute a API (Backend)

Este projeto consome uma API desenvolvida em FastAPI.

O backend está disponível em:

👉 **https://github.com/iam-luan/album-velozes-furiosos-api**

Após clonar o backend, instale as dependências e execute:

```bash
uvicorn main:app --reload
```

A API ficará disponível em:

```
http://localhost:8000
```

### 3. Execute o Frontend

Utilize uma extensão como **Live Server** no VS Code ou execute um servidor HTTP local:

```bash
python -m http.server 3000
```

Depois acesse:

```
http://localhost:3000
```

---

## 🛠️ Tecnologias Utilizadas

### Frontend

- HTML5
- CSS3
- JavaScript (ES6)
- PageFlip.js
- Web Audio API

### Backend

- Python
- FastAPI
- Uvicorn

---

## 🔗 Backend

A API utilizada neste projeto está disponível em:

👉 https://github.com/iam-luan/album-velozes-furiosos-api
