# Resumo do Projeto: Componentes de Escalabilidade e Disponibilidade na AWS

Este documento é um resumo técnico dos principais componentes de escalabilidade e disponibilidade utilizados no projeto WordPress na AWS. O objetivo é detalhar o que é cada serviço, o que aprendi ao implementá-los e um guia de configuração básica para cada um.

---

## 1. Application Load Balancer (ALB)

### O que é?

O **Application Load Balancer (ALB)** é um serviço de balanceamento de carga da AWS.

Sua função principal é receber todo o tráfego HTTP/HTTPS vindo da internet e distribuí-lo de forma inteligente entre as instâncias EC2 que estão executando a aplicação. Ele é fundamental para a alta disponibilidade, pois se uma instância falhar, o ALB para de enviar tráfego para ela e o site continua no ar.

### O que eu aprendi

A implementação do ALB foi onde encontrei um dos desafios mais críticos do projeto.

* **ALBs e Sub-redes:** A lição mais importante foi que um ALB `Internet-facing` (voltado para a internet) **precisa obrigatoriamente** estar associado a **sub-redes públicas**. Em uma das minhas tentativas, associei o ALB a sub-redes privadas, e o resultado foi um erro de *timeout*. O ALB precisa estar na rede pública para que o Internet Gateway saiba para onde encaminhar o tráfego.
* **Security Groups são a Chave:** O ALB tem seu próprio Security Group. Este grupo precisa permitir tráfego de entrada na porta 80 de `0.0.0.0/0` (qualquer lugar da internet). Sem essa regra, o navegador não consegue acessar o ALB, causando o timeout.
* **Health Checks (Verificações de Saúde):** O ALB não envia tráfego para instâncias "doentes". Ele constantemente verifica o status das instâncias EC2. Se o status no Target Group estiver `unhealthy` (o que aconteceu comigo várias vezes), o ALB retorna um erro 502 (Bad Gateway), pois ele não tem um destino saudável para enviar a requisição.

### Passo a Passo de Configuração

1.  **Navegação:** Vá para o console **EC2 > Balanceadores de Carga > Criar Balanceador de Carga**.
<img width="1798" height="631" alt="Image" src="https://github.com/user-attachments/assets/ef943e56-613d-4864-80dc-8daf21012456" />

2.  **Tipo:** Escolha **"Application Load Balancer"**.
3.  **Configuração Básica:**
    * **Nome:** `wordpress-alb`
    * **Esquema:** `Internet-facing` (Voltado para a internet).
4.  **Rede:**
    * **VPC:** Selecione a sua `wordpress-vpc`.
    * **Mapeamentos:** **CRÍTICO:** Selecione as **duas sub-redes PÚBLICAS** (uma em cada Zona de Disponibilidade).
5.  **Grupos de Segurança:**
    * Crie um novo Security Group (`alb-sg`) ou associe um existente que permita tráfego de entrada **HTTP na porta 80** da origem **`0.0.0.0/0`**.
6.  **Ouvintes e Roteamento (Listeners):**
    * Configure um ouvinte para `HTTP: 80`.
    * Na ação padrão, crie um **Grupo de Destino (Target Group)**.
    * **Configuração do Target Group:**
        * **Tipo de destino:** `Instâncias`.
        * **Nome:** `wordpress-tg`.
        * **Protocolo:** `HTTP`, **Porta:** `80`.
        * **Health Checks:** Deixe o caminho como `/`.

---

## 2. Auto Scaling Group (ASG)

### O que é?

O **Auto Scaling Group (ASG)** É um serviço de automação que garante que tenhamos sempre o número ideal de instâncias EC2 rodando para lidar com a carga da nossa aplicação.

Ele é responsável por:
* **Autocorreção:** Se uma instância EC2 falhar na verificação de saúde, o ASG a encerra automaticamente e lança uma nova para substituí-la.
* **Escalabilidade:** Adiciona novas instâncias (Scale-Out) quando o tráfego aumenta e remove instâncias (Scale-In) quando o tráfego diminui.
* **Provisionamento:** Utiliza um **Launch Template** (Modelo de Execução) como um "molde" para saber exatamente como criar cada nova instância (qual AMI, qual `user-data`, etc.).

### O que eu aprendi

A configuração do ASG em sub-redes privadas foi a parte mais complexa da depuração.

* **O `user-data` é Tudo:** O ASG apenas lança a instância; é o script `user-data` que faz todo o trabalho. Se o `user-data` falhar, a instância será marcada como `unhealthy`.
* **O Dilema da Sub-rede Privada:** O projeto exigia que as instâncias ficassem em sub-redes privadas por segurança. No entanto, meu script `user-data` precisava de **acesso à internet** para baixar pacotes (`dnf install docker`), baixar o Docker Compose e a imagem do WordPress.
* **A Solução (NAT Gateway):** O erro foi resolvido garantindo que as **Tabelas de Rota** das minhas sub-redes privadas tinham uma rota `0.0.0.0/0` apontando para o **NAT Gateway**. Sem isso, o `user-data` falhava silenciosamente e o contêiner nunca era criado.
* **Debug com Session Manager:** A única forma de investigar uma instância falha na rede privada é via **Session Manager**. Aprendi que é crucial adicionar o **IAM Role** (`ec2-ssm-role`) ao Launch Template, ou ficamos "cegos" e não conseguimos ler os logs da instância (`cloud-init-output.log`).

### Passo a Passo de Configuração

1.  **Crie o Launch Template (Pré-requisito):**
    * Vá para **EC2 > Modelos de Inicialização**.
    * Crie um novo modelo (`wordpress-lt`).
    * **AMI:** Amazon Linux 2023.
    * **Tipo de instância:** `t2.micro`.
    * **Grupo de Segurança:** Associe o `wordpress-sg` (que permite tráfego do ALB).
    * **IAM Role:** Associe o `ec2-ssm-role`.
    * **User-data:** Cole o seu script `user-data` final e testado.
<img width="1805" height="656" alt="Image" src="https://github.com/user-attachments/assets/cbf439af-853f-4e02-a25a-2b88a42fdf7b" />

2.  **Crie o Auto Scaling Group:**
    * Vá para **EC2 > Grupos de Auto Scaling > Criar**.
    * **Nome:** `wordpress-asg`.
    * **Launch Template:** Selecione o `wordpress-lt` criado acima.
    * **Rede:**
        * **VPC:** `wordpress-vpc`.
        * **Sub-redes:** **CRÍTICO:** Selecione as **duas sub-redes PRIVADAS**.
    * **Balanceamento de Carga:**
        * Selecione "Anexar a um balanceador de carga existente".
        * Escolha o **Grupo de Destino (Target Group)** que criamos junto com o ALB (`wordpress-tg`).
    * **Tamanho do Grupo:**
        * **Desejada:** `2` (para iniciar com duas instâncias).
        * **Mínima:** `2` (para garantir a alta disponibilidade).
        * **Máxima:** `4` (para permitir o escalonamento).
<img width="1805" height="647" alt="Image" src="https://github.com/user-attachments/assets/7c707c7c-bed3-46f1-bb2a-8901d20d37b2" />

---

## 3. Regras de Scaling (Scale-Up e Scale-Down)

### O que são?

As **Regras de Scaling (Políticas de Escalabilidade)** são as instruções que damos ao Auto Scaling Group para que ele saiba quando adicionar ou remover instâncias. Sem elas, o ASG apenas mantém o número "Desejado" de instâncias, mas não reage a mudanças no tráfego.

* **Scale-Up:** Ação de **adicionar** instâncias. É acionada quando a carga ultrapassa um limite (ex: CPU média acima de 60%).
* **Scale-Down:** Ação de **remover** instâncias. É acionada quando a carga cai abaixo de um limite, permitindo **economizar custos**.

A forma mais comum de configurar isso é com o "Target Tracking" (Acompanhamento de Destino), onde você define um alvo e o ASG faz o resto.

### O que eu aprendi

* **CPU é a Métrica Padrão:** A "Utilização Média da CPU" é a métrica mais fácil e comum para escalar aplicações web como o WordPress.
* **Balanceamento Custo vs. Desempenho:** Definir o alvo de CPU é um equilíbrio. Um alvo baixo (ex: 30%) significa que o site escalará rápido, mas gastará mais. Um alvo alto (ex: 80%) economiza dinheiro, mas pode deixar o site lento antes que novas instâncias fiquem prontas. Um valor de 50-70% é geralmente um bom ponto de partida.
* **Cooldown (Tempo de Recarga):** O ASG possui um "cooldown" para evitar que ele adicione e remova instâncias freneticamente. Por exemplo, após adicionar uma instância, ele espera 5 minutos (300 segundos) antes de tomar outra ação, dando tempo para a nova instância começar a trabalhar e a métrica de CPU se estabilizar.

### Passo a Passo de Configuração

Geralmente, você configura isso durante a criação do ASG, mas também pode adicionar depois:

1.  **Navegação:** Selecione seu **Auto Scaling Group** (`wordpress-asg`).
2.  Clique na aba **"Escalabilidade automática" (Automatic scaling)**.
3.  **Criar Política:** Clique em **"Criar política de escalabilidade dinâmica"**.
4.  **Configuração:**
    * **Tipo de política:** `Acompanhamento de destino (Target tracking)`.
    * **Nome:** `wordpress-cpu-scaling-policy`.
    * **Métrica:** `Utilização média da CPU` (Average CPU utilization).
    * **Valor de destino:** `60` (para 60%).
    * **Tempo de aquecimento:** `300` (segundos).
5.  Clique em **"Criar"**.

Com esta única política, o ASG irá automaticamente:
* **Adicionar instâncias** se a CPU média do grupo ultrapassar 60%.
* **Remover instâncias** se a CPU média do grupo ficar consistentemente abaixo de 60%.

---
