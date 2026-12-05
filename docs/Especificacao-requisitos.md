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
- **Cancelar** - Encerrar uma reserva e liberar assentos e serviços
- **Reembolsar** - Devolver o valor pago, total ou parcialmente
- **Serviço auxiliar** - Item vendido além da passagem, como bagagem, assento marcado ou Passageiro Desacompanhado
- **Rota** - Par de aeroportos de origem e destino, identificados por códigos IATA
- **Equipamento** - Modelo de aeronave que opera o voo, com sua configuração de assentos
- **Consumidor** - Sistema credenciado (agência, OTA ou integrador) que consome o conteúdo aéreo
- **ADT / CHD / INF** - Siglas de adulto, criança e bebê

## Regras de negócios

- **RN01** - Idades de passageiros seguem o padrão IATA: Bebê (0 a 23 meses), Criança (2 a 11 anos) e Adulto (12 anos ou mais).
- **RN02** - A idade é calculada na data de cada voo. Se o passageiro mudar de faixa durante a viagem, a reserva considera a nova faixa nos trechos seguintes.
- **RN03** - Bebês (INF) não possuem assento marcado.
- **RN04** - Cada bebê deve estar associado a um adulto da reserva, com no máximo um bebê por adulto.
- **RN05** - Criança só pode viajar sozinha caso haja na reserva o serviço auxiliar de Passageiro Desacompanhado.
- **RN06** - Uma reserva aceita no máximo 9 passageiros com assento.
- **RN07** - Em voos internacionais é obrigatória a inclusão do passaporte de todos os passageiros.
- **RN08** - O passaporte deve estar válido até a data do último voo da reserva.
- **RN09** - Ofertas podem ser reservadas até 2h30min antes do embarque do primeiro voo.
- **RN10** - Cada oferta tem prazo de validade próprio. Após expirar, deve ser buscada ou tarifada novamente.
- **RN11** - *(Sugestão)* O preço deve ser apresentado separado por tipo de passageiro, com tarifa, taxas, serviços auxiliares, total e moeda.
- **RN12** - *(Sugestão)* Cada família tarifária define franquia de bagagem, direito a assento e condições de alteração e reembolso.
- **RN13** - Tempo de vida de uma reserva é de 2h antes do embarque do primeiro voo.
- **RN14** - Reservas devem ser pagas até 2h antes do embarque do primeiro voo.
- **RN15** - Reservas não pagas no prazo são canceladas automaticamente, liberando assentos e serviços.
- **RN16** - A emissão só é permitida para reservas com pagamento confirmado.
- **RN17** - No momento da emissão, caso a reserva não tenha o serviço auxiliar de assento marcado, o assento é marcado aleatoriamente, posicionando as crianças próximas de um adulto da reserva.
- **RN18** - Assentos em saída de emergência não podem ser atribuídos a crianças nem a adultos acompanhados de bebê.
- **RN19** - Um assento não pode ser atribuído a mais de um passageiro no mesmo voo.
- **RN20** - Reservas podem ser reembolsadas até 2h após o pagamento, tendo como limite máximo 2h antes do embarque do primeiro voo.
- **RN21** - Alterações ou cancelamentos de voo feitos pela companhia dão direito a reacomodação ou reembolso integral, independentemente do prazo da RN20.

## Requisitos funcionais

### Simulador da companhia
- **RF01** - Consultar rota
- **RF02** - Buscar ofertas
- **RF03** - Buscar ofertas de ida, ida e volta e múltiplos trechos, com filtros por data, passageiros, cabine e número de conexões
- **RF04** - Tarifar oferta
- **RF05** - Consultar regras tarifárias da oferta
- **RF06** - Consultar serviços auxiliares
- **RF07** - Adicionar e remover serviços auxiliares da reserva
- **RF08** - Consultar mapa de assento
- **RF09** - Reservar oferta
- **RF10** - Reservar assento
- **RF11** - Consultar reserva
- **RF12** - Atualizar dados de passageiros e contato da reserva
- **RF13** - Alterar voo ou data da reserva, calculando a diferença de valores
- **RF14** - Realizar pagamento
- **RF15** - Emitir reserva
- **RF16** - Cancelar reserva
- **RF17** - Reembolso
- **RF18** - Simular o valor do reembolso antes de confirmá-lo
- **RF19** - Notificar o consumidor sobre mudanças na reserva ou no voo

### Ambiente
- **RF20** - Criar oferta
- **RF21** - Gerenciar reserva
- **RF22** - Gerenciar pagamentos
- **RF23** - Gerenciar voos
- **RF24** - Gerenciar rota do voo
- **RF25** - Gerenciar horário do voo
- **RF26** - Gerenciar equipamento do voo
- **RF27** - Gerenciar chaves de acesso dos consumidores
- **RF28** - Gerenciar tarifas, taxas e famílias tarifárias
- **RF29** - Gerenciar serviços auxiliares
- **RF30** - Simular cenários, como pagamento recusado, voo atrasado ou cancelado, assento esgotado, mudança de preço na tarifação e lentidão
- **RF31** - Avançar o relógio do sistema para testar prazos e expirações
- **RF32** - Restaurar o ambiente ao estado inicial

## Requisitos não funcionais

- **RNF01** - Funcionalidade - Segurança de acesso - Todos os pontos de acesso do sistema devem ser protegidos e acessados apenas por chaves credenciadas.
- **RNF02** - Funcionalidade - Segurança de acesso - Cada chave acessa somente as próprias reservas, e as chaves de ambiente são separadas das chaves de consumo.
- **RNF03** - Funcionalidade - Segurança de acesso - Dados pessoais, passaportes e dados de pagamento não podem aparecer abertos nos logs. Apenas dados de pagamento fictícios são aceitos.
- **RNF04** - Funcionalidade - Interoperabilidade - Datas seguem a ISO 8601 com fuso horário, e aeroportos, companhias e moedas usam códigos IATA e ISO 4217.
- **RNF05** - Eficiência - Recursos - O sistema deve gastar o mínimo possível de memória RAM, CPU e disco. Todos os dados fictícios devem ser gerados em tempo real, havendo persistência somente de dados do usuário.
- **RNF06** - Eficiência - Recursos - A geração de dados deve ser determinística: a mesma busca produz os mesmos voos e ofertas, permitindo tarifar e reservar sem persisti-los.
- **RNF07** - Eficiência - Tempo - Todas as requisições devem responder em tempo inferior a 500ms.
- **RNF08** - Confiabilidade - Maturidade - O sistema deve tratar qualquer possibilidade de erro de código.
- **RNF09** - Confiabilidade - Tolerância a falhas - Requisições repetidas de reserva, pagamento, emissão e reembolso não podem duplicar a operação (idempotência).
- **RNF10** - Confiabilidade - Recuperabilidade - Todo erro deve ser mapeado, e a mensagem de erro deve retornar a ação que o usuário precisa realizar para se recuperar.
- **RNF11** - Confiabilidade - Recuperabilidade - Todo erro deve ter um código único e estável, e os dados do usuário devem ser preservados após reinicialização.
- **RNF12** - Usabilidade - Adaptabilidade - O sistema deve poder rodar em diversos sistemas operacionais e diferentes máquinas.
- **RNF13** - Usabilidade - Instalabilidade - O sistema deve ser executável com um único comando, como binário único ou contêiner.
- **RNF14** - Manutenibilidade - Analisabilidade - Todo fluxo realizado no sistema deve ter persistência de logs.
- **RNF15** - Manutenibilidade - Analisabilidade - Cada requisição deve ter um identificador de correlação presente na resposta e nos logs, com política de retenção para limitar o uso de disco.
- **RNF16** - Manutenibilidade - Estabilidade - Toda alteração de uma reserva não deve afetar outra, e alterações no código de um fluxo não devem causar regressão nos outros.
- **RNF17** - Manutenibilidade - Testabilidade - Para todo estado do sistema deve ser possível configurar o ambiente para testar todos os fluxos possíveis.
- **RNF18** - Manutenibilidade - Modificabilidade - Todos os endpoints e estados devem ser documentados.
- **RNF19** - Manutenibilidade - Modificabilidade - A API deve ser versionada e descrita em OpenAPI.
