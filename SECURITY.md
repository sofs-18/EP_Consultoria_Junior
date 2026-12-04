# Política de segurança

Este sistema guarda **dados pessoais reais** dos integrantes da EP Consultoria Júnior (nome, CPF, RG, data de nascimento e número de matrícula). Por isso, segurança e privacidade são prioridade, seguindo a **LGPD** (Lei nº 13.709/2018).

## Como relatar uma falha

Encontrou uma vulnerabilidade, um vazamento de dados ou uma senha/chave exposta no repositório?

1. **Não abra uma issue pública** e não comente o problema em lugares abertos.
2. Envie um e-mail para **[preencher: e-mail da responsável pelo projeto]** com:
   - o que você encontrou;
   - onde está (arquivo, tela ou funcionalidade);
   - como reproduzir, se souber;
   - o possível impacto (que dados ficam expostos e para quem).
3. Você recebe uma resposta em até **7 dias**.

Se o problema envolver **dados pessoais vazados**, avise também a **Presidência da EP Consultoria Júnior**, que é a responsável pelos dados.

## O que fazer se um segredo for parar no GitHub

Se uma senha, chave ou arquivo `.env` for enviado por engano:

1. **Troque a senha ou a chave imediatamente.** Apagar o arquivo não basta, porque ele continua no histórico do Git.
2. Remova o arquivo do repositório e confira se ele está no `.gitignore`.
3. Avise a responsável pelo projeto.

## Regras para quem desenvolve

- Nunca use **dados reais** em testes, no protótipo ou em exemplos. Use dados fictícios.
- Nunca suba `.env`, senhas, chaves, backups do banco ou planilhas com dados da EP.
- Senhas são sempre guardadas com hash (por exemplo, bcrypt ou argon2), nunca em texto puro.
- Os dados pessoais (área do RH) só podem ser vistos pelo RH, pela Presidência e pelo próprio integrante.
- Ex-integrantes perdem o acesso assim que o vínculo é encerrado.
- Toda comunicação com o sistema em produção deve usar HTTPS.

## Versões com suporte

O projeto está em fase de protótipo. Só a versão mais recente da branch `main` recebe correções.