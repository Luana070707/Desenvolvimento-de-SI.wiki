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
- [[Especificação Suplementar]](#Especificação-Suplementar)
- [[Requisitos Funcionais]](#Requisitos-Funcionais)
- [[Requisitos Não Funcionais]](#Requisitos-Não-Funcionais)
- [[Regras de Negócio]](#Regras-de-Negócio)
---
### TG4 - Modelos de interação com aplicação de padrões GRASP
---
- [[Diagrama de Sequência]](#Diagrama-de-Sequência)
- [[Padrões GRASP utilizados no Diagrama]](#Padrões-GRASP-utilizados-no-Diagrama)
- [[Criador]](#Criador)
- [[Especialista na Informação]](#Especialista-na-Informação)
- [[Acoplamento Baixo]](#Acoplamento-Baixo)
- [[Controlador]](#Controlador)
- [[Coesão Alta]](#Coesão-Alta)
- [[Fabricação]](#Fabricação)
- [[Indireção]](#Indireção)
---
### TG5 - Modularização - Diagrama de componentes
---
- [[Diagrama de Componentes]](#Diagrama-de-Componentes)
- [[Descrição do Diagrama]](#Descrição-do-Diagrama)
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
## 17. Levantamento de Requisitos

- O levantamento de requisitos foi realizado com base no projeto, incluindo o cenário de negócio, concepção do sistema e modelagem de domínio. Além disso, foi feita uma coleta , garantindo que os principais requisitos fossem identificados e documentados de forma alinhada às necessidades do sistema.

**Metodologia Utilizada:**
- Classificação dos requisitos em funcionais, não funcionais e regras de negócio.
---
## 18. Especificação  Suplementar: 
![Captura de tela 2025-03-30 230358](https://github.com/user-attachments/assets/1f0ad587-1a7f-40ed-8d91-9f3ae796ecae)
---
## Introdução: 

Este documento reúne todos os requisitos do sistema de Monitoramento de Serviços Cloud que não foram detalhados nos casos de uso.

---
## Segurança: 
- Todo acesso ao sistema requer autenticação por meio de credenciais seguras.
- O sistema deve suportar autenticação para administradores e usuários privilegiados.
- As senhas devem seguir um padrão de segurança robusto (mínimo de 12 caracteres, incluindo letras, números e caracteres especiais).
- Logs de auditoria devem ser armazenados por pelo menos 6 meses e estarem acessíveis para revisão.
- Conexões devem ser protegidas com criptografia. 
---

## Usabilidade: 

## Fatores Humanos
- A interface deve ser responsiva, garantindo uma boa experiência em diferentes dispositivos 
- As cores utilizadas na interface devem atender a padrões de acessibilidade, evitando combinações que dificultem a leitura.
- Alertas e notificações devem ser apresentados de forma clara, com opções de personalização de recebimento.

## Facilidade de Uso
- Os dashboards e relatórios devem ser intuitivos e de fácil configuração pelo usuário.
- O sistema deve permitir a personalização de alertas de monitoramento com base em métricas predefinidas.
- O tempo de resposta das interfaces deve ser inferior a 2 segundos para a maioria das operações usuais.
---
## Confiabilidade

## Facilidade de Recuperação
- Em caso de falha de comunicação com provedores cloud, o sistema deve armazenar os dados temporariamente e reprocessar quando a conexão for restabelecida.
- Deve haver suporte a redundância de servidores para garantir a disponibilidade dos serviços monitorados.
- Logs de falhas devem ser registrados e disponibilizados para análise por administradores.
---
## Desempenho
- O sistema deve ser capaz de processar e exibir métricas de monitoramento em tempo real com um atraso máximo de 5 segundos.
- As consultas e visualizações de dados históricos devem ser carregadas em no máximo 3 segundos.
- O tempo médio de envio de alertas deve ser inferior a 1 minuto após a detecção de um problema.
---
## Escalabilidade
- O sistema deve suportar um crescimento de 30% na quantidade de serviços monitorados sem degradação perceptível de desempenho.
- A arquitetura deve permitir a adição de novos módulos de monitoramento sem impactar a operação corrente.
- Deve suportar integração com APIs de terceiros, permitindo expansão conforme necessidade.
---

---
## 19. Requisitos Funcionais: 
Os requisitos funcionais definem as principais funcionalidades que o sistema deve oferecer para atender às necessidades dos usuários.

**1. Cadastro de Usuário**
- O sistema deve permitir que novos usuários realizem cadastro fornecendo nome, e-mail e senha.
- O sistema deve validar os dados informados antes de concluir o cadastro.
- O usuário deve receber um e-mail de confirmação após o cadastro.

**2. Autenticação e Controle de Acesso**
- O sistema deve permitir que usuários façam login com e-mail e senha.
- O sistema deve validar as credenciais e autenticar o usuário.
- Caso as credenciais estejam incorretas, o sistema deve exibir uma mensagem de erro e permitir novas tentativas.
- O sistema deve permitir a redefinição de senha através do e-mail cadastrado.

**3. Configuração do Monitoramento**
- O sistema deve permitir que o usuário cadastre serviços que deseja monitorar (exemplo: servidores, bancos de dados, aplicações web).
- O usuário deve poder definir os recursos computacionais a serem monitorados, como CPU, memória RAM, armazenamento. 
- O usuário deve configurar limites críticos para cada métrica monitorada.

**4. Coleta e Exibição de Métricas**
- O sistema deve coletar métricas em tempo real sobre os serviços monitorados.
- As métricas devem ser exibidas em um painel de controle com gráficos e indicadores de desempenho.
- O usuário deve poder visualizar métricas filtradas por período (tempo real, últimas 24 horas, última semana, último mês).

**5. Alertas e Notificações**
- O sistema deve gerar alertas automáticos sempre que uma métrica ultrapassar o limite configurado.
- O usuário deve receber notificações via e-mail, SMS ou outra integração configurada.
- O sistema deve registrar um histórico de alertas para análise posterior.

**6. Geração de Relatórios**
- O sistema deve permitir que o usuário gere relatórios sobre o desempenho dos serviços monitorados.
- Os relatórios devem incluir estatísticas sobre o uso de CPU, memória, armazenamento e tempo de resposta.
- O usuário deve poder exportar os relatórios em formatos como o PDF.

**7. Sugestões de Otimização**
- O sistema deve fornecer recomendações baseadas em inteligência artificial para otimização de recursos.
- As sugestões podem incluir redução de consumo de CPU/memória, escalonamento de infraestrutura e alertas. 

**8. Gestão de Usuários e Permissões**
- O sistema deve permitir que um usuário administrador crie contas para membros da equipe.
- O sistema deve oferecer diferentes níveis de acesso (exemplo: administrador, operador, visualizador).
- O administrador pode gerenciar permissões de cada usuário dentro da plataforma.
---
## 20. Requisitos Não Funcionais:
Os requisitos não funcionais descrevem como o sistema deve operar características essenciais para sua qualidade e operação, mas que não são funcionalidades diretas.

**1. Desempenho e Escalabilidade**
- O sistema deve ser capaz de processar e exibir métricas em tempo real sem impactar a performance do monitoramento.
- O sistema deve suportar um grande volume de serviços monitorados simultaneamente.
- A arquitetura do sistema deve permitir a escalabilidade para lidar com um aumento no número de usuários e serviços monitorados.


**2. Disponibilidade e Confiabilidade**
- O sistema deve estar disponível 24/7, garantindo um tempo de atividade de pelo menos 99,9%.
- O sistema deve ter mecanismos e redundância para evitar falhas críticas.
- Em caso de falha, o sistema deve ser restaurado automaticamente dentro de um período de 5 minutos.

**3. Segurança e Controle de Acesso**
- O sistema deve utilizar autenticação segura com criptografia de senhas e suporte a autenticação de dois fatores.
- Os dados dos usuários e serviços monitorados devem ser armazenados com criptografia para garantir a privacidade.
- O sistema deve oferecer um controle de permissões baseado em papéis, garantindo que apenas usuários autorizados acessem determinadas funções.
- Todas as ações críticas no sistema devem ser registradas em um log de auditoria.

**4. Compatibilidade e Integração**
- O sistema deve ser compatível com os principais navegadores web.
- O sistema deve oferecer APIs para integração com ferramentas de terceiros, como Microsoft Teams e plataformas de cloud.
- O sistema deve suportar notificações por e-mail, SMS para alertas.

**5. Usabilidade e Experiência do Usuário**
- A interface do sistema deve ser intuitiva e de fácil uso, seguindo princípios de UX moderno.
- O usuário deve conseguir configurar o monitoramento sem necessidade de conhecimento técnico avançado.
- O sistema deve fornecer feedback visual claro para alertas, gráficos e relatórios.

**6. Manutenções e Atualizações**
- O sistema deve ser modular para facilitar futuras manutenções e atualizações sem afetar seu funcionamento.
- As atualizações devem ser aplicadas sem necessidade de interrupção dos serviços monitorados.
- O código-fonte deve seguir boas práticas de desenvolvimento e versionamento para garantir sua sustentabilidade.

**7. Conformidade e Regulações**
- O sistema deve seguir as normas de proteção de dados, como LGPD (Lei Geral de Proteção de Dados) e GDPR (General Data Protection Regulation).
- O armazenamento de dados deve ser realizado em servidores seguros e com conformidade com padrões de segurança. 
---
## 21. Regras de Negócio: 

![Captura de tela 2025-03-30 224407](https://github.com/user-attachments/assets/44deedc1-89ab-4e27-b4d9-7b611d6143f1)
![Captura de tela 2025-03-30 224601](https://github.com/user-attachments/assets/35c3a9cb-fdbc-443f-a225-fded4a729899)
![Captura de tela 2025-03-30 224931](https://github.com/user-attachments/assets/85dbb38f-abde-4725-b692-fcf2c9c4f882)
![Captura de tela 2025-03-30 225044](https://github.com/user-attachments/assets/946b8a61-0f0c-400f-84d8-b5efefbeb228)
---
## 22. Diagrama de Sequência: 
![download](https://github.com/user-attachments/assets/13103097-5c79-4c1e-8ceb-80710a8eb06c)
---
## 23. Padrões GRASP utilizados no Diagrama – Monitoramento de Serviços em Nuvem:

General responsibility assignment software patterns - GRASP, consiste em diretrizes para atribuir responsabilidade a classes e objetos em projeto orientado a objetos à medida que este evolui. Os padrões GRASP respondem a algum problema e são um apoio para aplicar o racícinio de projeto de uma maneira metódica, racional e explicável são aplicados enquanto os diagramas de interação UML são feitos e também na etapa de codificação.

---
## Criador: 

**Classe:** ```ControladorMonitoramento```

**Situação:** No diagrama de sequência, ```ControladorMonitoramento``` é responsável por criar uma nova instância de Alerta após a verificação das métricas coletadas.

**Justificativa:**
O padrão Criador atribui a responsabilidade de criação à classe que tem uma forte associação com o objeto a ser criado. Como ```ControladorMonitoramento``` é o responsável por analisar métricas e acionar alertas, faz sentido que ele também crie as instâncias de Alerta quando necessário, garantindo coesão e integridade no processo.


## Especialista na Informação: 

**Classes:** ```AnalisadorMetrica```, ```RecolhedorMetrica```, ```RepositorioAlertas```

**Situação:** Cada classe lida com dados que conhece profundamente, por exemplo, ```AnalisadorMetrica``` sabe avaliar limites críticos; ```RepositorioAlertas``` sabe armazenar notificações.

**Justificativa:**
O padrão **Especialista** orienta que a responsabilidade seja atribuída à classe com a informação necessária para a tarefa. Assim, o sistema mantém um design claro e orientado à responsabilidade.


## Acoplamento Baixo: 

**Situação:** O ```ControladorMonitoramento``` coordena o processo de forma centralizada, mas sem que as classes dependam diretamente umas das outras.

**Justificativa:**
O acoplamento baixo facilita a manutenção e evolução do sistema. A separação entre ```AnalisadorMetrica```, ```RepositorioAlertas``` e ```InterfaceUsuario``` permite alterações internas em uma classe sem impacto direto nas demais.


##  Controlador: 

**Classe:** ```ControladorMonitoramento```

**Situação:** Recebe comandos da interface (exemplo: iniciar monitoramento, configurar alertas) e orquestra as interações entre os módulos.

**Justificativa:**
O padrão Controlador recomenda que o controle do fluxo principal de um caso de uso esteja centralizado. Neste sistema, ```ControladorMonitoramento``` assume este papel, promovendo clareza na separação entre lógica de interface e lógica de aplicação.


## Coesão Alta:

**Situação:** Cada classe executa tarefas diretamente relacionadas ao seu objetivo a coleta, análise ou gestão de alertas.

**Justificativa:**
A coesão alta torna o sistema mais compreensível e menos propenso a erros. Por exemplo, ```RecolhedorMetrica``` trata apenas da aquisição de métricas; ```AnalisadorMetrica```, da análise, e assim por diante.


## Fabricação: 

**Classes:** ```AnalisadorMetrica```, ```RepositorioAlertas```

**Situação:** São classes auxiliares criadas para suportar funcionalidades como análise e persistência, mesmo sem representação direta no domínio.

**Justificativa:**
Este padrão recomenda a criação de classes utilitárias quando não há uma entidade de domínio apropriada. Isso ajuda a manter o domínio limpo e o sistema bem organizado.


## Indireção: 

**Classe:** ```ControladorMonitoramento```

**Situação:** Atua como intermediário entre a interface e os módulos internos do sistema.

**Justificativa:**

O padrão Indireção ajuda a reduzir o acoplamento entre componentes. Ao centralizar as interações, o ```ControladorMonitoramento``` facilita a manutenção e permite alterações internas sem afetar a interface.

---

## Diagrama de componentes: 
 
![dds](https://github.com/user-attachments/assets/f7bc5558-18ec-482d-b43f-65890754e710)
---

## SGBD e Autenticador:

O Autenticador tem a função de garantir que apenas usuários autorizados sejam administradores, analistas ou clientes possam acessar o sistema de monitoramento. Ele realiza a verificação das credenciais diretamente no SGBD, assegurando a segurança, a privacidade e a integridade dos dados sensíveis. Essa conexão é essencial para proteger o sistema contra acessos não autorizados, garantindo que apenas usuários legítimos possam consultar os dados dos serviços monitorados.


## SGBD e Coletor de Métricas: 

O SGBD é essencial para o Coletor de Métricas, pois armazena de forma segura todos os dados coletados dos serviços em nuvem, como uso de CPU, memória, armazenamento, latência, disponibilidade e outros indicadores de desempenho. A interação entre esses dois componentes permite que o Coletor de Métricas registre e atualize constantemente as informações, mantendo o histórico dos dados e possibilitando análises precisas sobre a saúde dos serviços.

## SGBD e Gerador de Relatórios: 

O Gerador de Relatórios depende diretamente do SGBD para acessar os dados coletados e gerar análises detalhadas, como disponibilidade dos serviços, tempo médio de resposta, quantidade de incidentes e padrões de uso. Essa interação garante que os relatórios sejam precisos, atualizados e que forneçam informações relevantes para tomadas de decisão, auditorias ou melhoria contínua dos serviços monitorados.

## Coletor de Métricas e Gerenciador de Alertas: 

A conexão entre o Coletor de Métricas e o Gerenciador de Alertas é fundamental para a detecção proativa de problemas. Assim que o Coletor identifica métricas fora dos parâmetros aceitáveis como queda de disponibilidade, alto uso de CPU ou erros constantes, essas informações são repassadas ao Gerenciador de Alertas. Este, por sua vez, é responsável por disparar notificações automáticas via e-mail, SMS ou sistemas integrados, garantindo uma resposta rápida aos incidentes.

## Coletor de Métricas e Gerador de Estratégias (Recomendações): 

A integração entre o Coletor de Métricas e o Gerador de Estratégias permite que o sistema, além de monitorar, ofereça recomendações inteligentes para otimização dos serviços em nuvem. Por exemplo, ao identificar picos constantes de uso de CPU, o sistema pode sugerir o redimensionamento de instâncias, adoção de balanceadores de carga ou escalabilidade automática, ajudando na redução de custos e na melhoria da performance.

## Gerador de Estratégias e Gerador de Conteúdo Extra: 

O Gerador de Estratégias, ao identificar gargalos ou padrões de comportamento nos serviços monitorados, se conecta ao Gerador de Conteúdo Extra para fornecer materiais educativos e orientativos. Isso inclui boas práticas de arquitetura em nuvem, guias sobre otimização de custos, segurança, escalabilidade e artigos que ajudam os usuários a tomar decisões mais embasadas sobre seus ambientes cloud.

## Gerador de Relatórios e Gerador de Dashboard: 

A interação entre o Gerador de Relatórios e o Gerador de Dashboard é essencial para transformar dados analíticos em visualizações claras e acessíveis. Enquanto o Gerador de Relatórios consolida dados e análises detalhadas, o Gerador de Dashboard apresenta esses resultados por meio de gráficos, indicadores e painéis interativos. Isso facilita o acompanhamento em tempo real da saúde dos serviços, possibilitando uma gestão visual e intuitiva do ambiente monitorado.

---














