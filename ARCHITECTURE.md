# Arquitetura do Observability Lab

Documento educacional | Baseline construída em dezembro de 2026

## 1. Contexto e escopo

O laboratório ensina a operar uma plataforma de observabilidade distribuída, sem exigir Kubernetes, cloud ou serviços pagos. O foco inicial é métricas de infraestrutura Linux, automação declarativa e diagnóstico de rede. A plataforma tem dois nós físicos, cada um com Ubuntu WSL2. Não é uma arquitetura de produção nem uma solução de alta disponibilidade.

**Evidência e limites:** esta documentação foi reconstruída das configurações e testes da conversa. O backend foi implantado, os três containers apareceram em execução, Prometheus retornou Ready e Grafana/Alertmanager responderam dentro do WSL. O usuário confirmou que o acesso funcionou após a mudança para NAT. Não houve inspeção do repositório local nem confirmação individual de todos os serviços pelo Windows, do deploy dos Collectors, da ingestão remota ou da importação do dashboard. As configurações abaixo são as prescritas, não uma garantia de que o checkout é idêntico.

## 2. Topologia física e lógica

| Nó | Função | IP Windows/LAN | Rede WSL |
|---|---|---|---|
| controller (Ryzen 7 9800X3D) | Ansible local, backend, Collector | 192.168.100.8 | NAT após troubleshooting; IP interno dinâmico |
| node01 (Acer Nitro 5) | Nó remoto, Collector | 192.168.100.16 | Mirrored, conforme configuração anterior; não revalidado |

Ambos estavam na mesma rede Wi-Fi. O usuário Linux utilizado no inventário remoto é `nishhirye`. O inventário deve ser adaptado por cada colaborador.

```mermaid
flowchart TB
  subgraph PC1[Controladora Windows 11 - 192.168.100.8]
    B[Navegador]
    F[Portproxy TCP 9090 - configuração a validar]
    subgraph W1[Ubuntu WSL2 NAT]
      A[Ansible]
      C[Collector host network]
      subgraph D[Docker bridge observability]
        P[Prometheus 9090]
        G[Grafana 3000]
        M[Alertmanager 9093]
      end
      C -->|localhost:9090/api/v1/write| P
      G -->|prometheus:9090| P
      P -->|alertmanager:9093| M
      P --- PV[(prometheus_data)]
      G --- GV[(grafana_data)]
      M --- MV[(alertmanager_data)]
    end
    B -->|localhost forwarding| G
    B -->|localhost forwarding| P
    F -->|IP NAT do WSL| P
  end
  subgraph PC2[Nitro 5 - 192.168.100.16]
    subgraph W2[Ubuntu WSL2]
      S[SSH]
      R[Collector host network]
    end
  end
  A -. SSH .-> S
  R -->|Remote Write TCP 9090| F
```

Setas do Collector representam o fluxo planejado/configurado, ainda sem prova de ingestão ponta a ponta. A porta 9093 foi publicada apenas no loopback do WSL.

## 3. Componentes e responsabilidades

| Componente | Configuração definida | Responsabilidade |
|---|---|---|
| Ansible | execução local + SSH | distribuir configuração e controlar estado |
| Docker Engine | repositório APT oficial, systemd | executar containers |
| Compose v2 | projetos backend e collector separados | declarar serviços e volumes |
| Prometheus | prom/prometheus:v3.5.0 | armazenar e consultar métricas |
| Grafana | grafana/grafana:12.1.0 | visualizar dados via PromQL |
| Alertmanager | prom/alertmanager:v0.28.1 | agrupar e encaminhar alertas |
| Collector Contrib | otel/opentelemetry-collector-contrib:0.162.0 (tag não verificada) | coletar, processar e exportar métricas |

### 3.1 Plano de gerenciamento

O inventário agrupa `controller` em `controllers`, `node01` em `agents` e ambos em `collectors`. A controladora usa `ansible_connection: local`; o agente usa SSH. O Ansible não exige agente permanente nos nós; precisa de acesso, Python e privilégios apropriados. O `ansible.cfg` aponta para `inventory/hosts.yml`, `roles/`, mantém host key checking ativo e habilita pipelining. `become: true` permite instalar pacotes e escrever em `/opt`.

```mermaid
flowchart LR
  I[Inventário e variáveis] --> A[Ansible]
  R[Roles e templates Jinja2] --> A
  A -->|bootstrap| D[Docker Engine e Compose]
  A -->|deploy-backend: controllers| B[/opt/observability/backend]
  A -->|deploy-collectors: collectors| C[/opt/observability/collector]
```

A role `docker` instala dependências, chave do repositório, pacotes Docker e habilita o serviço. A role `observability_backend` cria diretórios, renderiza Compose, Prometheus, regras, Alertmanager e datasource Grafana, e aplica Compose via `community.docker.docker_compose_v2`. A role `otel_collector` renderiza configuração e Compose, inicia o serviço, executa handler quando a configuração muda e valida HTTP 200 no health check. Idempotência é um objetivo: testar duas execuções consecutivas é necessário; comandos de restart podem gerar mudanças deliberadas.

### 3.2 Plano de dados: pipeline de métricas

```mermaid
flowchart LR
  H[hostmetrics 15s] --> L[memory_limiter]
  O[OTLP local] --> L
  L --> R[resourcedetection system]
  R --> A[resource: host.name e ambiente]
  A --> B[batch]
  B --> E[prometheusremotewrite]
  E --> P[(Prometheus TSDB)]
```

- Receivers: `hostmetrics` com CPU, memória, disco, filesystem, rede, load, paging, processes e system; `otlp` gRPC/HTTP para aplicações locais. O intervalo de hostmetrics é 15 s.
- Processors: memory limiter (256 MiB, spike 64 MiB, verificação 1 s), resourcedetection (system, hostname OS), resource (host.name = inventory_hostname; deployment.environment.name = lab), batch (5 s, 1024 pontos como gatilho de envio).
- Exporter: `prometheusremotewrite` para `/api/v1/write`, com conversão de resource attributes em labels habilitada. A controladora usa `127.0.0.1:9090`, o agente usa `192.168.100.8:9090`.
- Extension: `health_check` na porta 13133. Não é um receiver de métricas nem prova de entrega.
- Container Collector: `network_mode: host`, `pid: host`, bind mount `/` em `/hostfs:ro`, configuração read-only, limite 384 MiB, `no-new-privileges`, restart unless-stopped. O root_path aponta para `/hostfs`. A coleta representa o Linux WSL, não todo o Windows. Permissões e visibilidade de métricas precisam ser verificadas na execução real.

## 4. Backend, persistência e interfaces

Prometheus usa scrape/evaluation interval de 15 s, coleta a si próprio e o Alertmanager, lê regras de `/etc/prometheus/rules/*.yml` e habilita `--web.enable-remote-write-receiver`. Retenção configurada: 30 dias ou 20 GB, sujeita ao limite que for atingido primeiro e ao comportamento da TSDB. Grafana usa datasource provisionado UID `prometheus`, URL `http://prometheus:9090`, default e não editável. Alertmanager recebe alertas em `alertmanager:9093`; receiver default sem integração externa. Regra inicial `TargetDown`: `up == 0` por 1 minuto; não detecta ausência de um Collector push por si só.

| Volume nomeado | Destino | Conteúdo |
|---|---|---|
| prometheus_data | /prometheus | TSDB |
| grafana_data | /var/lib/grafana | banco e estado Grafana |
| alertmanager_data | /alertmanager | estado do Alertmanager |

Os volumes são independentes do ciclo de vida normal dos containers. Configurações são bind mounts a partir de `/opt/observability/backend`; a fonte de verdade pretendida é o projeto Ansible. Não há backup automático nem armazenamento redundante.

| Porta TCP | Uso | Escuta definida |
|---|---|---|
| 22 | SSH do Ansible | nó remoto, conforme sshd |
| 9090 | Prometheus HTTP/remote write | Docker 0.0.0.0; encaminhamento LAN necessário no NAT |
| 3000 | Grafana | Docker 0.0.0.0 |
| 9093 | Alertmanager | Docker 127.0.0.1 |
| 4317 / 4318 | OTLP gRPC / HTTP | Collector 127.0.0.1 |
| 13133 | health check | Collector 0.0.0.0 |
| 8888 | telemetria interna usual do Collector | verificar configuração/versão; não provisionada como scrape central |

## 5. Decisões arquiteturais (ADR)

| ADR | Decisão e motivo | Alternativa / custo |
|---|---|---|
| 01 | WSL2: Linux acessível sem reinstalar Windows | VM dedicada ou Linux nativo; WSL tem limites de rede e visibilidade do host |
| 02 | Ansible: automação declarativa, SSH, roles reutilizáveis | scripts shell são simples, mas exigem mais controle de estado; Kubernetes seria complexidade prematura |
| 03 | Docker Compose: serviços reproduzíveis e isolados | binários/systemd ou orquestrador; Compose não oferece HA multi-host |
| 04 | Collector por nó: coleta próxima da origem e configuração comum | agente central não enxerga métricas locais da mesma maneira; mais instâncias para operar |
| 05 | Contrib: inclui hostmetrics e exporter remote write | distribuição customizada reduz superfície, mas exige build e manutenção |
| 06 | Prometheus central com remote write: um ponto de consulta, agentes enviam dados | scrape dos agentes também seria válido; push exige tratamento de falhas e detecção de ausência |
| 07 | Bridge no backend: DNS interno e isolamento | host networking simplifica conectividade, mas reduz isolamento |
| 08 | Host network no Collector: acesso local e métricas de rede do WSL | bridge com rede compartilhada; host mode aumenta exposição e risco de conflito de portas |
| 09 | NAT na controladora: acesso Windows voltou a funcionar | Mirrored seria mais direto para LAN, mas falhou nos testes; NAT exige portproxy dinâmico |
| 10 | Volumes nomeados e retenção limitada: persistência com custo controlado | armazenamento externo ou HA; maior complexidade |
| 11 | Grafana separado: visualização independente da coleta | UI do Prometheus é útil para diagnóstico, menos adequada para dashboards |
| 12 | Git privado: colaboração e histórico | não substitui backup de dados nem gestão de segredos |

## 6. Incidente real de rede e lições

Inicialmente o WSL da controladora usava mirrored. Docker mostrava portas 9090 e 3000 em 0.0.0.0, e Prometheus respondia em 127.0.0.1 dentro do Ubuntu. Pelo IP LAN, curl conectava e recebia reset. Um servidor Python na porta 8080 respondia dentro do WSL pelo localhost e IP LAN, mas não pelo Windows. Não havia proxy de ambiente; hostAddressLoopback estava habilitado e LoopbackEnabled era True. Desabilitar temporariamente o firewall Hyper-V não resolveu; ele foi reativado. Um teste com Nginx host networking também não resolveu segundo o relato, sem saída detalhada. A mudança para NAT com localhostForwarding=true restabeleceu o acesso segundo o usuário. A causa raiz específica não foi demonstrada; não atribuir a falha definitivamente ao Docker ou a uma regressão do WSL.

Configuração atual prescrita da controladora (`%USERPROFILE%\.wslconfig`):

```ini
[wsl2]
networkingMode=nat
localhostForwarding=true
dnsTunneling=true
firewall=true
```

Para permitir remote write a partir do Nitro, no PowerShell administrativo (ajuste IPs):

```powershell
$wslIP = ((wsl -d Ubuntu-24.04 hostname -I).Trim() -split '\s+')[0]
$wslIP
netsh interface portproxy add v4tov4 listenport=9090 listenaddress=192.168.100.8 connectport=9090 connectaddress=$wslIP
New-NetFirewallRule -DisplayName 'Prometheus Remote Write' -Direction Inbound -Protocol TCP -LocalPort 9090 -RemoteAddress 192.168.100.16 -Action Allow
netsh interface portproxy show all
```

Confirme que `$wslIP` corresponde ao endereço da interface NAT (não a uma bridge Docker). Revise regras anteriores mais amplas: uma regra restrita não revoga outra regra permissiva. Portproxy precisa ser atualizado se o IP interno mudar; automação ainda pendente. Não exponha remote write sem autenticação à internet. Valide a partir do agente com Ansible, não apenas da própria controladora.

## 7. Perguntas e respostas para revisão em dupla

| Pergunta | Resposta esperada |
|---|---|
| Observabilidade é só monitoramento? | Não. Monitoramento acompanha sinais conhecidos; observabilidade usa sinais para investigar o estado do sistema. Aqui começamos por métricas. |
| Ansible coleta métricas? | Não neste projeto. Ele implanta e configura os componentes que coletam. |
| O que é idempotência? | Reaplicar o estado desejado sem mudanças desnecessárias. Verifique executando o playbook duas vezes. |
| Inventário, role e playbook são iguais? | Inventário define alvos; role encapsula tarefas/configuração; playbook associa ações aos alvos. |
| Por que Jinja2? | Permite renderizar a mesma configuração com valores diferentes por host. |
| Por que SSH com chave? | Automatiza autenticação sem senha interativa; sudo e proteção das chaves continuam necessários. |
| Imagem, container e volume diferem como? | Imagem é o pacote; container é sua instância; volume preserva dados fora da camada gravável do container. |
| Por que DNS prometheus funciona no Grafana? | Ambos compartilham a rede Compose, que resolve nomes de serviços. |
| Por que localhost no Collector funciona? | Host networking compartilha a rede Linux do WSL; localhost alcança a porta publicada do Prometheus local. |
| O que receiver, processor e exporter fazem? | Recebem/coletam, transformam/controlam e enviam telemetria, respectivamente. |
| Por que memory_limiter antes do batch? | Limita pressão de memória antes de acumular lotes; não elimina toda possibilidade de perda. |
| Batch garante entrega? | Não. Agrupa pontos; resiliência depende de retry, filas e persistência. |
| Por que host.name é sobrescrito? | Para identificar os dois nós de forma estável pelo inventário, mesmo se seus hostnames coincidirem. |
| Qual o risco de converter todos os resources em labels? | Aumentar cardinalidade, custo de armazenamento e consultas; avaliar atributos antes de produção. |
| OTLP e remote write são iguais? | Não. OTLP transporta telemetria OTel; remote write envia séries no formato Prometheus. |
| Por que o Collector não aparece em Targets? | Remote write é push; Targets representa alvos de scrape. |
| Health HTTP 200 comprova métricas no Grafana? | Não. Valide logs, métricas exportadas, TSDB e consulta. |
| Prometheus é banco de logs? | Não; é banco de séries temporais de métricas. |
| Grafana armazena as métricas? | Não nesta stack; consulta Prometheus. Seu volume guarda estado da aplicação. |
| Quem avalia e quem envia alertas? | Prometheus avalia regras; Alertmanager agrupa, deduplica e roteia notificações. |
| TargetDown detecta Collector parado? | Não necessariamente; ele verifica up de scrape. Para push, use ausência/frescor de métricas com inventário esperado. |
| Por que NAT resolveu? | Mudou o caminho de rede e o forwarding; a causa exata da falha mirrored não foi comprovada. |
| Ping falhou: TCP também falhará? | Não. ICMP e TCP têm regras e comportamentos distintos. |
| Por que portproxy precisa de manutenção? | O IP interno NAT pode mudar após shutdown. |
| Parar WSL apaga volumes? | Não. Desligar encerra processos; unregister e remoção de volumes são operações destrutivas. |
| O que o Git não guarda? | Dados TSDB, volumes, imagens, chaves e segredos; precisa de backup separado. |
| Isso monitora GPU e temperatura do Windows? | Não. Hostmetrics observa o ambiente Linux WSL; Windows exige instrumentação própria. |
| O que acontece se a controladora cair? | Consulta e ingestão central ficam indisponíveis; não há HA e entrega posterior não está garantida. |

## 8. Roteiro prático de ensino e critérios de aceite

| Módulo | Exercício | Evidência de aprendizagem |
|---|---|---|
| Linux e rede | identificar IPs, portas, testar curl local e remoto | explicar diferença entre bind, firewall e NAT |
| Ansible | alterar intervalo em defaults e reaplicar | identificar template renderizado e handler |
| Docker | inspecionar containers, redes e volumes | explicar persistência sem remover volumes |
| OTel | habilitar exporter debug temporariamente e removê-lo depois | identificar resource, datapoint, unidade e timestamp |
| Prometheus | consultar séries e agrupar por host_name | distinguir gauge de counter e usar rate em counters |
| Grafana | importar JSON e criar painel próprio | explicar consulta e datasource |
| Alertas | criar regra de teste e verificar Alertmanager | distinguir avaliação, roteamento e notificação externa |
| Git | criar branch, commit e PR revisado pelo colega | reproduzir mudança sem compartilhar credenciais |

Consultas iniciais (nomes e labels devem ser conferidos no Prometheus real):

```promql
count by (__name__) ({__name__=~"system_.*"})
count by (host_name) ({__name__=~"system_.*"})
100 * (1 - avg by (host_name) (rate(system_cpu_time_seconds_total{state="idle"}[5m])))
```

O aceite mínimo do laboratório é: Ansible ping nos dois nós, containers ativos, health HTTP 200, séries recentes de ambos os hosts, dashboard com dados e uma regra de teste observada no Alertmanager. Não considerar essas etapas concluídas sem evidência.

## 9. Limites e evolução

Não há TLS/autenticação para remote write, HA, backup automatizado, provisionamento confirmado de dashboards, notificação externa, filas persistentes ou monitoramento Windows. O bind mount do host e host networking exigem cuidado; limitar portas, privilégios e atributos. Alterar senha padrão do Grafana, se ainda utilizada. Fixar versões e validar tags/configurações antes de reproduzir o lab. O dashboard JSON foi gerado separadamente; sua inclusão no repo e compatibilidade com as séries reais precisam ser verificadas.

Evoluções propostas: (1) fechar validação ponta a ponta; (2) provisionar dashboards e métricas internas do Collector; (3) métricas Docker e alertas de ausência/frescor; (4) resiliência e automação do NAT; (5) Windows; (6) Loki e Tempo; (7) OpAMP. Cada módulo deve ter PR, decisão documentada e teste reproduzível. Nenhuma dessas evoluções deve ser apresentada como já implantada.
