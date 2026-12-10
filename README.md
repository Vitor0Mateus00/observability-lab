# Observability Lab

Laboratório educacional de observabilidade e automação de infraestrutura. O objetivo é aprender a construir, operar, diagnosticar e evoluir uma stack real, em dupla, entendendo o caminho das métricas desde a coleta até a visualização.

## Objetivos de aprendizagem

- Linux, WSL2, SSH, redes TCP/IP, NAT e encaminhamento de portas.
- Ansible: inventário, grupos, roles, variáveis, templates Jinja2, handlers e idempotência.
- Docker Engine e Compose: imagens, containers, redes, volumes e ciclo de vida.
- OpenTelemetry Collector: receivers, processors, exporters, pipelines e telemetria interna.
- Prometheus: séries temporais, labels, PromQL, remote write e retenção.
- Grafana: datasources, dashboards e variáveis; Alertmanager: roteamento de alertas.
- Git/GitHub: colaboração em branches, revisão e documentação de decisões.

## Arquitetura resumida

```mermaid
flowchart LR
  A[Ansible na controladora] -. SSH .-> N[WSL do Nitro]
  A -. execução local .-> C[Collector local]
  N --> R[Collector remoto]
  C -->|Remote Write local| P[Prometheus]
  R -->|Remote Write via Windows NAT| P
  G[Grafana] -->|PromQL| P
  P -->|Alertas| M[Alertmanager]
  P --- V[(Volume TSDB)]
```

Leia [Arquitetura e decisões](docs/ARCHITECTURE.md) para entender a implementação, os limites e os exercícios.

## Estado do projeto

Backend Docker implantado e acesso pelo Windows restabelecido após migração da controladora para NAT. A role de Collector e o dashboard JSON foram fornecidos durante a construção; o sucesso do deploy dos dois Collectors, a ingestão remota, a importação do dashboard e o push ao GitHub não foram demonstrados por saídas de validação. O documento descreve a configuração construída em conjunto, não uma auditoria do checkout atual.

## Requisitos

Duas máquinas Windows com WSL2 Ubuntu (controladora Ubuntu 24.04), systemd, conectividade IP, SSH com chave para o nó remoto, sudo, Python 3, Ansible e Git na controladora. Docker Engine e Compose são instalados pela role de bootstrap. Ajuste os endereços e usuários ao seu ambiente; não copie chaves privadas de outro usuário.

## Estrutura esperada

```text
observability-lab/
├── ansible.cfg
├── requirements.yml
├── inventory/hosts.yml
├── playbooks/
│   ├── bootstrap.yml
│   ├── deploy-backend.yml
│   └── deploy-collectors.yml
├── roles/
│   ├── docker/
│   ├── observability_backend/
│   └── otel_collector/
├── README.md
└── docs/ARCHITECTURE.md
```

## Executar

Na controladora, dentro do Ubuntu:

```bash
cd ~/observability-lab
ansible-galaxy collection install -r requirements.yml
ansible all -m ping
ansible-playbook playbooks/bootstrap.yml -K
ansible-playbook playbooks/deploy-backend.yml -K
```

Configure o encaminhamento TCP 9090 do Windows para o IP NAT atual do WSL (veja o documento de arquitetura). Valide o acesso remoto antes do deploy dos Collectors:

```bash
ansible agents -m command -a 'curl -fsS --max-time 5 http://192.168.100.8:9090/-/ready'
ansible-playbook playbooks/deploy-collectors.yml --syntax-check
ansible-playbook playbooks/deploy-collectors.yml -K
```

A tag do Collector proposta foi 0.162.0; confirme sua disponibilidade e compatibilidade com os componentes antes de executar. Os endereços acima são os do laboratório original.

## Acessar e validar

| Serviço | Endereço local no Windows |
|---|---|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |

```bash
ansible collectors -b -K -m command -a 'docker ps'
ansible collectors -b -K -m command -a 'docker logs --tail 50 otel-collector'
ansible collectors -m uri -a 'url=http://127.0.0.1:13133/'
```

No Prometheus, execute `count by (host_name) ({__name__=~"system_.*"})`. Espera-se identificar `controller` e `node01` quando ambos estiverem exportando. O health check sozinho não comprova ingestão. Importe o JSON do dashboard pelo Grafana, usando o datasource UID `prometheus`, se o arquivo estiver disponível no checkout.

## Pausar e retomar

No PowerShell de cada máquina, `wsl --shutdown` encerra o ambiente sem remover arquivos ou volumes. Para uma parada mais controlada, pare os containers antes. Ao retomar com `wsl`, verifique Docker, SSH, containers e o IP NAT; reaplique os playbooks se necessário. Não use `wsl --unregister` nem `docker compose down -v` para pausar.

## Colaboração

Crie branches `feature/<tema>`, faça commits pequenos e abra pull requests. Antes de publicar, revise `git diff --cached`; não versione senhas, tokens, chaves privadas ou volumes. Recomenda-se separar inventário real de exemplo, mas essa alteração ainda não foi implementada na documentação original. Não compartilhe a chave SSH pessoal.

## Próximos módulos (não implementados/confirmados)

Provisionamento automático de dashboards, métricas internas do Collector, métricas Docker, alertas de infraestrutura, filas persistentes, automação do port forwarding, monitoramento Windows, Loki, Tempo e OpAMP.
