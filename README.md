# EP_Consultoria_Junior
<!-- Quando o logo estiver no repositório, descomente a linha abaixo:
<p align="center"><img src="docs/assets/logo-ep.png" alt="Logo EP Júnior" width="160"></p>
-->

<h1 align="center">Sistema de Gestão Interna — EP Consultoria Júnior</h1>

<p align="center">
  Plataforma web para organizar integrantes, setores, agenda, avisos e indicadores da EP Consultoria Júnior em um só lugar.
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-prot%C3%B3tipo-F19100">
  <img alt="Plataforma" src="https://img.shields.io/badge/plataforma-web%20%7C%20mobile-010043">
</p>

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Perfis e permissões](#perfis-e-permissões)
- [Tecnologias](#tecnologias)
- [Como rodar o projeto](#como-rodar-o-projeto)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Roadmap](#roadmap)
- [Identidade visual](#identidade-visual)
- [Segurança e privacidade](#segurança-e-privacidade)
- [Documentação](#documentação)
- [Equipe](#equipe)

---

## Sobre o projeto

A **EP Consultoria Júnior** é a empresa júnior de Engenharia de Produção, com cerca de 25 integrantes. Hoje boa parte da gestão interna é feita em planilhas e conversas soltas.

Este sistema reúne em uma única aplicação:

- o cadastro e o histórico dos integrantes;
- a comunicação interna (quadro de avisos e agenda);
- o trabalho de cada setor (Marketing, RH, Jurídico, Comercial, Projetos, Financeiro e Presidência);
- uma visão geral da empresa (aba **Status EP**).

O sistema funciona no **computador e no celular**. A primeira versão é uma aplicação web responsiva; depois ela passa a ser instalável no celular como app.

## Funcionalidades

### Primeira entrega (em desenvolvimento)

- **Login e usuários**
  - Acesso por nome de usuário e senha.
  - Contas criadas pelo RH ou pela Presidência quando alguém é aprovado no processo seletivo.
  - Sem "esqueci minha senha": quem precisar trocar a senha procura o RH ou a Presidência.
  - Ex-integrantes têm o acesso bloqueado, mas o histórico deles é mantido.
- **Perfil**
  - O integrante edita os próprios dados (incluindo nome e CPF) e a foto de perfil.
- **RH**
  - Cadastro de integrantes com dados pessoais, cargo e setor.
  - Registro de entrada e saída (desligamento) sem apagar o histórico.
- **Quadro de avisos**
  - Qualquer integrante pode publicar.
  - Avisos para todos ou para um setor; os avisos de setor ficam visíveis para todos.
  - Eventos fixados pelo presidente aparecem no topo.
- **Agenda** (inspirada no Power Planner)
  - **Eventos gerais**: visíveis para todos, sempre em azul-marinho da EP. Só quem criou e o presidente editam ou apagam.
  - **Eventos pessoais**: só o criador vê, com categorias coloridas para juntar faculdade e EP.
  - O presidente pode fixar até **3 eventos**.

### Próximas entregas

- **Setores**, montados aos poucos:
  - **Comercial**: clientes (PF e PJ), observações e alerta depois de 3 meses sem contato.
  - **Projetos**: datas de início e fim, integrantes envolvidos, entregas, finalização com observação e vínculo com cliente e entrada financeira.
  - **Financeiro**: entradas e saídas, balanço de caixa mensal e migração dos dados de 2026.
  - **Marketing**: planejamento de posts e reels e registro semanal de seguidores e métricas.
  - **Jurídico**: estatuto e registros do setor (os contratos não ficam no sistema).
- **Status EP**: dashboard visível para todos, com caixa, saldo, metas de projetos e outros indicadores.
- **Avaliação de desempenho** (adiada).
- **Votações** com voto secreto.

> O sistema **não terá upload de arquivos**; a única imagem enviada é a foto de perfil.

## Perfis e permissões

| Perfil | O que acessa |
|---|---|
| Integrante (qualquer setor) | Todos os setores, agenda, avisos e Status EP |
| RH + Presidência | Tudo acima **e** a área de RH (dados pessoais dos integrantes, criação e bloqueio de contas) |
| Presidente | Tudo acima, fixa eventos e administra o sistema |

Por decisão do cliente, todos os departamentos acessam tudo. A exceção é o **RH**, que fica separado porque guarda dados pessoais.

A administração do sistema passa para o próximo presidente a cada troca de gestão.

## Tecnologias

> ⚠️ Ajuste esta seção conforme a stack for confirmada.

| Camada | Tecnologia |
|---|---|
| Front-end | React (web responsivo; depois PWA instalável) |
| Back-end | NestJS (Node.js + TypeScript) |
| Banco de dados | PostgreSQL |
| Autenticação | Keycloak |
| Hospedagem | Nuvem (a definir) |

O **protótipo** atual guarda os dados no `localStorage` do navegador para que o cliente possa ver as telas antes de existir um back-end.

## Como rodar o projeto

> ⚠️ Preencha com os comandos reais quando o código estiver no repositório.

```bash
# 1. Clonar o repositório
git clone https://github.com/sofs-18/EP_Consultoria_Junior.git
cd EP_Consultoria_Junior

# 2. Instalar as dependências
# ex.: npm install

# 3. Rodar em modo de desenvolvimento
# ex.: npm run dev
```

Variáveis de ambiente: copie `.env.example` para `.env` e preencha os valores. **Nunca** suba o `.env` para o GitHub.

## Estrutura do repositório

```
EP_Consultoria_Junior/
├── docs/                  # Documentação do projeto
│   ├── requisitos/        # Documento de requisitos e atas das reuniões
│   ├── prototipos/        # Telas (mobile e desktop)
│   ├── assets/            # Logo, mascote e outras imagens da marca
│   └── decisoes.md        # Registro de decisões tomadas com o cliente
├── src/                   # Código-fonte
├── .env.example
├── CONTRIBUTING.md
├── CHANGELOG.md
└── README.md
```

## Roadmap

- [x] Levantamento de requisitos com os setores
- [x] Definição das telas mobile e da tela desktop da Presidência
- [ ] Protótipo navegável (login, RH, agenda e quadro de avisos)
- [ ] Validação do protótipo com o cliente
- [ ] Back-end, banco de dados e autenticação
- [ ] Setores (Comercial, Projetos, Financeiro, Marketing, Jurídico)
- [ ] Status EP (dashboard)
- [ ] Versão instalável no celular
- [ ] Avaliação de desempenho e votações

## Identidade visual

| Uso | Cor |
|---|---|
| Laranja (destaques, "EP") | `#F19100` |
| Azul-marinho escuro (textos, eventos gerais) | `#010043` |
| Azul-marinho médio | `#0A0361` → `#0D0277` |
| Branco | `#FFFFFF` |

- **Fonte**: Verdana (`font-family: Verdana, Geneva, Tahoma, sans-serif;`)
- **Mascote**: a formiguinha azul de capacete da EP, usada nas telas de boas-vindas e nos estados vazios.

## Segurança e privacidade

O sistema guarda **dados pessoais reais** (nome, CPF, data de nascimento, número de matrícula), então segue a **LGPD**:

- os dados pessoais ficam visíveis só para o próprio integrante, o RH e a Presidência;
- ex-integrantes perdem o acesso imediatamente ao sair;
- senhas nunca são guardadas em texto puro;
- nenhum dado real deve ser usado no protótipo nem enviado para o repositório.

Encontrou uma falha de segurança? Não abra uma issue pública: veja o [SECURITY.md](SECURITY.md).

## Documentação

- [Documento de requisitos](docs/requisitos/) — versão inicial de 24/11/2026
- [Registro de decisões](docs/decisoes.md)
- [Protótipos de tela](docs/prototipos/)

## Equipe

| Nome | Papel |
|---|---|
| Alexandra | Desenvolvimento |
| Sofia    | Desenvolvimento |
| EP Consultoria Júnior | Cliente |

---

<p align="center">Feito para a <strong>EP Consultoria Júnior</strong> 🐜</p>
