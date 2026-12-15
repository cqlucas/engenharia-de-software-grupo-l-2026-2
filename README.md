# Sistema de Gestão de Trabalhos Fotográficos — Grupo L

Repositório do projeto desenvolvido para a disciplina de **Engenharia de Software (UFRJ)**. O objetivo do projeto é conceber, especificar e documentar um sistema web voltado à organização da rotina de trabalho de uma fotógrafa autônoma, reunindo clientes, agenda de sessões e eventos, controle de pagamentos e acompanhamento de entregas em um único ambiente.

## Links do Projeto

* **Página do Projeto (GitHub Pages):** [https://cqlucas.github.io/engenharia-de-software-grupo-l-2026-2/](https://cqlucas.github.io/engenharia-de-software-grupo-l-2026-2/)
* **Repositório no GitHub:** [https://github.com/cqlucas/engenharia-de-software-grupo-l-2026-2](https://github.com/cqlucas/engenharia-de-software-grupo-l-2026-2)
* **Planilha de Partes Interessadas e Histórias do Usuário:** [Abrir no Google Sheets](https://docs.google.com/spreadsheets/d/1FKDRke9z8a0UcQOyolcHBr6Yum226rRualR6bkO1TUU/edit)

---

## Membros do Grupo L

* **Lucas Cordeiro Quirino**
* **Gabriel da Silva Lomenha**
* **Felipe Cassano Antunes**
* **Miguel Azevedo**

---

## Proposta Inicial Informal

O sistema será utilizado por uma fotógrafa para organizar as atividades relacionadas ao seu trabalho, principalmente o atendimento aos clientes, o agendamento de sessões e eventos, o acompanhamento de pagamentos e o controle da entrega das fotografias.

A fotógrafa atende diferentes clientes e realiza diversos tipos de sessões, como ensaios individuais, casais, famílias, aniversários, casamentos e outros eventos. Para cada cliente, é necessário manter informações básicas e um histórico dos serviços realizados. No dia a dia, a fotógrafa precisa organizar sua agenda para saber quais sessões e eventos estão marcados, suas respectivas datas, horários e locais. Também é importante ter informações sobre o serviço contratado e possíveis observações relacionadas a cada trabalho.

Além da agenda, existe a necessidade de acompanhar os pagamentos dos clientes. Cada serviço possui um valor contratado e pode ter pagamentos realizados em diferentes momentos. A fotógrafa precisa saber quais valores já foram pagos e quais ainda estão pendentes. Após realizar uma sessão ou evento, começa o processo de tratamento e entrega das fotografias. Cada trabalho possui um prazo combinado com o cliente, sendo necessário acompanhar quais trabalhos ainda estão em produção, quais estão próximos da entrega e quais já foram concluídos.

Dessa forma, o sistema deverá atender às principais necessidades da rotina da fotógrafa, reunindo as informações de clientes, sessões, eventos, pagamentos e entregas em um único ambiente. O objetivo é facilitar a organização dos trabalhos e permitir que a fotógrafa tenha uma visão clara de suas atividades e compromissos.

---

## Análise do Valor Entregue (Pirâmides de Valor B2B e B2C)

Para avaliar o valor entregue pelo sistema, aplicamos as **Pirâmides de Elementos de Valor** propostas por Almquist et al. (Bain & Company / *Harvard Business Review*) tanto sob a perspectiva **B2B** quanto sob a perspectiva **B2C**:

* **Perspectiva B2B (*Business-to-Business*):** é a lente principal do produto, pois a fotógrafa opera como profissional autônoma / microempreendedora que utiliza o software como ferramenta de gestão para sustentar sua operação comercial.
* **Perspectiva B2C (*Business-to-Consumer*):** complementa a análise sob dois ângulos — o uso individual da ferramenta pela própria fotógrafa no dia a dia (onde decisão de uso e experiência pessoal coincidem) e o valor percebido indiretamente pelo cliente final (casais, famílias e contratantes) em decorrência de um serviço pontual e bem organizado.

### 1. Análise pela Pirâmide de Valor B2B

| Nível da Pirâmide | Categoria | Elemento de Valor | Por que foi escolhido |
| :--- | :--- | :--- | :--- |
| **Requisitos Básicos (*Table Stakes*)** | Essenciais | **Atender especificações** | O sistema cobre de forma direta as quatro demandas centrais do negócio: clientes, agenda, pagamentos e controle de entregas. |
| **Requisitos Básicos (*Table Stakes*)** | Essenciais | **Preço aceitável** | Por ter escopo enxuto e focado no essencial (sem custos pesados de armazenamento de galerias ou integrações bancárias na v1.0), mantém viabilidade financeira para uma profissional autônoma. |
| **Funcional** | Econômico | **Melhoria de receita** | Ao evidenciar valores contratados, sinais e saldos pendentes, reduz perdas financeiras por esquecimento de cobranças e evita perda de sessões por desorganização de agenda. |
| **Funcional** | Desempenho | **Qualidade do produto** | Garante cálculo consistente de saldos financeiros, verificação de conflitos de horário e preservação do histórico de clientes sem exclusão acidental de dados. |
| **Facilidade de Fazer Negócios** | Produtividade | **Economia de tempo** | Elimina a busca manual em conversas de WhatsApp, cadernos e planilhas separadas para conferir datas, locais, valores pagos ou prazos de entrega. |
| **Facilidade de Fazer Negócios** | Produtividade | **Redução de esforço** | Centraliza os registros e atualiza automaticamente o saldo pendente e os alertas de prazos próximos do vencimento. |
| **Facilidade de Fazer Negócios** | Produtividade | **Informação e Transparência** | Oferece uma visão consolidada e imediata dos compromissos futuros, do que já foi recebido, do que falta receber e do status de cada entrega. |
| **Facilidade de Fazer Negócios** | Operacional | **Organização e Simplificação** | Estrutura toda a rotina profissional em fluxos diretos e previsíveis, substituindo controles informais fragmentados. |
| **Facilidade de Fazer Negócios** | Operacional | **Integração** | Conecta em um mesmo ambiente o cadastro do cliente, o agendamento da sessão, os lançamentos financeiros vinculados e o prazo de pós-produção. |
| **Facilidade de Fazer Negócios** | Estratégico | **Redução de risco** | Minimiza erros críticos do negócio, como marcar dois eventos no mesmo horário, atrasar a entrega de um casamento ou perder o controle de parcelas recebidas. |
| **Individual** | Carreira | **Garantia de reputação** | Cumprir prazos combinados, manter comunicação clara sobre pagamentos e não falhar em compromissos protege diretamente a reputação profissional da fotógrafa no mercado. |
| **Individual** | Pessoal | **Redução de ansiedade** | Retira da memória da profissional a carga de lembrar múltiplos prazos, locais e saldos simultâneos, trazendo segurança operacional à rotina. |

*Nota sobre o topo da pirâmide B2B:* elementos do nível **Inspiracional** (*Propósito, Visão, Responsabilidade Social*) não são o foco direto desta primeira versão, uma vez que o software resolve dores eminentemente operacionais, financeiras e de confiabilidade.

---

### 2. Análise pela Pirâmide de Valor B2C

| Nível da Pirâmide | Elemento de Valor | Por que foi escolhido |
| :--- | :--- | :--- |
| **Funcional** | **Organiza** | Reúne dados de clientes, sessões, eventos, pagamentos e entregas em um só lugar, substituindo anotações dispersas. |
| **Funcional** | **Economiza tempo** | Permite localizar rapidamente qualquer cliente, consultar a agenda por período e verificar pendências em poucos cliques. |
| **Funcional** | **Reduz esforço** | Automatiza o acompanhamento de saldos parciais/pendentes e destaca quais trabalhos exigem prioridade no tratamento. |
| **Funcional** | **Simplifica** | Transforma um controle manual sujeito a falhas em um fluxo único e objetivo do agendamento à entrega final. |
| **Funcional** | **Evita aborrecimentos** | Previne situações desgastantes como choques de horário, confusão sobre quanto já foi pago ou desencontros quanto ao local e observações do ensaio. |
| **Funcional** | **Integra** | Mantém o histórico completo de cada cliente ligado às suas sessões, pagamentos e entregas, sem necessidade de cruzar informações entre ferramentas distintas. |
| **Funcional** | **Informa** | Mantém sempre visíveis as informações essenciais de cada serviço, prazos combinados e pendências financeiras. |
| **Funcional** | **Reduz risco** | Diminui a chance de esquecer uma entrega combinada ou cometer erros no fechamento financeiro com o cliente. |
| **Emocional** | **Reduz ansiedade** | Proporciona tranquilidade à fotógrafa no acompanhamento diário e, indiretamente, transmite confiança e segurança aos clientes finais (noivos, famílias e contratantes) quanto ao cumprimento do serviço contratado. |

*Nota sobre os níveis superiores da pirâmide B2C:* os níveis **Mudança de Vida** e **Impacto Social** não se aplicam diretamente ao produto, pois seu papel não é promover autorrealização ou causas sociais, mas entregar eficiência prática, organização e previsibilidade na rotina de trabalho.

---

## Estrutura do Repositório

```text
.
├── README.md        # Documentação principal do repositório, proposta informal, análise de valor e links
└── docs/
    ├── index.html   # Página estática publicada via GitHub Pages (github.io)
    └── ...          # Documentos e artefatos do projeto (escopo, EAP, casos de uso, cronograma, orçamento, etc.)
```
