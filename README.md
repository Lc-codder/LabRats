# LabRats — Marco 2

Persistência poliglota para um app de check-in em academias parceiras, com streak, ranking semanal, painel de analytics para o dono e grupos de disputa entre alunos.

Projeto da disciplina **Bancos de Dados NoSQL — Persistência e Distribuição de Big Data** (Entrega 2).
Autor: Lucas Daniel Silva Guimarães.

## Ideia do projeto

Cada tipo de dado vai para a base cujo funcionamento combina com ele:

| Banco | Papel | O que guarda |
|---|---|---|
| **Redis** | O que acontece agora | Sessão de check-in (Hash + TTL), streak (Hash), ranking semanal (Sorted Set), ocupação (Sorted Set), fila de falhas (List) |
| **Cassandra** | O que aconteceu (fonte da verdade) | Histórico de check-ins por academia/dia, por aluno e contador por hora |
| **MongoDB** | O que cada grupo quer medir | Grupos de disputa, métricas flexíveis, membros, medidas, cadastro de alunos e academias |

**Regra de ouro:** o Cassandra é a fonte da verdade do histórico; o Redis guarda estado derivado e pode ser reconstruído a partir dele; o MongoDB guarda o que muda de formato.

## Como o check-in funciona

1. A API valida o aluno e a academia.
2. Um script Lua atômico no Redis confere a idempotência (toque duplo), cria a sessão, atualiza o streak, soma no ranking e marca a presença.
3. A API responde ao aluno.
4. Em segundo plano, grava no Cassandra (2 tabelas + contador por hora), com 3 tentativas. Se falhar, o evento vai para uma fila no Redis e pode ser reprocessado.

Por isso o check-in continua funcionando mesmo com o Cassandra fora do ar (AP / BASE).

## Estrutura

```
docker-compose.yml          Redis (master + réplica), Cassandra, MongoDB e a API
api/app/main.py             Endpoints (FastAPI)
api/app/service.py          Orquestração: check-in, fila de falhas, reconstrução
api/app/redis_store.py      Chaves e operações do Redis
api/app/lua/checkin.lua     Idempotência + sessão + streak + ranking + presença (atômico)
api/app/lua/checkout.lua    Encerra a sessão e remove a presença (atômico)
api/app/cassandra_store.py  Gravações e consultas do histórico
api/app/schema.cql          Tabelas do Cassandra (modelagem por consulta)
api/app/mongo_store.py      Grupos, medidas e placar (aggregation pipeline)
api/app/seed.py             Dados de demonstração
api/app/static/index.html   Front da demonstração
scripts/smoke_test.py       Teste de ponta a ponta
tests/test_lua.sh           Testes das regras do Redis (sem Docker)
docs/                       Documentação final, slides, roteiro e guia de estudo
```

## Como rodar

Requisitos: Docker e Docker Compose, cerca de 3 GB de RAM livres.

```bash
docker compose up --build -d
```

O Cassandra leva cerca de 1 minuto para ficar pronto. Confira:

```bash
curl http://localhost:8000/health
```

No PowerShell:

```powershell
Invoke-RestMethod http://localhost:8000/health
```

Quando `redis`, `cassandra` e `mongodb` aparecerem como `ok`, abra **http://localhost:8000** (front) ou **http://localhost:8000/docs** (Swagger). Na aba **Demo / admin**, clique em **Popular dados**.

Para parar:

```bash
docker compose down        # mantém os dados
docker compose down -v     # apaga tudo
```

Se você alterar algum arquivo da API ou do front, reconstrua a imagem:

```bash
docker compose up --build -d api
```

## Testes

Teste de ponta a ponta (com o sistema no ar):

```bash
python3 scripts/smoke_test.py      # no Windows: python scripts/smoke_test.py
```

Regras do Redis (streak, ranking, idempotência, ocupação, checkout, TTL), sem Docker, com `redis-server` e `redis-cli` instalados:

```bash
bash tests/test_lua.sh
```

## Roteiro rápido de demonstração

1. **Check-in:** aba *Check-in*, aluno **Elisa (#5)**: streak de 14 para 15.
2. **Toque duplo:** clique de novo e veja "já ativo" (idempotência).
3. **Painel da academia:** ocupação agora, ranking semanal e horários de pico.
4. **Grupos de disputa:** placar com 3 métricas; crie um grupo com métricas novas.
5. **Resiliência:** `docker compose stop cassandra`, faça um check-in (continua funcionando), depois `docker compose start cassandra` e `POST /admin/reprocessar-fila`.
6. **Redis é derivado:** `docker compose exec redis redis-cli flushall`, depois **Reconstruir** na aba *Demo / admin*.

## Endpoints principais

| Método | Rota | Função |
|---|---|---|
| POST | `/checkin` | Check-in do aluno |
| POST | `/checkout/{aluno}` | Encerra a sessão |
| GET | `/alunos/{id}/streak` | Streak atual e melhor |
| GET | `/alunos/{id}/historico` | Histórico do aluno |
| GET | `/academias/{id}/ranking` | Ranking semanal |
| GET | `/academias/{id}/painel` | Ocupação, picos por hora e check-ins recentes |
| POST | `/grupos` | Cria grupo com métricas próprias |
| POST | `/grupos/{id}/membros` | Entra no grupo |
| POST | `/grupos/{id}/registros` | Registra medidas |
| GET | `/grupos/{id}/placar` | Placar por métrica |
| GET | `/health` | Estado das três bases e da fila de falhas |
| POST | `/admin/seed` | Dados de demonstração |
| POST | `/admin/reconstruir/{academia}` | Refaz streak e ranking a partir do Cassandra |
| POST | `/admin/reprocessar-fila` | Grava no Cassandra os eventos da fila |

## Decisões e limitações

- **CAP:** Redis e Cassandra priorizam disponibilidade (AP); MongoDB prioriza consistência (CP), porque medidas de uma disputa não podem divergir.
- **Replicação:** Redis com master e réplica; Cassandra sem mestre (peer-to-peer); MongoDB com replica set em produção.
- **Particionamento:** o Cassandra distribui por hash da chave `(academia_id, dia)`.
- **Neo4j (grafos)** foi avaliado e descartado: não há consulta de múltiplos saltos no escopo.
- **Limitações:** o Redis está no caminho quente do check-in (em produção, Sentinel ou Cluster); o contador por hora do Cassandra não é idempotente; o MongoDB roda em nó único no Docker (replica set e sharding estão descritos na documentação, mas não montados); não há autenticação nem pagamentos.

Mais detalhes na documentação final em `docs/`.

## Problemas comuns

- **API reiniciando no começo:** normal, ela espera o Cassandra. Veja `docker compose logs -f api`.
- **Pouca memória:** o Cassandra está limitado a 512 MB de heap no `docker-compose.yml`.
- **Porta 8000 ocupada:** troque `"8000:8000"` no `docker-compose.yml`.
- **Campos de aluno e academia vazios no front:** clique em **Popular dados** na aba *Demo / admin*.
