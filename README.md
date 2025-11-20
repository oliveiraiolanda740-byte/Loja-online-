# Loja-online-
Loja-online
Estrutura de Pastas
loja-online/
├─ src/
│  ├─ css/
│  │   └─ style.css
│  ├─ js/
│  │   └─ script.js
│  └─ index.html
├─ public/
├─ docs/
└─ README.md


2️⃣ Conteúdo dos Arquivos
src/index.html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Loja Online</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header>
        <h1>Loja Online</h1>
        <nav>
            <ul>
                <li><a href="#produtos">Produtos</a></li>
                <li><a href="#carrinho">Carrinho</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section id="produtos">
            <h2>Produtos</h2>
            <article>
                <h3>Produto Exemplo</h3>
                <p>Descrição do produto.</p>
                <button>Adicionar ao Carrinho</button>
            </article>
        </section>

        <section id="carrinho">
            <h2>Carrinho</h2>
            <p>Seu carrinho está vazio.</p>
        </section>
    </main>

    <footer>
        <p>© 2025 Loja Online</p>
    </footer>

    <script src="js/script.js"></script>
</body>
</html>


src/css/style.css
/* Reset básico */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Body e fontes */
body {
    font-family: Arial, sans-serif;
    line-height: 1.5;
    background-color: #ffffff;
    color: #000000;
}

/* Header */
header {
    background-color: #007bff;
    color: #fff;
    padding: 1rem;
}

header h1 {
    margin-bottom: 0.5rem;
}

nav ul {
    display: flex;
    list-style: none;
    gap: 1rem;
}

nav a {
    color: #fff;
    text-decoration: none;
}

nav a:focus {
    outline: 3px solid #ffdd57;
}

/* Seções */
section {
    padding: 1rem;
}

/* Botão */
button {
    padding: 0.5rem 1rem;
    cursor: pointer;
}

button:focus {
    outline: 3px solid #ffdd57;
}

/* Modo escuro (exemplo) */
body.dark-mode {
    background-color: #121212;
    color: #ffffff;
}

body.dark-mode header {
    background-color: #1e1e1e;
}


src/js/script.js
// Exemplo simples de dark mode toggle
document.addEventListener('DOMContentLoaded', () => {
    const toggleButton = document.createElement('button');
    toggleButton.textContent = "Alternar Modo Escuro";
    toggleButton.style.margin = "1rem";
    document.body.prepend(toggleButton);

    toggleButton.addEventListener('click', () => {
        document.body.classList.toggle('dark-mode');
    });
