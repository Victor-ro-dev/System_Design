# DNS - Fundamentos

## Visão Geral

**DNS** (Domain Name System) é um sistema de nomenclatura hierárquico e distribuído que traduz domínios legíveis para humanos em endereços de IP, permitindo que os usuários acessem sites facilmente.

### Características Principais

- **Conversão**: Converte um domínio (ex: www.exemplo.com) em endereço de IP
- **Cache**: Suporta armazenamento em cache para aumentar velocidade e reduzir tráfego
- **Escalabilidade**: Estrutura distribuída globalmente

## Funcionamento do DNS

### Passo a Passo da Resolução

1. Você digita o nome do site no navegador
2. O navegador verifica o cache local para ver se já acessou recentemente
3. Se encontrado em cache, não precisa consultar servidor externo
4. Se não encontrado, envia uma solicitação ao servidor DNS
5. O servidor DNS raiz verifica qual é o domínio de nível superior (TLD), ex: .org
6. O servidor TLD redireciona para um DNS autoritativo (ex: exemplo.org)
7. O DNS autoritativo possui os dados reais de registro, incluindo o IP
8. Seu computador recebe o IP do resolvedor

em uma linguagem tecnica:

O DNS não é um servidor único; é uma árvore. Quando você digita api.exemplo.com:

- Resolver (Recursivo): Geralmente do seu ISP (Vivo, Claro) ou público (8.8.8.8). Ele é o "mensageiro" que vai percorrer a árvore por você.
  Root Servers (.): O topo. Eles não sabem o IP da sua API, mas sabem quem manda no .com.
- TLD Servers (.com): Sabem quem é o servidor autoritativo do domínio exemplo.com.
- Authoritative Name Server: É aqui que mora a sua configuração (Route53, Cloudflare, GoDaddy). Ele dá a palavra final: "O IP é 1.2.3.4".

Impacto em HLD: Cada salto desse pode adicionar latência (milissegundos). Por isso, o Cache no Resolver é vital. Se o cache expira, o usuário sente o "lag" da primeira conexão.

![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
![alt text](image-5.png)

## Estrutura do DNS

A DNS opera por meio de uma estrutura hierárquica, garantindo escalabilidade e confiabilidade em toda a infraestrutura global da internet.

### Níveis Hierárquicos

**Servidores DNS Raiz**

- Servidores DNS de nível mais alto
- Sabem onde encontrar os servidores de domínio de nível superior (TLD)
- Cruciais para direcionar as consultas DNS para os locais corretos

**Servidores TLD (Top Level Domain)**

- Gerenciam extensões de domínio (.com, .org, .net, .edu, .gov, etc.)
- Ajudam a direcionar consultas aos servidores DNS autoritativos
- Específicos para domínios particulares

**Servidores DNS Autoritativos**

- Armazenam os registros DNS reais dos nomes de domínio
- Responsáveis por fornecer os endereços IP corretos
- Permitem aos usuários acessar sites corretamente

## Cache de DNS e TTL

### O que é Cache DNS?

O cache de DNS é um mecanismo que armazena registros DNS localmente para evitar consultas repetidas a servidores DNS externos em busca das mesmas informações.

**Benefícios:**

- Acelera a experiência de navegação
- Reduz o tráfego de rede

### TTL (Time-to-Live)

**TTL** é o período de tempo que um registro DNS permanece em cache antes de expirar.

- Quando o TTL expira, o cache é limpo
- Uma nova consulta DNS precisa ser feita
- O TTL é definido pelo servidor DNS autoritativo
- Pode ser ajustado com base na natureza do domínio

**Exemplo:** Se o TTL para www.geeksforgeeks.org for de 3600 segundos, o registro será armazenado em cache por 1 hora antes que uma nova pesquisa seja necessária. O lado ruim é que se vc tiver um TTL alto e seu site cair e vc precisar trocar hospedagem, ele vai apontar para o ponto caído.

## Segurança do DNS e DNSSEC

### Riscos de Segurança

O DNS pode ser exposto a diversos ataques. Seu cache, por exemplo, pode receber "envenenamentos" com agentes maliciosos que redirecionam o usuário para sites fraudulentos.

### DNSSEC (DNS Security Extensions)

**O que é?**

- Protocolo concebido para abordar preocupações de segurança do DNS
- Adiciona assinaturas criptográficas aos registros DNS
- Permite que os resolvedores verifiquem a autenticidade e integridade das respostas DNS

**Benefícios:**

- Garante que as informações recebidas não foram adulteradas
- Protege contra ataques de envenenamento de cache
- Aumenta a confiabilidade das resoluções DNS

## Pesquisa DNS Reversa

### O que é?

A pesquisa DNS reversa é o processo de mapear um endereço IP de volta ao seu nome de domínio correspondente. É o oposto da pesquisa DNS típica, onde um nome de domínio é resolvido para um endereço IP.

### Aplicações Comuns

**Diagnóstico de Rede**

- Administradores de sistemas usam DNS reverso para determinar o nome de domínio associado a um endereço IP específico
- Ajuda a identificar a origem do tráfego de rede

**Segurança de E-mail**

- Muitos servidores de e-mail realizam pesquisas reversas de DNS para verificar se os e-mails recebidos provêm de fontes legítimas
- Ajuda a prevenir spam e fraudes

## Tipos de Registros DNS

### Registro A

- **Função**: Mapeia um domínio para um endereço IPv4
- **Exemplo**: exemplo.org → 185.232.432.321
- **Uso**: Mais comum para direcionar um domínio para seu site

### Registro CNAME

- **Função**: Cria um alias para um nome de domínio (Nome Canônico)
- **Exemplo**: www.exemplo.com → exemplo.com
- **Uso**: Útil para criar nomes alternativos para o mesmo site

### Registro MX

- **Função**: Mail Exchange - define quais servidores de e-mail são responsáveis por receber e-mails
- **Uso**: Importante para configuração de serviços de e-mail

### Registro TXT

- **Função**: Armazena informações baseadas em texto
- **Uso Comum**:
  - Verificar a propriedade do domínio
  - Implementar protocolos de segurança de e-mail (SPF, DKIM)
  - Outras configurações de segurança

Checklist de Pensamento Crítico (DNS Edition)

Qual o TTL ideal para este serviço? (Estabilidade vs. Agilidade de mudança).

Como o sistema se comporta se o provedor de DNS cair? (Redundância de Name Servers).

Estamos usando CNAME desnecessário no caminho crítico? (Latência extra).

O DNS está sendo usado para failover? Se sim, como garantimos que o cliente não cacheie o IP além do TTL?

Existe monitoramento de integridade (Health Check) atrelado ao DNS?

O domínio está protegido contra transferência indevida? (Registrar Lock + MFA).

Estamos expondo IPs internos via DNS público? (Risco de segurança/reconhecimento).
