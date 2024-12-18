<html>
<body>
<!--StartFragment--><html><head></head><body><p><strong>Kafka</strong> e <strong>RabbitMQ</strong> são sistemas de mensageria amplamente utilizados, mas foram desenvolvidos com objetivos e arquiteturas diferentes. Vamos explorar a história, os conceitos por trás de cada um e como eles foram criados.</p>
<hr>
<h3><strong>Apache Kafka</strong></h3>
<h4><strong>História e Desenvolvimento</strong></h4>
<ul>
<li><strong>Criadores</strong>: Desenvolvido originalmente pelo time do LinkedIn, liderado por <strong>Jay Kreps</strong>, <strong>Neha Narkhede</strong>, e <strong>Jun Rao</strong>.</li>
<li><strong>Ano de lançamento</strong>: 2011.</li>
<li><strong>Motivação</strong>:
<ul>
<li>O LinkedIn precisava de uma solução escalável e confiável para lidar com grandes volumes de eventos em tempo real.</li>
<li>Bancos de dados e ferramentas tradicionais não conseguiam lidar bem com os requisitos de alto volume e latência baixa.</li>
<li>Eles queriam criar um sistema de log distribuído para rastrear eventos como cliques, atualizações de perfil e interações na plataforma.</li>
</ul>
</li>
</ul>
<h4><strong>Características do Design</strong></h4>
<ol>
<li>
<p><strong>Baseado em Logs</strong>:</p>
<ul>
<li>Kafka foi projetado como um <strong>log distribuído</strong>. Ele armazena mensagens em ordem cronológica em partições e permite que consumidores leiam no ritmo que quiserem.</li>
<li>Esse modelo é excelente para casos de uso de streaming de dados e reprocessamento.</li>
</ul>
</li>
<li>
<p><strong>Alta Escalabilidade</strong>:</p>
<ul>
<li>Kafka é altamente distribuído e foi construído para suportar milhões de mensagens por segundo em grandes clusters.</li>
</ul>
</li>
<li>
<p><strong>Desempenho</strong>:</p>
<ul>
<li>Escrito em <strong>Java e Scala</strong>.</li>
<li>Adotou conceitos de sistemas distribuídos, como replicação de dados e tolerância a falhas.</li>
<li>Utiliza disco de forma eficiente (com segmentação e compactação de logs), garantindo latências baixas.</li>
</ul>
</li>
<li>
<p><strong>Contribuição da Comunidade</strong>:</p>
<ul>
<li>Em 2014, o Kafka se tornou um projeto de código aberto da <strong>Apache Software Foundation</strong>.</li>
<li>Continuou a evoluir com contribuições da comunidade global.</li>
</ul>
</li>
</ol>
<h4><strong>Casos de Uso Inicial</strong></h4>
<ul>
<li>Processamento de eventos de usuários em grande escala.</li>
<li>Sistemas de rastreamento de logs.</li>
<li>Integração entre diferentes sistemas no LinkedIn.</li>
</ul>
<hr>
<h3><strong>RabbitMQ</strong></h3>
<h4><strong>História e Desenvolvimento</strong></h4>
<ul>
<li><strong>Criadores</strong>: Desenvolvido pela empresa sueca <strong>LShift</strong> em colaboração com a <strong>Cohesive FT</strong>.</li>
<li><strong>Ano de lançamento</strong>: 2007.</li>
<li><strong>Motivação</strong>:
<ul>
<li>RabbitMQ foi criado para implementar o protocolo <strong>AMQP (Advanced Message Queuing Protocol)</strong>, que estava se tornando um padrão na época.</li>
<li>O objetivo era criar um sistema robusto para filas de mensagens com suporte a transações e garantia de entrega.</li>
</ul>
</li>
</ul>
<h4><strong>Características do Design</strong></h4>
<ol>
<li>
<p><strong>Baseado em AMQP</strong>:</p>
<ul>
<li>RabbitMQ implementa o protocolo AMQP 0.9.1, que define um conjunto de regras para comunicação de mensagens, como filas, trocas e bindings.</li>
<li>Oferece um modelo de mensagem robusto com suporte a:
<ul>
<li>Roteamento avançado.</li>
<li>Garantia de entrega.</li>
<li>Mensagens persistentes.</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Arquitetura de Mensageria Tradicional</strong>:</p>
<ul>
<li>Diferentemente do Kafka, o RabbitMQ não é baseado em logs. Ele utiliza o modelo tradicional de filas de trabalho e publicação/assinatura.</li>
</ul>
</li>
<li>
<p><strong>Escrito em Erlang</strong>:</p>
<ul>
<li>A escolha da linguagem <strong>Erlang</strong> foi estratégica, pois ela é conhecida por sua resiliência, suporte a concorrência e tolerância a falhas.</li>
</ul>
</li>
<li>
<p><strong>Modelo de Plug-ins</strong>:</p>
<ul>
<li>RabbitMQ suporta extensões através de plug-ins, permitindo integrações com ferramentas e novos protocolos.</li>
</ul>
</li>
</ol>
<h4><strong>Casos de Uso Inicial</strong></h4>
<ul>
<li>Comunicação em sistemas corporativos, como bancos e seguradoras.</li>
<li>Integração entre sistemas legados e novas tecnologias.</li>
</ul>
<hr>
<h3><strong>Comparação entre Kafka e RabbitMQ</strong></h3>

Aspecto | Kafka | RabbitMQ
-- | -- | --
Data Model | Log distribuído (mensagens são reprocessáveis). | Modelo tradicional de fila (mensagem consumida é removida).
Protocolo | Próprio, otimizado para throughput e latência. | AMQP, com suporte a transações e roteamento avançado.
Linguagem Base | Java e Scala. | Erlang.
Motivação Inicial | Processamento de grandes volumes de eventos em tempo real. | Comunicação corporativa robusta e baseada em filas.
Escalabilidade | Melhor para grandes volumes de dados distribuídos. | Escalável, mas pode ter limites em casos de altíssimo throughput.


<hr>
<h3><strong>Como Kafka e RabbitMQ Foram Construídos</strong></h3>
<h4><strong>Apache Kafka</strong></h4>
<ol>
<li>
<p><strong>Modelos Teóricos Utilizados</strong>:</p>
<ul>
<li>Logs distribuídos.</li>
<li>Particionamento e replicação para escalabilidade.</li>
<li>Algoritmos de consenso (como o <strong>Zookeeper</strong>, usado inicialmente para coordenação).</li>
</ul>
</li>
<li>
<p><strong>Desafios Resolvidos</strong>:</p>
<ul>
<li>Manter a ordem das mensagens em grande escala.</li>
<li>Suportar consumidores de dados que podem processar mensagens em velocidades diferentes.</li>
</ul>
</li>
<li>
<p><strong>Design Pragmático</strong>:</p>
<ul>
<li>Utilização eficiente do disco como buffer, com foco em leitura sequencial.</li>
<li>Separação clara entre produtores, consumidores e brokers.</li>
</ul>
</li>
</ol>
<h4><strong>RabbitMQ</strong></h4>
<ol>
<li>
<p><strong>Modelos Teóricos Utilizados</strong>:</p>
<ul>
<li>Filas e trocas baseadas no protocolo AMQP.</li>
<li>Comunicação síncrona e assíncrona entre componentes.</li>
</ul>
</li>
<li>
<p><strong>Desafios Resolvidos</strong>:</p>
<ul>
<li>Garantir a entrega de mensagens (uma vez e apenas uma vez).</li>
<li>Manter alta disponibilidade e tolerância a falhas.</li>
</ul>
</li>
<li>
<p><strong>Design Pragmático</strong>:</p>
<ul>
<li>Utilização de <strong>Erlang</strong>, uma linguagem projetada para sistemas concorrentes e distribuídos.</li>
<li>Modelo de plug-ins para extensibilidade.</li>
</ul>
</li>
</ol>
<hr>
<p>Se você deseja aprofundar mais em como cada sistema foi projetado tecnicamente ou como usá-los em um caso específico, posso detalhar mais.</p></body></html><!--EndFragment-->
</body>
</html>