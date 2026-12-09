# Especificação de requisitos

## Glossário
- **Consultar** - Resgatar da memória ou buscar o dado
- **Tarifar** - Confirmar valores
- **Reservar** - Garantir compra
- **Adquirir** - Consultar, tarifar, reservar, cancelar
- **Gerenciar** - Criar, editar, excluir
- **Oferta** - Combinação de voos, tarifa e serviços com preço e validade definidos
- **Reserva (localizador/PNR)** - Registro dos passageiros, voos, serviços e valores, identificado por um código de 6 caracteres
- **Emitir** - Gerar o bilhete de cada passageiro de uma reserva paga
- **Cancelar** - Encerrar uma reserva, ou a participação de passageiros nela, e liberar assentos e serviços
- **Reembolsar** - Devolver o valor pago, total ou parcialmente
- **Serviço auxiliar** - Item vendido além da passagem, como bagagem, assento marcado, Passageiro Desacompanhado ou assistência especial
- **Rota** - Par de aeroportos de origem e destino, identificados por códigos IATA, cada um com seu país
- **Equipamento** - Modelo de aeronave que opera o voo, com sua configuração de assentos
- **Consumidor** - Sistema credenciado (agência, OTA ou integrador) que consome o conteúdo aéreo
- **ADT / CHD / INF** - Siglas de adulto, criança e bebê
- **Taxas** - Taxas e tributos cobrados além da tarifa, como a taxa de embarque
- **Documento de viagem** - Passaporte ou identidade nacional do passageiro, com número, país emissor, nacionalidade e validade
- **País** - Configuração das regras de entrada de um país (código ISO 3166-1 alfa-2): identidades estrangeiras aceitas, validade mínima do documento e exigência de gênero
- **Aviso** - Alerta não bloqueante registrado na reserva ou no passageiro, como a necessidade de autorização de viagem de menor
- **Assistência especial** - Serviço auxiliar gratuito para passageiros com necessidade de assistência, como cadeira de rodas
- **Desistência** - Cancelamento com reembolso integral feito em até 24h após o pagamento (RN22)

## Regras de negócios

- **RN01** - Os tipos de passageiro seguem o padrão tarifário IATA: Bebê (0 a 23 meses), Criança (2 a 11 anos) e Adulto (12 anos ou mais). O tipo tarifário não é a idade legal: regras de maioridade (RN04, RN18, RN28) usam a idade real na data do voo.
- **RN02** - A idade é calculada na data de cada voo. Se o passageiro mudar de faixa durante a viagem, a reserva considera a nova faixa nos trechos seguintes.
- **RN03** - Bebês (INF) não possuem assento marcado.
- **RN04** - Cada bebê deve estar associado a um adulto da reserva com 18 anos ou mais na data do voo, com no máximo um bebê por adulto (ECA, art. 83).
- **RN05** - Criança só pode viajar sozinha caso haja na reserva o serviço auxiliar de Passageiro Desacompanhado.
- **RN06** - Uma reserva aceita no máximo 9 passageiros com assento.
- **RN07** - Em voos internacionais é obrigatório o documento de viagem de todos os passageiros. A identidade só é aceita se todos os países da viagem, fora o país emissor, aceitam a identidade desse país (ex.: Mercosul); senão é exigido passaporte.
- **RN08** - O documento de viagem deve estar válido até a data do último voo da reserva, somada à validade mínima exigida pelo país de destino mais exigente da viagem (padrão 0 meses).
- **RN09** - Ofertas podem ser reservadas até 3h antes do embarque do primeiro voo.
- **RN10** - Cada oferta tem prazo de validade próprio. Após expirar, deve ser buscada ou tarifada novamente.
- **RN11** - O preço deve ser apresentado separado por tipo de passageiro, com tarifa, taxas, serviços auxiliares, total e moeda.
- **RN12** - Cada família tarifária define franquia de bagagem, direito a assento e condições de alteração e reembolso. Toda família garante ao menos 1 volume de bagagem de mão de 10 kg; a bagagem despachada pode ser zero (Res. ANAC 400, art. 14).
- **RN13** - O prazo de emissão de uma reserva segue a regra da família tarifária, com limite máximo de 2h antes do embarque do primeiro voo.
- **RN14** - A emissão só é permitida para reservas com pagamento confirmado. O pagamento deve ser feito até 30min antes do prazo de emissão (RN13), seja o definido pela família tarifária, seja o limite máximo.
- **RN15** - Reservas não pagas no prazo são canceladas automaticamente, liberando assentos e serviços. Reservas com pagamento em confirmação não são canceladas até que ele seja confirmado ou recusado (RN16).
- **RN16** - O sistema tem o prazo máximo de 30min para confirmar um pagamento. Passado esse prazo sem confirmação, o pagamento é considerado recusado.
- **RN17** - No momento da emissão, caso a reserva não tenha o serviço auxiliar de assento marcado, o assento é marcado aleatoriamente, posicionando as crianças próximas de um adulto da reserva e respeitando a RN18.
- **RN18** - Assentos em saída de emergência não podem ser atribuídos a menores de 15 anos na data do voo, a adultos acompanhados de bebê nem a passageiros com assistência especial (RBAC 121, seção 121.585).
- **RN19** - Um assento não pode ser atribuído a mais de um passageiro no mesmo voo.
- **RN20** - O reembolso da tarifa segue as regras da família tarifária, com limite máximo de 2h antes do embarque do primeiro voo da reserva. Fora desse prazo, ou em família não reembolsável, o cancelamento continua permitido e reembolsa só as taxas (RN24).
- **RN21** - Alterações de voo feitas pela companhia dão direito a reacomodação sem custo ou reembolso integral, independentemente do prazo da RN20, quando houver: cancelamento do voo; alteração de horário maior que 30min (doméstico) ou 1h (internacional); alteração avisada com menos de 72h da partida original; atraso maior que 4h; ou mudança de origem ou destino (Res. ANAC 400, arts. 12, 20 e 21). Fora desses casos, o trecho é atualizado e o consumidor só é notificado. Esses limites são fixos no simulador, não configuráveis.
- **RN22** - O cancelamento pedido em até 24h após a confirmação do primeiro pagamento, em reserva criada com 7 dias ou mais de antecedência do primeiro voo, tem reembolso integral (tarifa, taxas e serviços) sem multa, prevalecendo sobre a família tarifária e a RN20 (Res. ANAC 400, art. 11).
- **RN23** - Em alteração ou reembolso voluntário, a soma da multa fixa e do percentual retido nunca ultrapassa o valor da tarifa (Res. ANAC 400, art. 9).
- **RN24** - Taxas dos trechos não utilizados são sempre reembolsadas integralmente, mesmo em família não reembolsável, fora do prazo da família ou após o limite de 2h. A família tarifária só governa o reembolso da tarifa e dos serviços.
- **RN25_REMOVIDA** - Simplificação do simulador: não há controle de embarque, e trechos cujo voo já partiu são considerados utilizados. O cancelamento é permitido enquanto houver trecho não partido; com todos os trechos partidos, a reserva não pode ser cancelada nem reembolsada.
- **RN25** - O reembolso e sua simulação apresentam a composição: tarifa, taxas, serviços, multa e total.
- **RN26** - Erros de grafia no nome ou sobrenome são corrigidos sem custo, inclusive em reserva emitida, com reemissão sem custo dos bilhetes do passageiro. É correção quando a soma das distâncias de edição de nome e sobrenome (sem diferenciar maiúsculas e acentos) é no máximo 3 e a data de nascimento não muda (Res. ANAC 400, art. 8).
- **RN27** - O bilhete é pessoal e intransferível: alteração de nome acima do limite da RN26 é troca de titular e é proibida. O passageiro deve ser cancelado e uma nova reserva feita.
- **RN28** - Menor de 16 anos em voo doméstico, ou de 18 anos em voo internacional, sem passageiro com 18 anos ou mais na reserva, recebe o aviso de autorização de viagem necessária. A reserva é aceita: o simulador não verifica parentesco nem documentos, e a autorização é verificada no embarque (ECA, arts. 83 e 84; Res. CNJ 131/2011 e 295/2019).
- **RN29** - O gênero do passageiro (M, F ou X) é obrigatório quando algum país da viagem o exige, como os EUA (TSA Secure Flight).
- **RN30** - Passageiros podem ser cancelados individualmente, liberando seus assentos, serviços e bilhetes, com as mesmas regras de reembolso aplicadas à parte do passageiro. É recusado o cancelamento que deixe bebê sem adulto de 18 anos ou mais, ou criança sem adulto e sem Passageiro Desacompanhado. Cancelar todos os passageiros cancela a reserva.
- **RN31** - O serviço auxiliar de assistência especial tem sempre preço zero (Res. ANAC 280/2013).
- **RN32** - Todo reembolso deve ser concluído em até 7 dias após sua solicitação. No vencimento, reembolso pendente é concluído automaticamente, salvo quando um cenário simulado o recusar (Res. ANAC 400, art. 29).
- **RN33** - Em cada cabine deve existir ao menos uma família tarifária com reembolso permitido, multa fixa zero e percentual retido de no máximo 5% (Res. ANAC 400).
- **RN34** - Cada consumidor tem um país de venda (padrão Brasil). Para consumidores do Brasil, os preços são sempre em reais (BRL); nos demais países a moeda é livre (CDC, art. 31; Decreto 5.903/2006).

## Requisitos funcionais

### Simulador da companhia
- **RF01** - Consultar rota
- **RF02** - Buscar ofertas de ida, ida e volta e múltiplos trechos, com filtros por data, passageiros, cabine e número de conexões
- **RF03** - Tarifar oferta
- **RF04** - Consultar regras tarifárias da oferta
- **RF05** - Consultar serviços auxiliares
- **RF06** - Adicionar e remover serviços auxiliares da reserva
- **RF07** - Consultar mapa de assento
- **RF08** - Reservar oferta
- **RF09** - Reservar assento
- **RF10** - Consultar reserva, com seus avisos
- **RF11** - Atualizar dados de passageiros e contato da reserva, incluindo documento de viagem, gênero e correção de nome (RN26)
- **RF12** - Alterar voo ou data da reserva, calculando a diferença de valores
- **RF13** - Realizar pagamento
- **RF14** - Emitir reserva
- **RF15** - Cancelar reserva ou passageiros
- **RF16** - Reembolso
- **RF17** - Simular o valor do reembolso antes de confirmá-lo, com sua composição (RN25)
- **RF18** - Notificar o consumidor sobre mudanças na reserva ou no voo

### Ambiente
- **RF19** - Criar oferta
- **RF20** - Gerenciar reserva
- **RF21** - Gerenciar pagamentos e reembolsos
- **RF22** - Gerenciar voos
- **RF23** - Gerenciar rota do voo
- **RF24** - Gerenciar horário do voo
- **RF25** - Gerenciar equipamento do voo
- **RF26** - Gerenciar chaves de acesso dos consumidores, incluindo o país de venda
- **RF27** - Gerenciar tarifas, taxas e famílias tarifárias
- **RF28** - Gerenciar serviços auxiliares, incluindo assistência especial
- **RF29** - Simular cenários, como pagamento recusado, reembolso recusado, voo atrasado ou cancelado, assento esgotado, mudança de preço na tarifação e tempo de resposta maior que 500ms
- **RF30** - Avançar o relógio do sistema para testar prazos e expirações
- **RF31** - Restaurar o ambiente ao estado inicial
- **RF32** - Gerenciar países e suas regras de entrada

## Requisitos não funcionais

- **RNF01** - Funcionalidade - Segurança de acesso - Todos os pontos de acesso do sistema devem ser protegidos e acessados apenas por chaves credenciadas.
- **RNF02** - Funcionalidade - Segurança de acesso - Cada chave acessa somente as próprias reservas, e as chaves de ambiente são separadas das chaves de consumo.
- **RNF03** - Funcionalidade - Segurança de acesso - Dados pessoais, documentos de viagem e dados de pagamento não podem aparecer abertos nos logs. O CVV nunca é persistido nem registrado em log. Apenas dados de pagamento fictícios são aceitos.
- **RNF04** - Funcionalidade - Interoperabilidade - Datas seguem a ISO 8601 com fuso horário, aeroportos e companhias usam códigos IATA, moedas a ISO 4217 e países a ISO 3166-1 alfa-2.
- **RNF05** - Eficiência - Recursos - O sistema pode utilizar no máximo 1 GB de RAM, 15% da CPU (de uma máquina com 2 vCPUs) e 1 GB de armazenamento. Todos os dados fictícios devem ser gerados em tempo real, havendo persistência somente de dados do usuário.
- **RNF06** - Eficiência - Recursos - A geração de dados deve ser determinística: a mesma busca produz os mesmos voos e ofertas, permitindo tarifar e reservar sem persisti-los. Dos voos e ofertas gerados, apenas os dados das reservas são persistidos, e cada reserva é autocontida, sem depender de dados gerados para ser consultada.
- **RNF07** - Eficiência - Recursos - O sistema deve limpar automaticamente dados expirados ou cancelados. Reservas são mantidas por 30 dias após a data do último voo e nunca são apagadas enquanto houver reembolso pendente.
- **RNF08** - Eficiência - Tempo - Todas as requisições devem responder em tempo inferior a 500ms, exceto quando a lentidão for simulada (RF29).
- **RNF09** - Confiabilidade - Maturidade - O sistema deve ter todos os erros mapeados e tratados, sem nenhum caso de panic sem tratamento.
- **RNF10** - Confiabilidade - Tolerância a falhas - Requisições repetidas de reserva, pagamento, emissão e reembolso não podem duplicar a operação (idempotência).
- **RNF11** - Confiabilidade - Recuperabilidade - Todo erro deve ser mapeado, e a mensagem de erro deve retornar a ação que o usuário precisa realizar para se recuperar.
- **RNF12** - Confiabilidade - Recuperabilidade - Todo erro deve ter um código único e estável, e os dados do usuário devem ser preservados após reinicialização.
- **RNF13** - Usabilidade - Adaptabilidade - O sistema deve poder rodar em diversos sistemas operacionais e diferentes máquinas.
- **RNF14** - Usabilidade - Instalabilidade - O sistema deve ser executável com um único comando, como binário único ou contêiner.
- **RNF15** - Manutenibilidade - Analisabilidade - Todo fluxo realizado no sistema deve ter persistência de logs.
- **RNF16** - Manutenibilidade - Analisabilidade - Cada requisição deve ter um identificador de correlação presente na resposta e nos logs, com política de retenção para limitar o uso de disco.
- **RNF17** - Manutenibilidade - Estabilidade - Toda alteração de uma reserva não deve afetar outra, e alterações no código de um fluxo não devem causar regressão nos outros.
- **RNF18** - Manutenibilidade - Testabilidade - Para todo estado do sistema deve ser possível configurar o ambiente para testar todos os fluxos possíveis.
- **RNF19** - Manutenibilidade - Modificabilidade - Todos os endpoints e estados devem ser documentados.
- **RNF20** - Manutenibilidade - Modificabilidade - A API deve ser versionada e descrita em OpenAPI.

## Fora do escopo

- Cabotagem: o simulador tem uma só companhia.
- Controle de embarque: trechos com voo já partido são considerados utilizados (RN25_REMOVIDA).
- Cancelamento ou reembolso por trecho.
- Verificação de parentesco e de documentos de autorização de viagem de menores (RN28).
- Desconto de acompanhante de passageiro com necessidade de assistência especial (Res. ANAC 280/2013).
- Assistência material em atrasos e cancelamentos (comunicação, alimentação e hospedagem).
- Preterição de embarque (overbooking): o simulador não vende acima da capacidade.
- Compensação financeira por atraso, cancelamento ou preterição.
- Crédito como forma de reembolso.
