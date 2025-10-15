# Lab Docker Compose – Zabbix + Grafana + PostgreSQL

Ambiente **containerizado** de monitoramento usando **Docker Compose**, com:
- PostgreSQL
- Zabbix Server
- Zabbix Web (Nginx + PHP)
- Zabbix Agent
- Grafana (com plugin Zabbix)

## Objetivos
- Subir uma stack completa de monitoramento com um único comando.
- Facilitar testes locais e PoCs.

## Pré‑requisitos
- Docker e Docker Compose instalados.
- Porta 8080 (Zabbix Web) e 3000 (Grafana) livres.

## Como executar
```bash
# 1) Clone o repo e entre na pasta
git clone https://github.com/samuelbarbelli/lab-docker-compose-monitoring.git
cd lab-docker-compose-monitoring

# 2) Ajuste variáveis (opcional)
cp .env .env.local  # (se quiser alterar usuário/senha)
# edite .env.local e depois exporte (ou renomeie para .env)

# 3) Suba os containers
docker compose up -d

# 4) Verifique o status
docker compose ps
```

## Endpoints
- Zabbix Web: http://localhost:8080  (configure `Server: zabbix-server` se solicitado)
- Grafana: http://localhost:3000 (login padrão: `admin` / `admin`)

## Integração Grafana ↔ Zabbix
No Grafana, habilite o plugin **Zabbix** e crie um datasource apontando para a URL do frontend ou API do Zabbix.

## Estrutura
```
.
├── docker-compose.yml
├── .env
└── README.md
```

## Parar/remover
```bash
docker compose down
# para limpar volumes também:
docker compose down -v
```

## Notas
- O fuso horário padrão é `America/Manaus`. Ajuste no `.env` se necessário.
- Para ambientes Linux sem systemd, o Docker Compose funciona normalmente.
- Para uso em servidor remoto, exponha as portas conforme necessidade (firewall).

## Autor
Samuel Barbelli – https://linkedin.com/in/samuelbarbelli