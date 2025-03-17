# Sumário

[Introdução](Introdução)

[Oportunidade_percebida](Oportunidade_percebida)

[Justficativa](Justificativa)

[ Descrição_do_Produto]( Descrição_do_Produto)

[Clientes,_Usuários_e_Demais_Envolvidos](Clientes,_Usuários_e_Demais_Envolvidos)

[Critérios_de_Qualidade](Critérios_de_Qualidade)

[Especificação_dos_Casos_de_Uso](Especificação_dos_Casos_de_Uso)

[Resumo_dos_Casos_de_Uso](Resumo_dos_Casos_de_Uso)

[ Diagrama_de_Caso_de_Uso]( Diagrama_de_Caso_de_Uso)


__*TG1* - *Monitoramento* *de* *Serviços* *Nuvem*__ 



__*1*. O problema ou oportunidade percebida:__

As empresas e desenvolvedores que utilizam computação em nuvem enfrentam dificuldades para monitorar o desempenho de suas aplicações. Muitas vezes, falhas como consumo excessivo de recursos, lentidão ou indisponibilidade só são percebidas quando os usuários reclamam.

__*2*. A razão ou justificativa para esta demanda:__

Um sistema que monitora serviços na nuvem pode ajudar empresas a identificar problemas rapidamente, garantindo que suas aplicações funcionem corretamente. Isso evita prejuízos e melhora a experiência dos usuários.

__*3*. Descrição do produto de Software que será produzido:__

O sistema será uma plataforma online que acompanha o status das aplicações hospedadas na nuvem. Ele coletará informações como consumo de CPU, uso de memória e tempo de resposta, exibindo esses dados em gráficos. Além disso, enviará alertas quando algum serviço apresentar problemas.

__*4*. Clientes, usuários e demais envolvidos/impactados:__ 

* **Clientes principais:** Empresas que utilizam cloud computing, times de DevOps, desenvolvedores independentes.

* ** Usuários:** Engenheiros de software, administradores de sistemas e gestores de TI. 

* **Outros envolvidos:** Provedores de serviços de nuvem. 

__*5*. Principais critérios de qualidades:__ 

* **Disponibilidade:** O sistema deve estar sempre acessível para consulta.

* **Escalabilidade:** Suporte a múltiplas aplicações e serviços sem degradação de desempenho.

* **Usabilidade:** Interface intuitiva para facilitar o acesso às métricas.

* **Notificações eficientes:** Alertas configuráveis e automáticos.

* **Segurança:** Proteção contra acessos não autorizados.


__*6*. Casos de uso por ator:__

* **Usuário:**
  * Configurar monitoramento do serviço. 
  * Consultar métricas em tempo real.
  * Receber alertas de falhas.
  * Gerar relatórios de desempenho.

* **Sistema de Monitoramento:**
  * Coletar métricas dos serviços monitorados.
  * Gerar alertas quando algo der errado ou um limite for ultrapassado.
  * Armazenar históricos de métricas.

__*7*. Descrição dos Casos de Uso:__

![SI2](https://github.com/user-attachments/assets/04773d36-ccd2-45fd-966e-e5ef50094615)

__*8*. Caso de Uso Crítico:__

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

* O usuário é informado sobre o problema e pode agir rapidamente.

__*9*. Diagrama de Caso de Uso UML__

![diagramaA](https://github.com/user-attachments/assets/228db6d2-5328-4fd4-a471-0a4f018c7ec7)











