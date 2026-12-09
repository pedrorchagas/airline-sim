# Domínio

Termos no glossário da [especificação de requisitos](Especificacao-requisitos.md).

## Entidades

### Geradas (não persistidas, RNF05/RNF06)
- **Voo** - número, rota, data e hora de partida e chegada, equipamento
- **Oferta** - trechos, família tarifária, preço por tipo de passageiro, validade (RN10)

### Configuradas pelo ambiente (persistidas apenas quando criadas ou alteradas)
- **Rota**, **Equipamento** (mapa de assentos), **Voo**, **Oferta**
- **Família tarifária** - franquia de bagagem, direito a assento, prazo de emissão, regras de alteração e reembolso (RN12)
- **Serviço auxiliar** - tipo e preço
- **Consumidor** - chave de acesso, perfil (consumo ou ambiente) e URL de webhook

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
    TRECHO ||--o{ ASSENTO : tem
```

- **Reserva** - localizador, contato, preço (RN11), prazo de emissão. Guarda cópia dos dados de voo e da família tarifária (RNF06)
- **Passageiro** - nome, nascimento, passaporte, adulto responsável (se INF). O tipo ADT/CHD/INF é calculado por trecho (RN01, RN02)
- **Trecho** - cópia do voo reservado e sua situação
- **Servico** - serviço auxiliar de um passageiro, em um trecho
- **Pagamento** - valor, moeda, situação, solicitado em
- **Reembolso** - valor, motivo, situação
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
| - | PENDENTE | Reservar | Consumidor | Oferta válida, até 3h antes do embarque (RN09, RN10), RN04 a RN08 atendidas, assentos disponíveis |
| PENDENTE | PAGA | Pagamento confirmado | Sistema | - |
| PENDENTE | CANCELADA | Prazo vencido | Relógio | Sem pagamento em confirmação (RN15) |
| PENDENTE | CANCELADA | Cancelar | Consumidor | Sem pagamento em confirmação |
| PAGA | EMITIDA | Emitir | Consumidor | RN14. Marca os assentos faltantes (RN17, RN18) |
| PAGA | EMITIDA | Prazo de emissão atingido | Relógio | Valor completo pago: emissão automática |
| PAGA, EMITIDA | CANCELADA | Cancelar | Consumidor | Gera reembolso conforme RN20 |

Com pagamento em confirmação, o cancelamento é recusado até o pagamento ser resolvido. Não há cancelamento de apenas um passageiro ou trecho.

Cancelar sempre libera assentos e serviços e cancela os bilhetes.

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

### Reembolso

```mermaid
stateDiagram-v2
    [*] --> PENDENTE : cancelamento ou redução de valor
    PENDENTE --> CONCLUIDO
    PENDENTE --> RECUSADO : falha simulada
    RECUSADO --> PENDENTE : tentar novamente
```

- Valor pela família tarifária (RN20) ou integral se a causa for da companhia (RN21).
- A reserva não é apagada com reembolso PENDENTE (RNF07). Um reembolso RECUSADO mantém seu registro com essa situação, e a reserva também não é apagada.
- Redução de valor em reserva paga ou emitida gera reembolso da diferença, sem cancelar a reserva.

### Trecho

```mermaid
stateDiagram-v2
    [*] --> CONFIRMADO
    CONFIRMADO --> ALTERADO : companhia altera
    CONFIRMADO --> CANCELADO : companhia cancela
    ALTERADO --> CONFIRMADO : aceitar ou reacomodar
    CANCELADO --> CONFIRMADO : reacomodar
```

ALTERADO e CANCELADO dão direito a reacomodação sem custo ou reembolso integral (RN21).

### Bilhete

EMITIDO → CANCELADO (no cancelamento ou na troca de voo, que emite um novo bilhete).

## Invariantes

- Um assento pertence a no máximo um passageiro por voo (RN19). INF não ocupa assento (RN03).
- De 1 a 9 passageiros com assento por reserva (RN06); no máximo um INF por adulto (RN04).
- CHD sem ADT exige o serviço de Passageiro Desacompanhado (RN05).
- Passaporte obrigatório e válido em voos internacionais (RN07, RN08).
- Valores de reservas já criadas não mudam quando o ambiente altera tarifas.
- Depois de paga ou emitida, a companhia não pode aumentar o valor da reserva. Pode reduzir, devolvendo a diferença.
- Uma reserva só é visível para o consumidor que a criou (RNF02).
