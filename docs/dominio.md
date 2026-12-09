# Domínio

Termos no glossário da [especificação de requisitos](Especificacao-requisitos.md).

## Entidades

### Geradas (não persistidas, RNF05/RNF06)
- **Voo** - número, rota, data e hora de partida e chegada, equipamento
- **Oferta** - trechos, família tarifária, preço por tipo de passageiro, validade (RN10)

### Configuradas pelo ambiente (persistidas apenas quando criadas ou alteradas)
- **Equipamento** (mapa de assentos), **Voo**, **Oferta**
- **Rota** - origem e destino (IATA), país de origem e país de destino (ISO 3166-1 alfa-2, RNF04), internacional (países diferentes)
- **País** - regras de entrada (RN07, RN08, RN29, RF32):
  - `codigo` - ISO 3166-1 alfa-2
  - `aceitaIdentidadeDe` - países cuja identidade nacional é aceita (ex.: Mercosul e associados)
  - `validadeMinimaMeses` - validade exigida do documento além da data do último voo (padrão 0)
  - `exigeGenero` - gênero obrigatório (ex.: US)
- **Família tarifária** - cabine, franquia de bagagem de mão (mínimo 1 volume de 10 kg) e despachada (pode ser zero), direito a assento, prazo de emissão, regras de alteração e reembolso: permitido, multa fixa, percentual retido, prazo em horas antes do embarque (RN12, RN23, RN33)
- **Serviço auxiliar** - tipo (`BAGAGEM`, `ASSENTO`, `PASSAGEIRO_DESACOMPANHADO`, `REFEICAO`, `ASSISTENCIA_ESPECIAL`, `OUTRO`) e preço. `ASSISTENCIA_ESPECIAL` tem sempre preço zero (RN31)
- **Consumidor** - chave de acesso, perfil (consumo ou ambiente), país de venda (padrão BR, RN34) e URL de webhook

### Da reserva (persistidas)

```mermaid
erDiagram
    CONSUMIDOR ||--o{ RESERVA : possui
    RESERVA ||--|{ PASSAGEIRO : tem
    RESERVA ||--|{ TRECHO : tem
    RESERVA ||--o{ SERVICO : contrata
    RESERVA ||--o{ PAGAMENTO : recebe
    RESERVA ||--o{ REEMBOLSO : gera
    RESERVA ||--o{ EVENTO : notifica
    RESERVA ||--o| ALTERACAO_PENDENTE : aguarda
    PASSAGEIRO ||--o{ BILHETE : recebe
    PASSAGEIRO ||--o{ ASSENTO : ocupa
    PASSAGEIRO |o--o{ REEMBOLSO : "cancelamento individual"
    TRECHO ||--o{ ASSENTO : tem
```

- **Reserva** - localizador, contato, preço (RN11), prazo de emissão. Guarda cópia dos dados de voo e da família tarifária (RNF06)
- **Passageiro** - nome, sobrenome, nascimento, gênero (`M`, `F`, `X`, RN29), documento de viagem, adulto responsável (se INF), situação, avisos. O tipo ADT/CHD/INF é calculado por trecho (RN01, RN02)
  - **Documento de viagem** - `tipo` (`PASSAPORTE`, `IDENTIDADE`), número, país emissor, nacionalidade, validade (RN07, RN08)
  - **Avisos** - lista de códigos não bloqueantes, recalculada a cada alteração da reserva. Hoje só `AUTORIZACAO_MENOR_NECESSARIA` (RN28). A reserva expõe os avisos de seus passageiros (RF10)
- **Trecho** - cópia do voo reservado e sua situação. Em alteração pela companhia: `vooAnterior`, `avisadoEm` (hora simulada do aviso), `direitoReacomodacao` e `motivoAlteracao` (RN21)
- **Servico** - serviço auxiliar de um passageiro, em um trecho
- **Pagamento** - valor, moeda, situação, solicitado em
- **Reembolso** - composição (`tarifa`, `taxas`, `servicos`, `multa`, `total`, RN25), moeda, motivo, regra de cálculo, passageiro (no cancelamento individual), situação, `concluirAte` (RN32)
  - `motivo`: `CANCELAMENTO` (reserva), `CANCELAMENTO_PASSAGEIRO` (RN30), `CANCELAMENTO_COMPANHIA` (RN21), `REDUCAO_VALOR`
  - `regra`: `INTEGRAL_COMPANHIA`, `DESISTENCIA_24H`, `FAMILIA_TARIFARIA`. A simulação (RF17) também pode responder `SEM_PAGAMENTO`
- **Bilhete** - número e situação
- **Alteração pendente** - troca de voo (RF12) ou serviço (RF06) aguardando o pagamento da diferença
- **Evento** - mudança na reserva ou no voo, enviada ao webhook do consumidor (RF18)

## Estados

### Reserva

```mermaid
stateDiagram-v2
    [*] --> PENDENTE : reservar
    PENDENTE --> PAGA : pagamento confirmado
    PENDENTE --> CANCELADA : cancelar / prazo de pagamento vencido
    PAGA --> EMITIDA : emitir
    PAGA --> CANCELADA : cancelar
    EMITIDA --> CANCELADA : cancelar
    CANCELADA --> [*]
```

| De | Para | Gatilho | Quem | Condição |
|---|---|---|---|---|
| - | PENDENTE | Reservar | Consumidor | Oferta válida, até 3h antes do embarque (RN09, RN10), RN04 a RN08 e RN29 atendidas, assentos disponíveis. Avisos da RN28 registrados |
| PENDENTE | PAGA | Pagamento confirmado | Sistema | - |
| PENDENTE | CANCELADA | Prazo vencido | Relógio | Sem pagamento em confirmação (RN15) |
| PENDENTE | CANCELADA | Cancelar | Consumidor | Sem pagamento em confirmação |
| PAGA | EMITIDA | Emitir | Consumidor | RN14. Marca os assentos faltantes (RN17, RN18) |
| PAGA | EMITIDA | Prazo de emissão atingido | Relógio | Valor completo pago: emissão automática |
| PAGA, EMITIDA | CANCELADA | Cancelar | Consumidor | Algum trecho não partido (RN25_REMOVIDA). Gera reembolso (ver Reembolso) |
| PENDENTE, PAGA, EMITIDA | mesmo estado | Cancelar passageiro | Consumidor | RN30. Gera reembolso da parte do passageiro, se houver valor pago |
| PENDENTE, PAGA, EMITIDA | CANCELADA | Cancelar o último passageiro ativo | Consumidor | Igual a cancelar a reserva (RN30) |
| EMITIDA | EMITIDA | Corrigir nome | Consumidor | RN26. Reemite sem custo os bilhetes do passageiro |

- Com pagamento em confirmação, o cancelamento (da reserva ou de passageiro) é recusado até o pagamento ser resolvido.
- Com todos os trechos partidos, o cancelamento é recusado com `RESERVA_UTILIZADA` (RN25_REMOVIDA).
- Cancelamento por trecho está fora do escopo.
- Cancelar sempre libera assentos e serviços e cancela os bilhetes, da reserva inteira ou só do passageiro.

### Passageiro

```mermaid
stateDiagram-v2
    [*] --> ATIVO : reservar
    ATIVO --> CANCELADO : cancelar passageiro / cancelar reserva
```

| De | Para | Gatilho | Condição |
|---|---|---|---|
| ATIVO | CANCELADO | Cancelar passageiro | Não deixa INF sem adulto 18+ nem CHD sem ADT e sem Passageiro Desacompanhado (`CANCELAMENTO_DEIXA_MENOR_SEM_RESPONSAVEL`, RN30). Cancelar o menor junto é permitido |
| ATIVO | CANCELADO | Reserva cancelada | - |

Passageiro CANCELADO permanece no registro da reserva, sem assentos, serviços nem bilhetes válidos, e não conta nas regras RN04 a RN06.

### Pagamento

```mermaid
stateDiagram-v2
    [*] --> EM_CONFIRMACAO : pagar
    EM_CONFIRMACAO --> CONFIRMADO
    EM_CONFIRMACAO --> RECUSADO : recusa ou 30min sem resposta
```

- Só é aceito até 30min antes do prazo de emissão (RN14).
- No máximo um pagamento EM_CONFIRMACAO por reserva.
- RECUSADO: a reserva continua PENDENTE e aceita nova tentativa dentro do prazo. Fora do prazo, é cancelada (RN15).

### Alteração com diferença a pagar

Em reserva paga ou emitida, a troca de voo ou o serviço pedido pelo cliente que aumenta o valor só é efetivado após a confirmação do pagamento da diferença.

- Até lá, a reserva continua como está, com o mesmo estado.
- Pagamento recusado: a alteração é descartada e a reserva não muda.
- Na troca voluntária de voo, a multa (fixa + percentual retido) nunca ultrapassa a tarifa (RN23).

### Reembolso

```mermaid
stateDiagram-v2
    [*] --> PENDENTE : cancelamento ou redução de valor
    PENDENTE --> CONCLUIDO : ambiente conclui / concluirAte vencido
    PENDENTE --> RECUSADO : falha simulada
    RECUSADO --> PENDENTE : tentar novamente
```

Cálculo no cancelamento (da reserva ou da parte do passageiro, RN30), na primeira regra que se aplicar:

1. `INTEGRAL_COMPANHIA` - algum trecho não partido com `direitoReacomodacao` (RN21): tarifa, taxas e serviços pagos, sem multa.
2. `DESISTENCIA_24H` - pedido em até 24h após a confirmação do primeiro pagamento, em reserva criada 7 dias ou mais antes do primeiro voo (RN22): tarifa, taxas e serviços, sem multa.
3. `FAMILIA_TARIFARIA` - nos demais casos:
   - Tarifa: se a família permite reembolso, dentro do prazo da família e até 2h antes do primeiro voo (RN20), devolve a tarifa menos a multa (fixa + percentual retido), com a multa limitada à tarifa (RN23). Senão, zero.
   - Taxas: sempre as dos trechos não partidos (RN24).
   - Serviços: os dos trechos não partidos, quando a tarifa é reembolsável; senão, zero.

- A composição (`tarifa`, `taxas`, `servicos`, `multa`, `total`) é a mesma na simulação (RF17) e no reembolso (RN25).
- `concluirAte` = criação + 7 dias (RN32). No vencimento, o agendador conclui o reembolso PENDENTE, salvo cenário simulado de recusa (RF29). O ambiente pode concluir ou recusar antes (RF21).
- A reserva não é apagada com reembolso PENDENTE (RNF07). Um reembolso RECUSADO mantém seu registro com essa situação, e a reserva também não é apagada.
- Redução de valor em reserva paga ou emitida gera reembolso da diferença (`REDUCAO_VALOR`), sem cancelar a reserva.

### Trecho

```mermaid
stateDiagram-v2
    [*] --> CONFIRMADO
    CONFIRMADO --> CONFIRMADO : companhia altera sem direito
    CONFIRMADO --> ALTERADO : companhia altera com direito
    CONFIRMADO --> CANCELADO : companhia cancela
    ALTERADO --> CONFIRMADO : aceitar ou reacomodar
    CANCELADO --> CONFIRMADO : reacomodar
```

Toda alteração da companhia preenche `vooAnterior` (o voo como contratado), `avisadoEm` e `motivoAlteracao`, e notifica o consumidor (`TRECHO_ALTERADO`). `direitoReacomodacao` é verdadeiro, e o trecho vai para ALTERADO ou CANCELADO, nestes casos (RN21):

| `motivoAlteracao` | Direito quando |
|---|---|
| `CANCELAMENTO` | Sempre (trecho CANCELADO) |
| `MUDANCA_ROTA` | Sempre: origem ou destino mudou |
| `ATRASO` | Atraso maior que 4h em relação ao horário contratado |
| `MUDANCA_HORARIO` | Variação maior que 30min (doméstico) ou 1h (internacional), ou aviso com menos de 72h da partida original |

- Fora desses casos, o trecho continua CONFIRMADO com o voo atualizado: o consumidor só é notificado, sem direito especial.
- Atraso é o voo que parte depois do contratado sem mudança programada (cenário de RF29). Até 4h não dá direito, mesmo avisado com menos de 72h.
- Os limites são constantes do domínio, não configuráveis.
- Aceitar ou reacomodar faz do voo atual o novo voo contratado.
- Trecho partido (partida do voo já passou no relógio simulado) não é um estado: é considerado utilizado (RN25_REMOVIDA).

### Bilhete

EMITIDO → CANCELADO no cancelamento da reserva ou do passageiro, e na troca de voo ou na correção de nome (RN26), que emitem um novo bilhete.

## Invariantes

- Um assento pertence a no máximo um passageiro por voo (RN19). INF não ocupa assento (RN03).
- De 1 a 9 passageiros ativos com assento por reserva (RN06); cada INF ligado a um adulto distinto com 18 anos ou mais na data do voo (RN04).
- CHD sem ADT exige o serviço de Passageiro Desacompanhado (RN05).
- Tipo tarifário (ADT/CHD/INF) não é idade legal: RN04, RN18 e RN28 usam a idade real na data do voo (RN01).
- Em voo internacional, todo passageiro tem documento de viagem (`DOCUMENTO_OBRIGATORIO`). IDENTIDADE só se todos os países da viagem fora o emissor a aceitam (`aceitaIdentidadeDe`); senão PASSAPORTE (`DOCUMENTO_NAO_ACEITO`, RN07).
- O documento vale até o último voo + `validadeMinimaMeses` do país de destino mais exigente (`DOCUMENTO_VENCIDO`, RN08).
- Gênero obrigatório se algum país da viagem tem `exigeGenero` (`GENERO_OBRIGATORIO`, RN29).
- Saída de emergência nunca para menor de 15 anos, adulto com bebê ou passageiro com `ASSISTENCIA_ESPECIAL`, inclusive na marcação automática (RN17, RN18).
- O nome só muda por correção (RN26). Acima do limite é troca de titular, recusada com `TROCA_DE_TITULAR` (RN27).
- Multa de alteração ou reembolso voluntário nunca ultrapassa a tarifa (RN23).
- Taxas dos trechos não partidos são sempre reembolsadas no cancelamento (RN24).
- Família tarifária garante bagagem de mão mínima (RN12), e cada cabine tem ao menos uma família reembolsável com multa fixa zero e percentual retido ≤ 5 (`CATALOGO_SEM_OPCAO_REEMBOLSAVEL`, RN33).
- Serviço `ASSISTENCIA_ESPECIAL` tem preço zero (RN31).
- Consumidor do Brasil opera só em BRL (`MOEDA_NAO_PERMITIDA`, RN34).
- Valores de reservas já criadas não mudam quando o ambiente altera tarifas.
- Depois de paga ou emitida, a companhia não pode aumentar o valor da reserva. Pode reduzir, devolvendo a diferença.
- Uma reserva só é visível para o consumidor que a criou (RNF02).

## Simplificações e fora do escopo

- Não há controle de embarque: trecho partido é considerado utilizado, e reserva com todos os trechos partidos não é cancelada nem reembolsada (RN25_REMOVIDA).
- Os demais itens fora do escopo (cancelamento por trecho, assistência material, overbooking, compensação, crédito, entre outros) estão na seção [Fora do escopo](Especificacao-requisitos.md#fora-do-escopo) dos requisitos.
