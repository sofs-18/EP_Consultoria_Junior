# Registro de decisões

Este arquivo guarda as decisões tomadas com o cliente (EP Consultoria Júnior) e as decisões técnicas do projeto, sempre com a data.

**Como usar**
- Cada decisão nova entra no topo da seção do dia, com um código (`D-XX`).
- Uma decisão **nunca é apagada**. Quando ela muda, marque a antiga como ~~substituída~~ e aponte para a nova.
- Itens ainda sem resposta ficam em [Pendências](#pendências).

**Legenda de status**
- ✅ Vigente
- 🔁 Substituída (ver a decisão indicada)
- ⏸️ Adiada

---

## Resumo das decisões vigentes

| Tema | Decisão |
|---|---|
| Plataforma | Aplicação web responsiva (celular e computador); depois, app instalável |
| Acesso | Todos os setores acessam tudo, exceto o RH (dados pessoais), que fica com RH + Presidência |
| Login | Nome de usuário e senha, sem "esqueci minha senha" |
| Arquivos | Sem upload de arquivos; só foto de perfil |
| Contratos | Não ficam no sistema |
| Agenda | Eventos gerais e pessoais; o presidente fixa até 3 eventos |
| Avisos | Qualquer integrante publica; eventos fixados ficam no topo |
| Primeira entrega | Usuários, RH, agenda e quadro de avisos |
| Desempenho | Adiado |

---

## 03/12/2026 — Reunião com o cliente

### D-20 — Sem upload de arquivos ✅
O sistema **não terá upload de arquivos**. A única imagem enviada pelo usuário é a foto de perfil.
Substitui: D-07 (arquivos e anexos do documento de requisitos).

### D-19 — Mascote e identidade visual no protótipo ✅
O protótipo deve seguir a identidade visual oficial da EP (cores, fonte Verdana e logo) e usar o mascote (a formiguinha).
Referências: `claude/identidade-visual-ep-junior.md`, o Canva da marca e o Instagram @epjunior_.

### D-18 — Contratos fora do sistema ✅
O cliente decidiu **não** subir os contratos no aplicativo.
Substitui: D-05 (Jurídico guardando contratos prontos).

### D-17 — Cores da agenda ✅
- Eventos gerais: sempre no **azul-marinho** da empresa (`#010043`).
- Eventos pessoais: categorias com cores escolhidas pelo usuário, para juntar faculdade e EP (referência: Power Planner).

### D-16 — Status EP ✅
- Nova aba **Status EP**, visível para todos, com os dados do antigo painel da Presidência.
- Caixa e saldo ficam visíveis para todos.
- Deve ter opção de visualização em dashboard.
- Metas: só de projetos.

Substitui: D-04 (painel exclusivo da Presidência).

### D-15 — Organização das abas ✅
- A aba **Projetos** vira **Setores**: Marketing, RH, Jurídico, Comercial, Projetos, Financeiro e Presidência.
- **Clientes** passa a ficar dentro de **Comercial**.
- A avaliação de **desempenho** foi adiada (ver D-08).

### D-14 — Perfil do integrante ✅
- O integrante edita os próprios dados (incluindo **nome e CPF**) e a foto.
- O perfil **não mostra o RG**.

### D-13 — Login e senha ✅
- Login por **nome de usuário e senha**.
- **Não** existe "esqueci minha senha".
- O integrante não troca a própria senha: procura o RH ou a Presidência.

### D-12 — Quadro de avisos ✅
- Qualquer integrante pode publicar avisos.
- Avisos de setor podem ser lidos por todos.
- Os eventos fixados aparecem no topo do quadro de avisos.

### D-11 — Agenda ✅
- Qualquer integrante pode criar eventos.
- **Eventos gerais**: todos veem; só quem criou e o presidente editam ou apagam.
- **Eventos pessoais**: só o criador vê.
- Só o **presidente** fixa eventos, no máximo **3**.

### D-10 — Permissões: todos acessam tudo, exceto o RH ✅
- Todos os departamentos acessam todas as áreas, inclusive as permissões que antes eram só da Presidência.
- O **RH** fica separado por guardar dados pessoais. Acessam: **RH e Presidência**.

Substitui: D-02 e D-04.

### D-09 — Plataforma e primeira entrega ✅
- Tudo poderá ser feito no celular e no computador.
- Primeiro sai a **aplicação web**; depois, a versão instalável no celular.
- Foco da primeira entrega: **criação de usuários, RH, agenda e quadro de avisos**. Os setores serão montados aos poucos.
- Será feito um **protótipo** (podendo usar `localStorage`) para o cliente visualizar antes do back-end.

---

## 01/12/2026 — Respostas dos setores

### D-08 — Avaliação de desempenho ⏸️ Adiada em 03/12/2026
- Avaliação mensal: o diretor avalia os assessores, e a Presidência avalia os diretores.
- Visibilidade: Presidência, RH e o próprio integrante.

### D-07 — Arquivos 🔁 Substituída por D-20
O documento de requisitos previa o envio de PDFs, imagens, planilhas e documentos.

### D-06 — Regras por setor ✅
- **Financeiro**: só entradas e saídas, com balanço de caixa mensal. Os dados de 2026 serão migrados. O diretor financeiro insere os dados atuais e o sistema gera as planilhas.
- **Projetos**: datas de início e término; finalização com observação; vínculo com cliente (Comercial) e entrada financeira; um integrante pode estar em vários projetos; entregas ficam vinculadas ao projeto.
- **Comercial**: alerta depois de **3 meses** sem contato com o cliente.
- **Marketing**: sem fluxo de aprovação (só postar); seguidores registrados semanalmente; registro manual.

### D-05 — Jurídico 🔁 Substituída por D-18
Guardar o estatuto e os contratos prontos, com retenção de cerca de 5 anos e acesso da Presidência e do Jurídico.

### D-04 — Painel da Presidência 🔁 Substituída por D-10 e D-16
Painel exclusivo com crescimento financeiro, total em caixa, estimativa de projetos do ano e satisfação dos membros.

### D-03 — Dados do integrante ✅
- Dados guardados: RG, CPF, nome, data de nascimento e número de matrícula da faculdade (usados em contratos, horas complementares e visitas técnicas).
- O **processo seletivo fica fora do sistema**: quem é aprovado recebe uma conta.

### D-02 — Quem aprova entrada e saída ✅ (acesso ao RH ajustado por D-10)
- Presidência e RH aprovam a entrada e a saída de integrantes.
- A administração do sistema passa para o **próximo presidente** a cada troca de gestão.

---

## 24/11/2026 — Documento de requisitos

### D-01 — Levantamento inicial ✅
Versão inicial do Documento de Requisitos, com 25 integrantes, uso em computador e celular, bloqueio de ex-integrantes sem perder o histórico e foco em organização interna.
Arquivo: `docs/requisitos/Documento_Requisitos_EP_Consultoria_Junior.pdf`.

---

## Pendências

Itens que o cliente não respondeu ou que ainda precisam de decisão técnica:

- [ ] **Votações**: elegibilidade, prazo, se o voto pode ser alterado e como o resultado é divulgado.
- [ ] **Retenção de dados**: o que é apagado depois de 3 anos e se o PDF anual continua sendo gerado.
- [ ] **Relatórios em PDF**: se continuam no escopo.
- [ ] **CNPJ de clientes**: no levantamento, só Presidência, Jurídico e Comercial viam esse dado. Confirmar se isso continua depois de D-10.
- [ ] **Notificações**: como serão os avisos no celular.
- [ ] **Hospedagem, backup e orçamento**.
- [ ] **Stack definitiva**: a proposta preliminar é React, NestJS, PostgreSQL e Keycloak.