### Olá, sou o João 👋

Desenvolvedor full stack com 7 anos de experiência — 4 deles como Assessor Especial na Prefeitura de Osasco, liderando uma equipe de 3 pessoas e 5 sistemas internos em produção.

Um diferencial do meu trabalho: quando o ambiente de desenvolvimento não tinha acesso a bibliotecas prontas (sem NuGet, sem Maven Central), implementei na mão peças que normalmente vêm de um framework — autenticação no formato JWT, hashing de senha com PBKDF2, um parser de JSON em Java puro, um mini test runner em C#. Os 5 projetos abaixo são o resultado disso: cobrem as linguagens mais usadas no mercado brasileiro hoje (C#, PHP, Java, Python, JavaScript/TypeScript), todos com testes automatizados e CI.

💼 [LinkedIn](https://www.linkedin.com/in/joao-vitor-gomes-camargo/) · 📫 jvgomescamargo@gmail.com

---

### Projetos

| Projeto | Stack | O que prova | Links |
|---|---|---|---|
| **ContratosApi** | C#/.NET 8 (Clean Architecture) + Angular | Auth JWT e hashing PBKDF2 implementados na mão; Clean Architecture em 4 camadas; front-end Angular consumindo API real | [Código](https://github.com/Jvcamargo10/ContratosApi) · [Demo ao vivo](https://jvcamargo10.github.io/ContratosApi/) |
| **ValidadorPHP** ↔ **ValidadorJava** | PHP 8.4 puro + Java 21 puro (sem framework) | Mesma regra de validação (CPF/CNPJ/e-mail/data/telefone) implementada de forma independente em duas linguagens, com resultados idênticos — o mesmo trabalho de padronização feito na Prefeitura entre stacks | [PHP](https://github.com/Jvcamargo10/ValidadorPHP) · [Java](https://github.com/Jvcamargo10/ValidadorJava) |
| **GestaoTarefasApi** | Node.js/Express/TypeScript + React | Quadro Kanban com auth JWT (bibliotecas do ecossistema), SQLite, drag-and-drop com fallback acessível por teclado | [Código](https://github.com/Jvcamargo10/GestaoTarefasApi) |
| **AutomacaoPython** | Python (Pillow, openpyxl, reportlab, Flask) | Processamento de imagens em lote e geração de relatórios Excel/PDF — a mesma automação usada no dia a dia da Prefeitura | [Código](https://github.com/Jvcamargo10/AutomacaoPython) |

Todos os repositórios têm README detalhado explicando as decisões de arquitetura, como rodar localmente e a suíte de testes de cada um.

---

### Stack

**Linguagens:** C#, PHP, Python, Java, JavaScript, TypeScript
**Backend:** .NET (Clean Architecture), APIs REST, Node.js/Express
**Frontend:** React, Angular
**Banco de dados:** SQL (PostgreSQL/MySQL), NoSQL (MongoDB/Firebase), SQLite
**Infra:** Docker, CI/CD (GitHub Actions)
