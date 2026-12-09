# Arquitetura

Termos no glossário da [especificação de requisitos](Especificacao-requisitos.md). Entidades e estados no [documento de domínio](dominio.md). Contrato da API em [openapi.yaml](../api/openapi.yaml).

## Visão geral

O sistema é um único processo que expõe duas APIs HTTP sobre a mesma base:

- **API de consumo** (`/v1`) - usada pelos consumidores (agências, OTAs, integradores) para adquirir passagens e consultar o próprio inventário de reservas (RF01 a RF18, RF34).
- **API de ambiente** (`/v1/ambiente`) - usada para configurar e manipular o simulador (RF19 a RF33).

Voos e ofertas são gerados de forma determinística a cada requisição (RNF05, RNF06). Só são persistidos os dados do usuário: reservas, configurações alteradas pelo ambiente, consumidores e dados de controle (idempotência, prazos, eventos).

```mermaid
flowchart LR
    C[Consumidor] -->|chave de consumo| HC[HTTP /v1]
    A[Ambiente / testes] -->|chave de ambiente| HA[HTTP /v1/ambiente]
    HC --> UC[Casos de uso]
    HA --> UC
    UC --> D[Domínio]
    UC --> G[Gerador determinístico]
    UC --> R[(SQLite)]
    G --> R
    AG[Agendador de prazos] --> UC
    REL[Relógio simulado] --> UC
    REL --> AG
    UC --> OB[(Outbox de eventos)]
    W[Entregador de webhooks] --> OB
    W -->|POST assinado| WH[Webhook do consumidor]
```

## Decisões

| # | Decisão | Motivo | Requisitos |
|---|---|---|---|
| AD01 | Linguagem Go | Binário único e estático, compilação cruzada para vários SO, baixo consumo de memória e CPU | RNF05, RNF13, RNF14 |
| AD02 | SQLite embutido (driver sem CGO, `modernc.org/sqlite`) em modo WAL | Sem dependência externa, um arquivo de dados, compila em qualquer plataforma | RNF05, RNF12, RNF13, RNF14 |
| AD03 | Reserva persistida como documento JSON autocontido, com colunas indexadas para consultas | A reserva guarda a cópia de voos e família tarifária e não depende de dados gerados | RNF06 |
| AD04 | Identificador de oferta autodescritivo e assinado | Permite tarifar e reservar regenerando a oferta, sem persisti-la | RNF06, RN10 |
| AD05 | Relógio simulado único para a instância | Todos os prazos são calculados sobre o mesmo "agora", que pode ser avançado | RF30 |
| AD06 | Outbox transacional para eventos | O evento é gravado na mesma transação da mudança, e nunca se perde | RF18, RNF12 |
| AD07 | Arquitetura em camadas, com domínio sem E/S | Regras testáveis isoladamente e mudanças de um fluxo sem regressão em outro | RNF17, RNF18 |
| AD08 | Erros no formato RFC 9457 (`application/problem+json`) com código estável e ação de recuperação | Erros padronizados e acionáveis | RNF09, RNF11, RNF12 |
| AD09 | Valores monetários em inteiros na menor unidade da moeda | Sem erro de arredondamento de ponto flutuante | RN11 |
| AD10 | Versionamento por caminho (`/v1`) | Mudanças incompatíveis geram nova versão, sem quebrar consumidores | RNF20 |
| AD11 | Limites regulatórios como constantes do domínio (30min, 1h, 72h, 4h, 24h, 7 dias) | São regras da norma, não do catálogo: o ambiente não pode alterá-los e os testes não dependem de configuração | RN21, RN22, RN32 |
| AD12 | País como configuração do ambiente, com dados iniciais | Regras de entrada (documento, validade, gênero) variam por país e precisam ser testáveis sem mudar código | RN07, RN08, RN29, RN35, RF32 |
| AD13 | Companhia (principal e parceiras) como configuração do ambiente, com dados iniciais | Codeshare precisa ser testável sem mudar código; a principal XX é fixa | RN37, RF33 |

## Camadas e pacotes

```
cmd/airline-sim/          ponto de entrada: configuração, injeção de dependências, servidor
internal/
  dominio/                entidades, regras de negócio (RN01-RN41), invariantes e limites regulatórios. Sem E/S
  aplicacao/              casos de uso (um por RF), transações, idempotência, emissão de eventos
  gerador/                geração determinística de voos, ofertas, mapas de assentos e ocupação
  relogio/                relógio simulado (agora = hora real + deslocamento)
  agendador/              execução de prazos vencidos (pagamento, emissão, reembolso, limpeza)
  cenario/                regras de simulação de falhas (RF29)
  armazenamento/sqlite/   repositórios, migrações e consultas
  webhook/                entrega dos eventos do outbox
  http/
    consumo/              handlers da API /v1
    ambiente/             handlers da API /v1/ambiente
    middleware/           autenticação, correlação, recuperação de panic, log, latência simulada
  log/                    logger estruturado, mascaramento de dados sensíveis, rotação
api/openapi.yaml          embutido no binário e servido em /v1/openapi.yaml
```

Regras de dependência:

- `dominio` não importa nenhum outro pacote interno.
- `aplicacao` depende de `dominio` e de interfaces (repositórios, relógio, gerador, publicador de eventos) que ela mesma declara.
- Adaptadores (`http`, `armazenamento`, `webhook`) dependem de `aplicacao`, nunca o contrário.
- Nenhum pacote lê a hora do sistema diretamente: todos usam `relogio.Relogio`.

## Geração determinística

### Semente

Toda geração parte de uma **semente** e da **versão do catálogo**:

- A semente é um valor fixo da instância, configurável na inicialização e restaurado no RF31.
- A versão do catálogo é incrementada a cada alteração feita pelo ambiente em rotas, equipamentos, voos, companhias, tarifas, taxas, famílias tarifárias ou serviços auxiliares.

Um voo é gerado a partir de `hash(semente, paisOrigem, origem, paisDestino, destino, data)`, com os países informados na busca (RN35). A mesma busca sempre produz os mesmos voos, com os mesmos números, horários, equipamentos e operadoras (RNF06). Os países definem se o voo é doméstico ou internacional.

Antes da geração, o caso de uso valida cada jornada: país fora do cadastro responde `REQUISICAO_INVALIDA` (com o campo); se há rota configurada para o par de aeroportos com países diferentes dos informados, `ROTA_NAO_ENCONTRADA`.

### Companhia operadora

Todo voo é vendido pela XX (`companhiaMarketing`, `numero` XX, RN37). A `companhiaOperadora` é escolhida a partir da semente do voo entre a XX e as parceiras cadastradas. `numeroOperador` também sai da semente, ou é igual a `numero` quando a operadora é a XX.

### Precedência

Para cada rota e data, o gerador:

1. Gera os voos a partir da semente.
2. Aplica as alterações persistidas pelo ambiente (voo criado, alterado ou cancelado, inclusive a operadora, RF22 a RF25), que têm precedência sobre os gerados.
3. Aplica os cenários ativos (RF29).

### Alteração de voo pela companhia (RN21)

Alteração de voo pelo ambiente e cenários `VOO_ATRASADO` e `VOO_CANCELADO` atualizam os trechos reservados no voo. Para cada trecho, o domínio compara o voo novo com o contratado e decide, com os limites fixos da RN21 (constantes do domínio, AD11):

- com direito: trecho vai a ALTERADO (ou CANCELADO), com `direitoReacomodacao` verdadeiro;
- sem direito: trecho continua CONFIRMADO com o voo atualizado, e o consumidor só é notificado.

Em ambos, `vooAnterior` guarda o voo contratado e `avisadoEm` recebe o "agora" do relógio simulado no momento da alteração. Voos operados por parceira seguem as mesmas regras (RN39). Regras completas no [domínio](dominio.md#trecho).

### Identificador de voo

`{numero}-{data}`, por exemplo `XX1234-2026-12-20`. O mesmo identificador é usado pelo ambiente para alterar um voo gerado, o que cria um registro de alteração persistido.

### Identificador de oferta

A oferta não é persistida. Seu identificador é um token opaco, `base64url(carga) + "." + assinatura`, onde:

- **carga**: versão do formato, versão do catálogo, voos (identificadores), `paisOrigem` e `paisDestino` de cada jornada, família tarifária, cabine, quantidade por tipo de passageiro, preço total, moeda, validade.
- **assinatura**: HMAC-SHA256 da carga com a chave secreta da instância, truncado.

Ao tarifar ou reservar, o sistema:

1. Valida a assinatura (`OFERTA_INVALIDA` se não confere).
2. Verifica a validade com o relógio simulado (`OFERTA_EXPIRADA`, RN10).
3. Regenera os voos e recalcula o preço com o catálogo atual.
4. Se o preço mudou (por alteração do catálogo ou cenário de RF29), recusa com `OFERTA_PRECO_ALTERADO` e devolve a nova oferta, para o consumidor confirmar.

Tarifar (RF03) sempre devolve um novo identificador, com nova validade.

### Moeda (RN34)

A busca usa o `pais` de venda do consumidor da chave. Para `BR`, a moeda é BRL: moeda informada diferente de BRL é recusada com `MOEDA_NAO_PERMITIDA`, antes da geração. Nos demais países, vale a moeda informada (ISO 4217).

### Disponibilidade de assentos

Ocupação de um voo = ocupação base gerada pela semente do voo (passageiros fictícios) + assentos de reservas persistidas. A ocupação base é determinística, então o mapa de assentos (RF07) é estável entre requisições.

A unicidade do assento (RN19) é garantida por índice único `(voo_id, assento)` na tabela de assentos ocupados, e não só por verificação em memória.

## Persistência

### Tabelas

| Tabela | Conteúdo |
|---|---|
| `reserva` | localizador (PK imutável, RN36), consumidor (dono do inventário, RN41), estado, versão, criada_em, datas do primeiro e do último voo, documento JSON, prazos, data de expurgo. Índice por `(consumidor, criada_em)` |
| `assento_ocupado` | voo, assento, localizador. Único por `(voo_id, assento)` |
| `prazo` | localizador, tipo, referência (id do reembolso, no tipo `REEMBOLSO`), vence_em. Índice por `vence_em` |
| `idempotencia` | consumidor, chave, hash da requisição, resposta, criada_em |
| `evento` | outbox: id, consumidor, localizador, tipo, carga, tentativas, próxima tentativa, entregue_em |
| `consumidor` | id, nome, hash da chave, perfil (consumo/ambiente), `pais` de venda (padrão BR), URL e segredo de webhook |
| `rota`, `equipamento`, `voo_alteracao`, `familia_tarifaria`, `tarifa`, `taxa`, `servico_auxiliar` | configurações criadas ou alteradas pelo ambiente. A rota guarda país de origem e de destino; `voo_alteracao` pode guardar a companhia operadora |
| `pais` | configurações de país criadas ou alteradas pelo ambiente (RF32): código, `aceitaIdentidadeDe`, `validadeMinimaMeses`, `exigeGenero` |
| `companhia` | companhias criadas ou alteradas pelo ambiente (RF33): `codigo` (IATA), `nome`, `principal` |
| `cenario` | regras de simulação (RF29) |
| `instancia` | semente, versão do catálogo, deslocamento do relógio, versão do esquema |

As chaves de acesso são guardadas apenas como hash (SHA-256). A chave em texto só é exibida na criação.

O localizador é gerado na criação da reserva e nunca muda (RN36). Ajustes de voo (RN21, cenários de voo), reacomodação, troca de voo, correção de nome e cancelamento de passageiro atualizam o documento JSON da reserva (inclusive a cópia do voo no trecho), mantendo a mesma linha, o mesmo localizador e o mesmo consumidor (RN41).

### Inventário de reservas (RN41, RF10, RF34)

- Toda reserva fica no inventário do consumidor que a criou (`reserva.consumidor`). Consulta (RF10) e listagem (RF34) filtram sempre pelo consumidor da chave; reserva de outro consumidor responde `RESERVA_NAO_ENCONTRADA` (RNF02).
- A listagem usa o índice `(consumidor, criada_em)`, ordenada da mais recente para a mais antiga, com filtros por `estado`, data de criação (`criadaDe`/`criadaAte`) e data do voo (`vooDe`/`vooAte`, sobre as datas do primeiro e do último voo).
- Paginação por cursor, no mesmo padrão da listagem do ambiente (RF20): parâmetros `limite` (1 a 100, padrão 20) e `cursor`; a resposta traz `itens` e `proximoCursor` (nulo na última página). O cursor é opaco e codifica `(criada_em, localizador)` da última reserva da página.

### Dados iniciais

O catálogo, os países e as companhias iniciais são embutidos no binário; as tabelas de configuração guardam só o que o ambiente cria, altera ou exclui. Os dados iniciais cumprem as invariantes do catálogo:

- toda família tarifária com bagagem de mão mínima (RN12);
- em cada cabine, uma família reembolsável com multa fixa zero e percentual retido ≤ 5 (RN33);
- serviço `ASSISTENCIA_ESPECIAL` com preço zero (RN31);
- países: `BR`; Mercosul e associados (`AR`, `UY`, `PY`, `CL`, `BO`, `PE`, `CO`, `EC`, `VE`), aceitando a identidade uns dos outros e de `BR`; `US` com `exigeGenero` e `validadeMinimaMeses` 6; `PT` com `validadeMinimaMeses` 3 (regra Schengen) e sem aceitar identidade de `BR`, usado nas rotas de exemplo GRU-LIS);
- companhias: `XX` principal; parceiras `LU`, `KK`, `YY`.

### Validação de configurações

As invariantes do catálogo (RN12, RN31, RN33) são verificadas no domínio. O caso de uso do ambiente monta o catálogo resultante (dados iniciais + alterações + mudança pedida), pede a validação ao domínio e, se violada, recusa a mudança na mesma transação, sem gravar nada. A RN33 é verificada na criação, alteração e exclusão de família tarifária, sobre as famílias da cabine afetada (`CATALOGO_SEM_OPCAO_REEMBOLSAVEL`).

- Companhias (RF33): a principal não é excluível (`COMPANHIA_PRINCIPAL_NAO_EXCLUIVEL`); parceira usada por voo configurado não é excluída (`RECURSO_EM_USO`).

### Concorrência e isolamento

- Toda operação de escrita roda em uma transação `BEGIN IMMEDIATE`. O SQLite serializa as escritas, o que é suficiente para o volume esperado.
- A reserva tem um campo `versao`, verificado na gravação (trava otimista). Duas alterações concorrentes na mesma reserva resultam em `RESERVA_CONFLITO_CONCORRENCIA` para a segunda.
- Cada operação altera uma única reserva (RNF17). A única informação compartilhada entre reservas é a ocupação de assentos, protegida pelo índice único.
- O cancelamento de passageiro (RN30) altera só a sua reserva e remove de `assento_ocupado` os assentos do passageiro, liberando-os pelo mesmo índice único.

### Migrações

Migrações SQL versionadas e embutidas no binário, aplicadas na inicialização. A versão do esquema fica na tabela `instancia`.

## Relógio e prazos

### Relógio simulado

`agora = hora real + deslocamento`. O deslocamento é persistido, para sobreviver a reinicializações, e só aumenta, exceto na restauração (RF31), que o zera.

### Prazos

Cada reserva registra na tabela `prazo` os vencimentos que a afetam:

| Tipo | Vence em | Ação |
|---|---|---|
| `CONFIRMACAO_PAGAMENTO` | 30min após o pagamento (RN16) | Pagamento passa a RECUSADO |
| `PAGAMENTO` | 30min antes do prazo de emissão (RN14) | Reserva PENDENTE sem pagamento em confirmação é cancelada (RN15) |
| `EMISSAO` | Prazo da família tarifária, até 2h antes do embarque (RN13) | Reserva PAGA é emitida automaticamente |
| `REEMBOLSO` | `concluirAte` do reembolso: criação + 7 dias (RN32) | Reembolso PENDENTE é concluído, salvo cenário `REEMBOLSO_RECUSADO`, que o recusa |
| `EXPURGO` | 30 dias após o último voo (RNF07) | Reserva é apagada, se não houver reembolso PENDENTE ou RECUSADO |

### Agendador

- Roda a cada segundo (hora real), busca os prazos com `vence_em <= agora` e executa cada um em sua própria transação, em ordem de vencimento.
- Ao avançar o relógio (RF30), o agendador é executado de forma síncrona antes da resposta, processando os prazos em ordem cronológica. Assim, o resultado de um avanço de relógio é determinístico e já visível na resposta.
- Cada ação revalida o estado da reserva antes de agir: um prazo que não se aplica mais (reserva já paga, reembolso já concluído ou recusado, por exemplo) é descartado.
- Ao tentar novamente um reembolso RECUSADO (RF21), o prazo `REEMBOLSO` é registrado de novo com o mesmo `concluirAte`, que não reinicia: se já passou, vence na próxima execução.

## Idempotência (RNF10)

- As operações de reservar, pagar, emitir, cancelar, alterar e reembolsar exigem o cabeçalho `Idempotency-Key`.
- A chave é única por consumidor. O sistema guarda o hash da requisição e a resposta.
- No pagamento, o hash é calculado sem o CVV, e a resposta gravada não contém o CVV.
- Mesma chave e mesma requisição: devolve a resposta gravada, sem repetir a operação.
- Mesma chave e requisição diferente: `IDEMPOTENCIA_CONFLITO`.
- As chaves são mantidas por 24h.

## Eventos e webhooks (RF18)

- Toda mudança de reserva ou de trecho grava um evento na tabela `evento`, na mesma transação.
- O entregador lê os eventos pendentes e faz `POST` na URL do consumidor, com os cabeçalhos `X-Evento-Id` e `X-Assinatura` (HMAC-SHA256 do corpo com o segredo do webhook).
- Entrega ao menos uma vez: o consumidor deve descartar eventos repetidos pelo `X-Evento-Id`.
- Respostas diferentes de 2xx são repetidas com espera exponencial (1min, 2min, 4min... até 1h), por até 24h.
- Os eventos também podem ser consultados pela API, para consumidores sem webhook.

## Simulação de cenários (RF29)

Um cenário é uma regra persistida com:

- **tipo**: `PAGAMENTO_RECUSADO`, `REEMBOLSO_RECUSADO`, `VOO_ATRASADO`, `VOO_CANCELADO`, `ASSENTO_ESGOTADO`, `PRECO_ALTERADO`, `LATENCIA`
- **escopo**: consumidor, rota, voo ou localizador. Sem escopo, vale para todos.
- **ativação**: sempre, nas próximas N ocorrências, ou com probabilidade (sorteio derivado da semente, para continuar determinístico).
- **parâmetros**: atraso em minutos, latência em ms, variação de preço em %.

Os cenários são avaliados nos pontos de extensão dos casos de uso (pagamento, conclusão automática de reembolso, tarifação, reserva de assento) e no middleware HTTP (latência). Cenários de voo (`VOO_ATRASADO`, `VOO_CANCELADO`) são aplicados como uma alteração de voo do ambiente, e geram os mesmos eventos e a mesma avaliação da RN21 (ver [Alteração de voo pela companhia](#alteração-de-voo-pela-companhia-rn21)).

## Segurança

- Autenticação por `Authorization: Bearer <chave>` em todos os endpoints, exceto a especificação OpenAPI e a verificação de saúde (RNF01).
- Perfis separados: chave de consumo só acessa `/v1`, chave de ambiente só acessa `/v1/ambiente` (RNF02).
- Toda consulta e listagem de reserva filtra pelo consumidor da chave (inventário, RN41). Reserva de outro consumidor responde `RESERVA_NAO_ENCONTRADA`, sem revelar que existe (RNF02).
- Na primeira inicialização, sem nenhuma chave de ambiente, o sistema usa a chave da variável `AIRLINE_SIM_CHAVE_AMBIENTE` ou gera uma e a grava no arquivo `chave-ambiente` do diretório de dados, com permissão restrita. A chave nunca vai para o log.
- Pagamentos aceitam apenas cartões de teste (números reservados para teste, como os de prefixo `4000 0000 0000`). Qualquer outro número é recusado com `PAGAMENTO_CARTAO_NAO_FICTICIO` (RNF03).
- O CVV só existe em memória durante o pagamento: nunca é persistido (nem na reserva, nem na idempotência, nem no outbox) e nunca é logado (RNF03).

## Erros (RNF09, RNF11, RNF12)

Todo erro segue a RFC 9457:

```json
{
  "type": "urn:airline-sim:erro:OFERTA_EXPIRADA",
  "title": "Oferta expirada",
  "status": 409,
  "codigo": "OFERTA_EXPIRADA",
  "detail": "A oferta expirou em 2026-12-20T10:15:00-03:00.",
  "acao": "Tarifar a oferta novamente (POST /v1/ofertas/{ofertaId}/tarifacao) ou fazer nova busca.",
  "correlacaoId": "01JF2Z8Q5W3K7N9X4M6B8C2D1E"
}
```

- O código é estável: nunca muda de significado e nunca é reutilizado.
- Erros de domínio são valores tipados, cada um com código, status HTTP e ação. Não há erro sem mapeamento: o que não é reconhecido vira `ERRO_INTERNO`, com log completo.
- Um middleware recupera qualquer panic dos handlers e devolve `ERRO_INTERNO`. Toda goroutine própria (agendador, entregador) também é protegida por `recover`.
- O catálogo de códigos fica na especificação OpenAPI.

## Observabilidade (RNF15, RNF16)

- Logs estruturados em JSON (`log/slog`), na saída padrão e em arquivo.
- Cada requisição tem um identificador de correlação: o cabeçalho `X-Correlacao-Id` recebido ou um ULID gerado. Ele é devolvido na resposta, nos erros e em todas as linhas de log do fluxo, inclusive das tarefas do agendador e dos webhooks derivados.
- Dados sensíveis (nome, nascimento, documento de viagem, gênero, contato, cartão) têm tipos próprios que se mascaram ao ser logados (`slog.LogValuer`). Exemplo: `J*** S***`, `**** 1234` (RNF03).
- Rotação de arquivos de log por tamanho (50 MB), mantendo no máximo 5 arquivos e 7 dias.

## Recursos e desempenho (RNF05, RNF08)

| Recurso | Limite | Como |
|---|---|---|
| Memória | 1 GB | `GOMEMLIMIT=800MiB`, cache do SQLite limitado, buscas com limite de resultados |
| CPU | 15% de 2 vCPUs | Geração sob demanda e sem pré-cálculo. No contêiner, `--cpus=0.3` |
| Disco | 1 GB | Expurgo automático (RNF07), retenção de logs e de chaves de idempotência |
| Tempo | < 500ms | Busca limitada a 2 conexões e 50 ofertas, consultas indexadas, sem chamadas externas no caminho da requisição |

Os webhooks são entregues fora da requisição, para não afetar o tempo de resposta.

## Execução (RNF13, RNF14)

- Binário único para Linux, macOS e Windows (amd64 e arm64), com a especificação OpenAPI e as migrações embutidas.
- Imagem de contêiner mínima com o mesmo binário.
- Comandos:

```sh
airline-sim                                   # porta 8080, dados em ./dados
docker run -p 8080:8080 -v sim:/dados airline-sim
```

| Variável | Padrão | Descrição |
|---|---|---|
| `AIRLINE_SIM_PORTA` | `8080` | Porta HTTP |
| `AIRLINE_SIM_DADOS` | `./dados` | Diretório do banco, logs e chave de ambiente |
| `AIRLINE_SIM_SEMENTE` | fixa | Semente da geração determinística |
| `AIRLINE_SIM_CHAVE_AMBIENTE` | gerada | Chave de ambiente inicial |
| `AIRLINE_SIM_LOG_NIVEL` | `info` | Nível de log |

## Restauração (RF31)

Apaga reservas, prazos, eventos, idempotência, alterações de catálogo, de países e de companhias e cenários. Zera o deslocamento do relógio e restaura a semente, a versão do catálogo, os países e as companhias iniciais. Mantém os consumidores e suas chaves, para que os testes possam continuar sem nova configuração.

## Testes (RNF17, RNF18)

- **Domínio**: testes unitários das regras de negócio e das transições de estado, com relógio fixo.
- **Casos de uso**: testes com SQLite em memória e relógio controlado.
- **Contrato**: as respostas da API são validadas contra a especificação OpenAPI.
- **Ponta a ponta**: fluxos completos pela API, usando a API de ambiente para preparar o estado (cenários e avanço de relógio).
- **Determinismo**: a mesma busca, com a mesma semente, deve produzir exatamente a mesma resposta.
- **Coleção Bruno** ([api/bruno](../api/bruno)): um request documentado por endpoint e fluxos de ponta a ponta executáveis no Runner ou na CLI (`bru run "Fluxos" --env Local`).
