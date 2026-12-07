# Urna Eletrônica
 
Sistema de votação para eleições escolares de chapas, inspirado na urna eletrônica brasileira. O mesário libera a urna para cada aluno pelo painel administrativo, o aluno vota em uma tela separada e o sistema garante **um voto por aluno** mantendo o **voto secreto**.
 
## Funcionalidades
 
- **Login** do administrador com senha criptografada (bcrypt) e sessão por token (JWT).
- **Painel administrativo** (`/admin`):
  - Cadastro, edição e exclusão de **chapas**, com nome, número do voto, foto e integrantes (nome, cargo e foto).
  - Cadastro de **alunos**, um a um ou importando uma lista.
  - **Liberação da urna**: o mesário escolhe a turma e o aluno, e a urna é desbloqueada.
  - **Resultados** com votos por chapa, brancos, nulos e comparecimento.
- **Urna** (`/urna`), em página separada e bloqueada até ser liberada:
  - Teclado numérico, botões BRANCO, CORRIGE e CONFIRMA, e sons de confirmação.
  - Mostra foto, nome e integrantes da chapa ao digitar o número.
  - Mostra "NÚMERO ERRADO / VOTO NULO" quando o número não existe.
  - Bloqueia sozinha depois do voto ou quando o tempo da liberação acaba.
 
## Tecnologias
 
HTML, CSS e JavaScript no frontend. Node.js (Express) no backend, com MySQL como banco de dados.
 
## Estrutura
 
```
├── database/
│   ├── schema.sql              cria o banco e as tabelas
│   └── migracao-sem-ra.sql     atualiza bancos criados na versão antiga (com RA)
├── src/
│   ├── server.js               servidor e todas as rotas da API
│   └── criar-admin.js          cria o usuário administrador
├── public/
│   ├── admin/                  painel administrativo  → /admin
│   └── urna/                   urna de votação        → /urna
├── uploads/                    fotos enviadas (criada automaticamente)
├── .env                        configurações (não vai para o Git)
└── package.json
```
 
## Pré-requisitos
 
- [Node.js](https://nodejs.org/) 18 ou superior
- MySQL 8 (ou MariaDB compatível)
 
## Instalação
 
```bash
# 1. Baixar o projeto e instalar as dependências
git clone https://github.com/lopes7890/urna-eletronica-geni-cunha.git
cd urna-eletronica-geni-cunha
npm install
 
# 2. Criar o banco e as tabelas
mysql -u root -p < database/schema.sql
 
# 3. Configurar o ambiente: crie um arquivo .env (veja a tabela abaixo)
 
# 4. Criar o administrador (senha com 8+ caracteres)
npm run criar-admin -- admin SuaSenhaAqui
 
# 5. Iniciar
npm start
```
 
Depois de iniciar, acesse:
 
| Página | Endereço |
| --- | --- |
| Painel administrativo | http://localhost:3000/admin/ |
| Urna | http://localhost:3000/urna/ |
 
### Variáveis do `.env`
 
| Variável | Descrição | Exemplo |
| --- | --- | --- |
| `PORT` | Porta do servidor | `3000` |
| `DB_HOST` / `DB_PORT` | Endereço e porta do MySQL | `localhost` / `3306` |
| `DB_USER` / `DB_PASSWORD` | Usuário e senha do MySQL | `root` / `sua_senha` |
| `DB_NAME` | Nome do banco | `urna_eletronica` |
| `JWT_SECRET` | Segredo do login. Use um valor longo e aleatório (`openssl rand -hex 32`) | |
| `LIBERACAO_SEGUNDOS` | Tempo que a urna fica liberada esperando o voto | `180` |
| `DIGITOS` | Quantidade de dígitos do número de voto | `2` |
| `CORS_ORIGINS` | Origens permitidas, separadas por vírgula, se a urna ficar em outro endereço | `http://192.168.0.20:8080` |
| `SERVIR_PAINEL` / `SERVIR_URNA` | Use `false` para este servidor não servir a página correspondente | `true` |
 
## Como usar
 
1. **Cadastre as chapas** na aba *Chapas*: nome, número, foto e integrantes.
2. **Cadastre os alunos** na aba *Alunos*. Para importar vários de uma vez, cole uma linha por aluno no formato `Nome;Turma`:
```
Maria Souza;3A
João Lima;3A
Ana Paz;2B
```
   Alunos repetidos (mesmo nome na mesma turma) são ignorados, então é seguro importar a lista de novo.
3. **Abra a urna** em `/urna/`. Na primeira vez, digite a chave da urna (veja a seção abaixo). Ela fica salva no navegador e a urna aparece bloqueada.
4. **Libere o voto** na aba *Liberar urna*: escolha a turma, o aluno e a urna, e clique em *Liberar votação*.
5. **O aluno vota** na urna. Ao confirmar, a urna mostra "FIM" e volta a ficar bloqueada.
6. O aluno **sai da lista** de pendentes automaticamente, e ninguém consegue liberar o mesmo aluno duas vezes.
7. Acompanhe os números na aba *Resultados*.
 
## Chaves das urnas
 
Cada urna se identifica na API por uma chave, guardada na tabela `urnas`. O `schema.sql` cria duas urnas de exemplo:
 
| Urna | Chave |
| --- | --- |
| Urna 1 | `geni-urna-01` |
| Urna 2 | `geni-urna-02` |
 
> **Antes de usar em uma eleição real, troque essas chaves** (`UPDATE urnas SET chave = '...' WHERE id = 1;`). Quem conhece a chave consegue consultar a urna e registrar voto enquanto houver uma liberação ativa.
 
## Urna em outro computador
 
A urna pode rodar em outra máquina, só com o navegador:
 
1. Em `public/urna/js/script.js`, aponte `API_URL` para o servidor (por exemplo, `http://192.168.0.10:3000`).
2. No `.env` do servidor, coloque o endereço de onde a página da urna é aberta em `CORS_ORIGINS`.
 
## Voto secreto
 
A tabela `votos` guarda apenas a chapa (ou branco/nulo) e a urna. Ela **não tem aluno nem horário**. O sistema só registra *que* o aluno votou (`alunos.votou`), nunca *em quem*. O voto, a marca de "já votou" e o encerramento da liberação acontecem na mesma transação do banco, então não é possível votar duas vezes nem registrar um voto sem marcar o aluno.
 
## Banco de dados
 
| Tabela | Conteúdo |
| --- | --- |
| `usuarios` | administradores do painel |
| `alunos` | nome, turma e se já votou (nome + turma é único) |
| `chapas` e `integrantes` | chapas, integrantes e fotos |
| `urnas` | terminais de votação e suas chaves |
| `liberacoes` | cada liberação feita pelo mesário (liberada, concluída, cancelada ou expirada) |
| `votos` | os votos, sem identificação do eleitor |
 
**Já tem um banco criado com a versão antiga (com RA)?** Rode `database/migracao-sem-ra.sql` uma vez, em vez de recriar o banco.
 
## API
 
Rotas do painel exigem o cabeçalho `Authorization: Bearer <token>`. Rotas da urna exigem `x-urna-key: <chave>`.
 
| Método | Rota | Função |
| --- | --- | --- |
| POST | `/api/auth/login` | login do administrador |
| GET / POST | `/api/chapas` | listar / criar chapa (`multipart/form-data`) |
| PUT / DELETE | `/api/chapas/:id` | editar / excluir chapa |
| GET | `/api/alunos?busca=` | listar alunos, buscando por nome ou turma |
| POST | `/api/alunos` | cadastrar `{nome, turma}` ou vários `{alunos: [...]}` |
| DELETE | `/api/alunos/:id` | excluir aluno que ainda não votou |
| GET | `/api/turmas` | turmas que ainda têm aluno sem votar |
| GET | `/api/alunos/nao-votaram/:turma` | alunos pendentes da turma |
| GET | `/api/urnas` | urnas e liberações ativas |
| POST | `/api/liberacoes` | liberar a urna `{aluno_id, urna_id}` |
| DELETE | `/api/liberacoes/:id` | cancelar uma liberação |
| GET | `/api/resultados` | apuração |
| GET | `/api/urna/status` | a urna consulta se está liberada |
| POST | `/api/urna/votar` | a urna registra o voto |
 
## Problemas comuns
 
- **"Chave da urna inválida"**: a chave digitada não existe em `urnas` (ou a urna está inativa). Para digitar de novo, limpe os dados do site no navegador da urna.
- **Painel pede login toda hora**: o token expira em 8 horas, ou o `JWT_SECRET` mudou com o servidor em execução.
- **Fotos não aparecem**: confirme que a pasta `uploads/` existe e que o servidor tem permissão de escrita nela. Cada imagem pode ter até 3 MB (JPG, PNG ou WEBP).
- **Erro ao conectar no MySQL**: confira `DB_HOST`, `DB_USER`, `DB_PASSWORD` e se o `schema.sql` foi executado.
- **Aluno não aparece na lista da urna**: ele já votou, ou não foi cadastrado na turma escolhida.
