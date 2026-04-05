# 🐳 Docker Compose — Ambiente Multi-Serviços com MongoDB e MySQL

Atividade prática de Docker Compose com múltiplos serviços, network personalizada e persistência de dados com volumes.

**Disciplina:** Engenharia de Software  
**Aluno:** João Victor  

---

## 📋 Sobre o Projeto

Este projeto sobe um ambiente com dois bancos de dados isolados em containers Docker, conectados em uma rede interna personalizada, com persistência de dados garantida por volumes nomeados.

### Serviços

| Serviço | Imagem | Porta | Tipo |
|---|---|---|---|
| MongoDB | `mongo:6.0` | `27017` | NoSQL |
| MySQL | `mysql:8.0` | `3308→3306` | Relacional |

> **Nota:** A porta externa do MySQL foi alterada para `3308` pois a porta padrão `3306` estava em uso pelo MySQL instalado localmente na máquina.

---

## 🗂️ Estrutura do Projeto

```
docker-compose-atividade/
│
├── docker-compose.yml   # Arquivo principal de configuração
├── prints/              # Evidências de execução
└── README.md            # Este arquivo
```

---

## ⚙️ Pré-requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado e rodando
- Terminal (CMD, PowerShell ou Git Bash)

---

## 🚀 Como Executar

### 1. Clone ou baixe o repositório

```bash
git clone <url-do-repositorio>
cd docker-compose-atividade
```

### 2. Suba os containers

```bash
docker compose up -d
```

> O `-d` executa os containers em segundo plano. Na primeira execução, o Docker vai baixar as imagens automaticamente.

### 3. Verifique se está rodando

```bash
docker compose ps
```

Resultado esperado:

```
NAME       IMAGE       STATUS          PORTS
mongo_db   mongo:6.0   Up X minutes    0.0.0.0:27017->27017/tcp
mysql_db   mysql:8.0   Up X minutes    0.0.0.0:3308->3306/tcp
```

---

## 🧪 Testando os Bancos de Dados

### MongoDB

```bash
docker exec -it mongo_db mongosh -u admin -p senha123
```

Dentro do shell do MongoDB:

```javascript
show dbs
use meu_banco_mongo
db.teste.insertOne({ nome: "João", curso: "Engenharia de Software" })
db.teste.find()
exit
```

### MySQL

```bash
docker exec -it mysql_db mysql -u root -p
# Senha: senha123
```

Dentro do shell do MySQL:

```sql
SHOW DATABASES;
USE meu_banco_mysql;

CREATE TABLE alunos (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(100),
  curso VARCHAR(100)
);

INSERT INTO alunos (nome, curso) VALUES ('João', 'Engenharia de Software');
SELECT * FROM alunos;
EXIT;
```

---

## 🌐 Network Personalizada

Os dois containers estão conectados na mesma rede interna `minha_rede`, do tipo `bridge`. Isso permite que eles se comuniquem entre si pelo nome do serviço.

```bash
# Ver a network criada
docker network ls

# Ver detalhes e containers conectados
docker network inspect docker-compose-atividade_minha_rede
```

Os containers recebem IPs fixos dentro da subnet `172.21.0.0/16`:

| Container | IP |
|---|---|
| `mongo_db` | `172.21.0.2` |
| `mysql_db` | `172.21.0.3` |

---

## 💾 Persistência de Dados (Volumes)

Os dados são armazenados em volumes nomeados fora dos containers. Isso garante que, mesmo que os containers sejam removidos, os dados continuam salvos.

```bash
docker volume ls
```

| Volume | Serviço |
|---|---|
| `docker-compose-atividade_mongo_data` | MongoDB |
| `docker-compose-atividade_mysql_data` | MySQL |

---

## 🛑 Comandos Úteis

```bash
# Parar os containers sem apagar dados
docker compose stop

# Iniciar novamente
docker compose start

# Ver logs dos containers
docker compose logs

# Parar e remover containers (volumes ficam)
docker compose down

# Parar, remover containers E volumes (apaga todos os dados)
docker compose down -v
```

---

## ✅ Checklist de Requisitos

- [x] Arquivo `docker-compose.yml` criado
- [x] Container MongoDB rodando
- [x] Container MySQL rodando
- [x] Network personalizada `minha_rede` criada
- [x] Volume `mongo_data` para persistência do MongoDB
- [x] Volume `mysql_data` para persistência do MySQL
- [x] Acesso e testes realizados no MongoDB
- [x] Acesso e testes realizados no MySQL