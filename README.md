 TradeStation - Plataforma de Troca de Jogos e Consoles

Um MicroSaaS voltado para gamers que desejam trocar jogos e consoles de forma simples, segura e rápida.  
A ideia é conectar pessoas que possuem itens em bom estado e querem negociar diretamente sem precisar de intermediários.

---

 Nicho / Problema a Ser Resolvido

O mercado de jogos e consoles está cada vez mais caro, e muitos jogadores acabam acumulando títulos ou consoles que não utilizam mais.  
O TradeStation resolve isso oferecendo uma plataforma de trocas diretas, onde usuários podem:

- Publicar seus jogos e consoles disponíveis para troca.  
- Buscar itens que desejam adquirir.  
- Negociar diretamente com outros jogadores.  
- Avaliar usuários e garantir maior segurança nas trocas.

---

 Tecnologias Utilizadas

| Tecnologia | Função |
|-------------|--------|
| HTML5 | Estrutura do front-end |
| CSS3 / TailwindCSS | Estilização rápida e responsiva |
| JavaScript (ES6+) | Lógica e interatividade do app |
| React.js | Framework para interface dinâmica |
| Node.js (opcional) | Back-end e integração com banco de dados |
| PostgreSQL | Banco de dados relacional para persistência das trocas e usuários |

---

 Instalação e Execução

Siga os passos abaixo para rodar o projeto localmente:

 1. Clone o repositório
```bash
git clone https://github.com/stalloneoliveira/tradestation.git
cd tradestation
```

 2. Instale as dependências
```bash
npm install
```

 3. Execute o projeto
```bash
npm start
```

O app será iniciado em `http://localhost:5173` ou `http://localhost:3000` (dependendo da configuração do React).

---

 Modelagem do Banco de Dados

A modelagem inicial do banco (PostgreSQL) pode ser representada assim:

 Entidades Principais
```
Usuário (User)
- id (PK)
- nome
- email
- senha
- cidade
- avaliação (float)

Produto (Product)
- id (PK)
- nome
- tipo (jogo ou console)
- descrição
- estado (novo/usado)
- imagem_url
- id_usuario (FK -> User)

Troca (Trade)
- id (PK)
- id_produto_envia (FK -> Product)
- id_produto_recebe (FK -> Product)
- status (pendente / aceito / concluído)
- data_criacao
```

 Relacionamentos
- Um usuário pode cadastrar vários produtos.  
- Uma troca envolve dois produtos pertencentes a dois usuários diferentes.

Diagrama simplificado:
```
User (1) ───< Product (N)
Product (2) ───< Trade >───(2) Product
```

---

 Futuras Melhorias

- Sistema de chat entre usuários.  
- Autenticação com JWT.  
- API REST com Node.js.  
- Upload de imagens pelo Cloudinary.  
- Sistema de recomendações de trocas.  

---

 Contribuição

Sinta-se à vontade para contribuir!  
Basta fazer um fork, criar uma branch e enviar um pull request.

---

 Licença

Este projeto está sob a licença **Digital College Aldeota & Stallone Mário**.  
Todos os direitos reservados.

---

Feito por **Stallone Mário** – Projeto acadêmico da **Digital College Aldeota**.

