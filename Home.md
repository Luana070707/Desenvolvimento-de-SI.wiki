# Sumário
---
### TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso
---

- [[Introdução]](#introducao)
- [[Oportunidade percebida]](#oportunidade-percebida)
- [[Justificativa]](#justificativa)
- [[Descrição do Produto]](#descricao-do-produto)
- [[Clientes, Usuários e Demais Envolvidos]](#clientes-usuarios-e-demais-envolvidos)
- [[Critérios de Qualidade]](#criterios-de-qualidade)
- [[Especificação dos Casos de Uso]](#especificacao-dos-casos-de-uso)
- [[Resumo dos Casos de Uso]](#resumo-dos-casos-de-uso)
- [[Descrição de 1 Caso de Uso Crítico de Forma Completa]](#Descrição-de-1-Caso-de-Uso-Crítico-de-Forma-Completa)
- [[Diagrama de Caso de Uso]](#diagrama-de-caso-de-uso)

---
### TG2 - Modelagem de negócio e prototipação
---
- [[Modelagem de Domínio]](#Modelagem-de-Domínio)
- [[Diagrama de Domínio]](#Diagrama-de-Domínio)
- [[Padrões de Análise na Modelagem]](#Padrões-de-Análise-na-Modelagem)
- [[Análise das Classes e Atributos]](#Análise-das-Classes-e-Atributos)
- [[Análise dos Relacionamentos]](#Análise-dos-Relacionamentos)
- [[Prototipação]](#Prototipação)
---
### TG3 - Levantamento e especificação de requisitos
---
- [[Requisitos e Regras de Negócio]](#Requisitos-e-Regras-de-Negócio)
- [[Requisitos Funcionais]](#Requisitos-Funcionais)
- [[Requisitos Não Funcionais]](#Requisitos-Não-Funcionais)
- [[Regras de Negócio]](#Regras-de-Negócio)

## 1. Introdução

O crescimento do uso de **computação em nuvem** tem impulsionado a digitalização de serviços em diversos setores, desde pequenas empresas até corporações globais. No entanto, a complexidade dos sistemas em nuvem também trouxe desafios significativos para o **monitoramento do desempenho, disponibilidade e segurança** das aplicações.

Pensando nisso, o **Monitoramento de Serviços em Nuvem** surge como uma solução essencial para empresas que desejam garantir a qualidade de suas aplicações e prevenir problemas que possam afetar sua operação e a satisfação dos clientes.

Nosso sistema visa fornecer **um ambiente integrado de monitoramento**, que permita aos desenvolvedores e equipes de TI acompanhar o consumo de recursos computacionais, verificar a performance de suas aplicações em tempo real e receber alertas automáticos quando algum problema for detectado.

---

## 2. Oportunidade Percebida

A confiabilidade dos serviços em nuvem é fundamental para a continuidade dos negócios que dependem desses recursos. **Muitas empresas enfrentam dificuldades em monitorar suas aplicações, somente percebendo falhas quando já impactaram os usuários finais**. Essa falta de visibilidade pode resultar em perda de receita, danos à reputação e até mesmo falhas de segurança.

De acordo com relatórios do setor, **mais de 70% das falhas em aplicações na nuvem poderiam ser evitadas se houvesse um monitoramento eficaz**. Além disso, o alto consumo de recursos pode gerar custos inesperados para as empresas, tornando essencial o uso de ferramentas que permitam uma gestão mais eficiente.

O **Monitoramento de Serviços em Nuvem** tem como objetivo solucionar essa lacuna, oferecendo uma plataforma intuitiva e eficaz para rastrear e analisar o desempenho dos sistemas, garantindo maior previsibilidade e controle.

---

## 3. Justificativa

A necessidade de um monitoramento eficiente em serviços de computação em nuvem cresce à medida que mais organizações migram suas aplicações e infraestruturas para essa tecnologia. A ausência de um controle eficaz pode resultar em:

- **Interrupções inesperadas** que afetam a experiência do usuário final;
- **Gastos excessivos** com recursos computacionais não otimizados;
- **Vulnerabilidades de segurança** que podem expor dados sensíveis;
- **Dificuldade na identificação de gargalos de desempenho**.

Portanto, um sistema como a **Cloud** se torna essencial para auxiliar empresas na **prevenção de falhas, otimização de recursos e manutenção da segurança operacional**.

---

## 4. Descrição do Produto

O **Monitoramento de Serviços em Nuvem** será uma **plataforma online** compatível com dispositivos **desktop e mobile**. Entre suas principais funcionalidades, destacam-se:

- **Monitoramento em tempo real** de consumo de CPU, memória RAM, armazenamento e latência de serviços em nuvem;
- **Alertas automáticos** sempre que houver anomalias nos serviços monitorados;
- **Geração de relatórios detalhados**, incluindo históricos de desempenho e métricas;
- **Interface intuitiva** para que usuários possam configurar e acessar informações de maneira fácil e objetiva;
- **Recomendações baseadas em IA**, sugerindo otimizações de desempenho e redução de custos.

---

## 5. Clientes, Usuários e Demais Envolvidos

### **Clientes principais:**
- Empresas que utilizam computação em nuvem para hospedar aplicações e serviços;
- Times de DevOps e gestores de infraestrutura de TI;
- Desenvolvedores independentes e startups tecnológicas.

### **Usuários:**
- Engenheiros de software e administradores de sistemas;
- Analistas de infraestrutura e segurança da informação;
- Pequenos empreendedores que utilizam cloud computing.

### **Demais envolvidos:**
- Provedores de serviços de nuvem (AWS, Binario Cloud, Google Cloud);
- Equipes de suporte técnico e manutenção do sistema.

---

## 6. Critérios de Qualidade

O desenvolvimento da **Cloud** seguirá os seguintes **padrões de qualidade**:

- **Disponibilidade:** O sistema deve estar acessível 24/7;
- **Escalabilidade:** Suporte a vários serviços sem comprometer a performance;
- **Segurança:** Proteção contra acessos não autorizados e vazamento de dados;
- **Usabilidade:** Interface clara e intuitiva;
- **Eficiência:** Processamento otimizado para gerar alertas e relatórios em tempo real.

---

## 7. Especificação dos Casos de Uso

**Casos de uso principais:**
- Configurar monitoramento de serviços;
- Consultar métricas em tempo real;
- Gerar relatórios e análises;
- Receber alertas automáticos.

![Captura de tela 2025-03-17 030956](https://github.com/user-attachments/assets/a5889c9c-3104-43d7-9499-50d20e5a09f6)

![Captura de tela 2025-03-17 031057](https://github.com/user-attachments/assets/7274c05c-ab6f-4b7a-b4f5-0b0f46aafa4e)

![Captura de tela 2025-03-17 031206](https://github.com/user-attachments/assets/05a3ae3b-2b9c-4f52-9306-a56fccf7bf36)


---
## 8. Resumo dos Casos de Uso

- Configurar Monitoramento de Serviços
O ator configura os serviços e as métricas que serão monitoradas, garantindo que o sistema esteja constantemente monitorando os aspectos essenciais das aplicações. Ele define quais recursos (CPU, memória, latência) e serviços serão acompanhados.

- Consultar Métricas em Tempo Real
O ator visualiza as métricas atualizadas em tempo real, como a utilização de CPU, memória e tempo de resposta. Esse caso de uso permite que os usuários acompanhem o status e a performance das aplicações em tempo real.

- Gerar Relatórios e Análises
O ator gera relatórios detalhados sobre o desempenho das aplicações ao longo do tempo. Esses relatórios podem incluir dados sobre a utilização de recursos, eficiência e histórico de falhas, permitindo análises para otimização contínua.

- Receber Alertas Automáticos
O sistema envia alertas automáticos ao ator caso algum serviço ou métrica ultrapasse os limites definidos. Isso permite que ações corretivas sejam tomadas rapidamente para evitar falhas ou quedas no desempenho da aplicação.
---

## 9. Descrição de 1 Caso de Uso Crítico de Forma Completa

   **Descrição:**
Esse caso de uso permite que o sistema notifique os usuários sempre que uma aplicação monitorada ultrapassar limites críticos, garantindo que problemas sejam resolvidos rapidamente.


  **Fluxo Principal:**

1. O sistema coleta métricas da aplicação monitorada.
2. O sistema compara as métricas com os limites configurados.
3. Se um valor crítico for detectado, o sistema gera um alerta.
4. O usuário recebe a notificação por e-mail ou outro canal configurado.

  **Fluxo Alternativo:**

* Se não houver falhas detectadas, o sistema continua monitorando normalmente, sem gerar alertas. 

  **Pré-condições:** 

* O usuário deve ter configurado um serviço para ser monitorado.
* O sistema deve estar coletando métricas corretamente.

  **Pós-condições:**

* O usuário é informado sobre o problema e pode agir rapidamente


## 10. Diagrama de Caso de Uso UML

![Design sem nome (5)](https://github.com/user-attachments/assets/6c8ae951-2642-4b02-ac79-e123f7c17046)


---
## 11. Modelagem de Domínio
A modelagem visa garantir a integração eficiente entre os processos, facilitando a gestão de informações e operações diárias da empresa, como a atualização de inventário, controle de vendas e relacionamento com clientes.

---
## 12. Diagrama de Domínio

![diagrama_classes_monitoramento_detalhado](https://github.com/user-attachments/assets/808dda32-de6b-48b4-8c26-9ef902e446a1)
---
## 13. Padrões de Análise na Modelagem

**1. Listas de Categorias**

- Serviço: Representa as aplicações ou processos que estão sendo monitorados na nuvem.
- Usuário: Quem interage com o sistema, como administradores, desenvolvedores e analistas.
- Recurso Computacional: Os recursos da infraestrutura de nuvem, como CPU, memória RAM, armazenamento, que são monitorados em tempo real.
- Alerta: Notificações geradas quando algum limite ou anomalia é detectada no desempenho ou consumo de recursos.

**2. Análise de Frases Nominais**

- Monitoramento: Pode incluir atributos como tipo de recurso (CPU, memória), status (ativo, inativo), intervalo de verificação (ex: a cada 5 minutos).
- Relatório: Atributos como período de tempo (ex: diário, semanal), métricas coletadas (ex: uso de CPU, latência), tipo de relatório (desempenho, alertas).
- Configuração: Atributos que permitem personalizar o sistema, como limites de alertas (ex: 90% de uso de CPU) e frequência de monitoramento (ex: 1 minuto).

**3. Reuso de Modelos Existentes**

- Modelo de Serviço: Servir de base para a representação das aplicações na nuvem.
- Modelo de Alertas: Que pode incluir integrações com sistemas de notificação (e-mail, SMS) e categorização de alertas (baixo, médio, alto).
- Modelo de Histórico de Métricas: Manter um histórico de desempenho e recursos para permitir análises futuras e tendências.

---

## 14. Análise das Classes e Atributos

**Classe: Usuário**
**Atributos:**

- ID (identificador único do usuário)
- Nome (nome completo)
- Email (para notificações e login)
- Senha (para autenticação)
- Função (exemplo: administrador, desenvolvedor, analista)
Descrição: O usuário é qualquer pessoa que interaja com o sistema. Ele pode ser um administrador, que configura o sistema, ou um desenvolvedor que monitora os recursos.

**Classe: Serviço**
**Atributos:**

- ID (identificador único do serviço)
- Nome (nome do serviço monitorado)
- Status (ativo, inativo)
- Data de Criação (quando o serviço foi configurado no sistema)
- Tipo (exemplo: aplicação web, banco de dados)
Descrição: Representa os serviços em nuvem que estão sendo monitorados. Cada serviço pode ter um status e ser associado a recursos computacionais.

**Classe: Recurso Computacional**
**Atributos:**

- ID (identificador único do recurso)
- Tipo (CPU, memória, armazenamento)
- Valor Atual (percentual de utilização)
- Limite (limite máximo para alerta)
-Descrição: Representa os recursos que são monitorados para verificar se estão dentro dos parâmetros normais de desempenho (ex: uso de CPU ou memória).

**Classe: Alerta**
**Atributos:**

- ID (identificador único do alerta)
- Tipo (exemplo: alto uso de CPU, falha de rede)
- Mensagem (descrição do que está acontecendo)
- Data de Geração (momento em que o alerta foi disparado)
- Descrição: Cada alerta é disparado quando um parâmetro monitorado atinge um limite crítico. Esse alerta pode ser enviado por e-mail, SMS ou apresentado no painel do usuário.

**Classe: Relatório**
**Atributos:**

- ID (identificador único do relatório)
- Período (ex: diário, semanal)
- Métricas (dados coletados, como uso de CPU, latência)
- Tipo de Relatório (desempenho, alertas)
- Data de Geração (quando o relatório foi criado)
- Descrição: Relatórios são gerados para análise histórica e para acompanhar a performance dos serviços ao longo do tempo.
---

## 15. Análise dos Relacionamentos

**1. Usuário Serviço:**
Relacionamento: Um usuário pode monitorar vários serviços, e cada serviço pode ser monitorado por vários usuários (relacionamento m:n).
Exemplo: O administrador pode monitorar todos os serviços de uma empresa, enquanto um desenvolvedor pode monitorar apenas um serviço específico.

**2. Serviço Recurso Computacional:**
Relacionamento: Um serviço pode ter vários recursos computacionais associados (CPU, memória, etc.), mas cada recurso pertence a um único serviço (relacionamento 1:n).
Exemplo: O serviço de um servidor web pode ter associados recursos como CPU e memória, enquanto um banco de dados pode ter armazenamento como recurso.

**3. Serviço Alerta:**
Relacionamento: Um serviço pode gerar múltiplos alertas ao longo do tempo (relacionamento 1:n).
Exemplo: Se um serviço atingir um limite crítico de memória ou CPU, um alerta será gerado, e ele poderá ser monitorado pelo usuário.

**4. Usuário Relatório:**
Relacionamento: Um usuário pode gerar múltiplos relatórios, mas cada relatório é gerado para um usuário específico (relacionamento 1:n).
Exemplo: O administrador pode solicitar relatórios diários para todos os serviços ou específicos para algum serviço monitorado.

---

## 16. Prototipação
![Story para instagram celular disponível moderno azul](https://github.com/user-attachments/assets/7bb76697-d56b-420c-8207-63c96cf8dffd)
---
---
![Story para instagram celular disponível moderno azul (2)](https://github.com/user-attachments/assets/cd627033-aa72-49be-8f90-e527482f9b16)
---

---
## **Imagem do Dashboard do sistema, após métricas feitas no serviço do cliente em questão.**
 
![Peach Minimalist New Stock Online Notebook Mockup Instagram Post](https://github.com/user-attachments/assets/be46dd26-1d8e-4013-b2af-982bc44f8630)
---



