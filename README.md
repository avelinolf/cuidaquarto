# CuidaQuarto

Monitoramento inteligente do quarto de **idosos ou crianças** com Home Assistant, MQTT, WhatsApp e um agente LLM com ferramentas e camada de segurança.

Projeto da Unidade III — Tecnologia da Informação para Internet das Coisas.

O cuidador acompanha temperatura e umidade e controla ventilador, luz noturna e umidificador pelo WhatsApp, em linguagem natural ("tá quente aí?", "liga o ventilador por 10 minutos"). Os alertas críticos não dependem de IA.

## Arquitetura

```
Sensor virtual --MQTT--> Mosquitto <--> Home Assistant (dashboard, histórico, alertas fixos)
                            ^
                            |  bot/entrada, bot/saida
WhatsApp <--> Bot (Node.js, whatsapp-web.js) <--MQTT--> Agente LLM (Python + ferramentas)
                                                              |
                                                       API do modelo (nuvem)
```

| Pasta | Conteúdo |
|-------|----------|
| `docker-compose.yml` | Mosquitto e Home Assistant |
| `mosquitto/config/` | Configuração do broker |
| `homeassistant/` | `configuration.yaml` (entidades MQTT), `automations.yaml` (alertas fixos), `dashboard.yaml` (painel) |
| `sensor/` | `simulador.py` (sensor virtual com cenários) e `atuadores.py` (dispositivos virtuais) |
| `bot/` | Ponte WhatsApp ↔ MQTT, sem lógica de decisão (exceto comandos diretos) |
| `agente/` | Agente LLM: ferramentas, segurança, resumo diário |

### Tópicos MQTT

| Tópico | Sentido | Conteúdo |
|--------|---------|----------|
| `cuidaquarto/sensor/temperatura` | sensor → broker | leitura em °C |
| `cuidaquarto/sensor/umidade` | sensor → broker | leitura em % |
| `cuidaquarto/sensor/status` | sensor → broker | `online` / `offline` |
| `cuidaquarto/sim/cenario` | → sensor | `normal`, `onda_calor`, `queda_umidade`, `falha_sensor` |
| `cuidaquarto/dispositivo/<ventilador\|luz\|umidificador>/set` | bot e agente → atuador | `ON` / `OFF` |
| `cuidaquarto/dispositivo/<...>/state` | atuador → broker | `ON` / `OFF` |
| `bot/entrada` | bot → agente | JSON `{"de", "texto", "ts"}` |
| `bot/saida` | agente e Home Assistant → bot | JSON `{"destino", "texto"}` |

## Requisitos

- Docker Desktop
- Python 3.11+
- Node.js 18+ (LTS)
- Um número de WhatsApp para o bot (de preferência secundário) e outro para o cuidador
- Chave de uma API de LLM compatível com OpenAI (ex.: [Groq](https://console.groq.com/keys), plano gratuito)

## Instalação

```powershell
# 1. Configuração
copy .env.example .env        # edite o .env (veja a tabela abaixo)

# 2. Broker e Home Assistant
docker compose up -d

# 3. Python (sensor e agente)
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r sensor/requirements.txt
pip install -r agente/requirements.txt

# 4. Bot
cd bot
npm install
cd ..
```

### Variáveis do `.env`

| Variável | Para que serve |
|----------|----------------|
| `MQTT_HOST`, `MQTT_PORT` | endereço do broker (padrão `localhost:1883`) |
| `AUTHORIZED_NUMBERS` | telefone do cuidador, formato internacional sem `+` (ex.: `5584999999999`) |
| `AUTHORIZED_LIDS` | opcional: código interno que o WhatsApp usa para o cuidador, se o bot não reconhecer o telefone (aparece no campo `de` de `logs/auditoria.jsonl`) |
| `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL` | API do modelo (ex.: `https://api.groq.com/openai/v1` e um modelo com tool calling, como `openai/gpt-oss-20b`) |
| `RESUMO_HORARIO` | hora do resumo diário (padrão `18:00`) |

O `.env` **nunca** deve ser versionado.

### Home Assistant

1. Abra `http://localhost:8123`, crie a conta e adicione a integração **MQTT** (broker `mosquitto`, porta `1883`).
2. As entidades e as automações vêm de `configuration.yaml` e `automations.yaml`. Reinicie o Home Assistant se elas não aparecerem.
3. Dashboard: Configurações → Dashboards → Adicionar dashboard → abra → editar → Editor de configuração bruto → cole o conteúdo de `homeassistant/dashboard.yaml`.

## Como executar

Cada item em um terminal (os de Python com o `.venv` ativo, na raiz do projeto):

```powershell
python sensor/atuadores.py      # dispositivos virtuais
python sensor/simulador.py      # sensor virtual (opção: --intervalo 1)
python agente/agente.py         # agente LLM
cd bot; npm start               # bot WhatsApp (escaneie o QR com o número do bot)
```

Trocar o cenário do sensor em tempo real:

```powershell
docker exec mosquitto mosquitto_pub -t cuidaquarto/sim/cenario -m onda_calor
```

Cenários: `normal`, `onda_calor`, `queda_umidade`, `falha_sensor`.

## Uso pelo WhatsApp

**Comandos diretos** (tratados pelo bot, funcionam mesmo sem o LLM): `/status`, `/ligar <dispositivo>`, `/desligar <dispositivo>`, `/ajuda`.

**Linguagem natural** (agente LLM): "tá quente aí?", "como foi a temperatura na última hora?", "liga o ventilador por 10 minutos", "liga o umidificador" (pede "SIM"), "como foi o dia?". O comando `/resumo` também chega ao agente.

## Ferramentas do agente

| Ferramenta | O que faz |
|------------|-----------|
| `ler_sensor` | temperatura e umidade atuais, com aviso de sensor offline |
| `consultar_historico` | média, mínimo, máximo e tendência nas últimas horas |
| `listar_dispositivos` | dispositivos e estado atual |
| `controlar_dispositivo` | liga/desliga com tempo máximo e confirmação quando sensível |
| `resumo_do_dia` | resumo das últimas 24 h |

## Segurança

| Medida | Implementação |
|--------|---------------|
| Números autorizados | o bot ignora (e registra) mensagens de números fora do `.env` |
| Allowlist de ações | só as 5 ferramentas e só os 3 dispositivos; qualquer outra coisa é recusada |
| Confirmação | ligar o umidificador exige "SIM" em até 60 s (pergunta em texto fixo, não gerada pelo modelo) |
| Limites | desligamento automático (padrão 30 min, máximo 60 min); 10 mensagens por minuto por número |
| Auditoria | `logs/auditoria.jsonl` (bot) e `logs/agente.jsonl` (pedido, ferramentas e resposta) |
| Fallback | se o LLM falhar, o agente orienta usar `/status` e `/ligar`; alertas fixos do Home Assistant seguem funcionando |
| Segredos | `.env`, `.wwebjs_auth/` e `logs/` fora do Git |

Alertas fixos (sem LLM), em `homeassistant/automations.yaml`: temperatura ≥ 30 °C, umidade < 30 % e sensor sem comunicação por 1 minuto.

## Desafio criativo: resumo diário inteligente

Todo dia em `RESUMO_HORARIO` (e sob demanda com `/resumo`), o cuidador recebe média, mínimo, máximo e tendência de temperatura e umidade das últimas 24 h, os dispositivos ligados e um comentário curto do modelo. O texto é montado por código a partir do histórico; se o modelo estiver fora do ar, o resumo sai sem o comentário.

## Limitações

- Sensor virtual: um sensor físico (ESP32 + DHT22) só precisa publicar nos mesmos tópicos.
- O agente avalia pedidos condicionais apenas no momento do pedido; ele não vigia condições futuras.
- O histórico do agente começa quando ele é iniciado.
- O seletor "Modo do quarto" do dashboard ainda não influencia o agente.
- `whatsapp-web.js` é uma biblioteca não oficial e há risco de bloqueio do número.
- O modelo roda em uma API na nuvem: leituras e pedidos trafegam até o provedor.

## Uso responsável de IA

O projeto foi desenvolvido com apoio do assistente de IA Claude (Anthropic), que ajudou a definir a arquitetura e gerou o código do sensor e dos atuadores virtuais, do bot, do agente, a configuração e o dashboard do Home Assistant, este README e o rascunho do documento. O `docker-compose.yml` partiu do modelo fornecido. Os autores executaram e testaram cada etapa, corrigiram os problemas encontrados e revisaram o resultado.
