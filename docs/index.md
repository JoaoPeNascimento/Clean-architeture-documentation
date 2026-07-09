# Relatório de Arquitetura — Arquitetura Limpa

---

## 1. Visão Geral

O sistema é construído de forma modular, onde cada módulo encapsula seu próprio contexto delimitado. A arquitetura padrão adotada para todos os módulos segue os princípios de **Clean Architecture**, organizando o código internamente em **5 camadas** com direção de dependência de fora para dentro:

```
presentation → application → domain ← persistence
                                      ↑
                                    infra
```

As camadas externas (presentation, persistence, infra) dependem das camadas internas (application, domain), e **nunca o contrário** — respeitando a **Regra de Dependência** (Dependency Rule).

> 💡 **Aviso de Exemplo:** Para fins didáticos e melhor visualização das regras, **utilizaremos o módulo CRM (`com.indux.modules.crm`) como exemplo prático** em toda esta documentação. As regras, estruturas e padrões demonstrados nele ditam a forma geral como qualquer módulo do sistema deve ser construído.

---

## 2. Estrutura Padrão de um Módulo (Exemplo: CRM)

De maneira geral, todo módulo é autossuficiente em relação ao seu domínio. Isso significa que ele próprio define internamente as partes que se relacionam diretamente às suas regras de negócio. 

A estrutura de diretórios padrão de um módulo deve respeitar a seguinte divisão:

```text
crm/                  ← Diretório raiz do módulo (usando CRM como exemplo)
├── domain/           ← Núcleo: entidades e contratos puros (sem frameworks)
│   ├── entity/       ← Entidades de domínio (POJOs) pertinentes ao módulo
│   ├── enums/        ← Enumerações de negócio
│   └── gateway/      ← Interfaces (portas) que definem contratos de dados
│
├── application/      ← Orquestração: casos de uso, transformações e fluxos
│   ├── dto/
│   │   ├── request/  ← DTOs de entrada (contratos da API do módulo)
│   │   ├── response/ ← DTOs de saída
│   │   └── filter/   ← DTOs de filtro para listagens e buscas
│   ├── gateway/      ← Interfaces de filtros avançados
│   ├── mapper/       ← Mappers MapStruct (Entity ↔ Model ↔ DTO)
│   └── service/      ← Services (@Service) contendo as regras de negócio orquestradas
│
├── persistence/      ← Implementações concretas de dados do módulo
│   ├── model/        ← Modelos de banco de dados (@Document para MongoDB)
│   ├── repository/   ← Repositories Spring Data e implementações Custom
│   └── gateway/      ← Implementação real dos Gateways definidos no `domain`
│
├── presentation/     ← Exposição para o mundo externo
│   └──               ← Controllers REST (@RestController) expondo os endpoints do módulo
│
└── infra/            ← Componentes de infraestrutura isolados e úteis apenas ao módulo
    └── scheduler/    ← Jobs agendados (ex: @Scheduled)
```

---

## 3. Padrões de Projeto Aplicados

A arquitetura do sistema apoia-se em um conjunto de padrões de projeto (Design Patterns) adotados uniformemente em todos os módulos para garantir desacoplamento, testabilidade e facilidade de manutenção.

### 3.1 Gateway Pattern (Inversão de Dependência — DIP)

O princípio central de acesso a dados é a **Inversão de Dependência**. A camada de `domain` não conhece a base de dados ou qual tecnologia é utilizada. Ela apenas define **Interfaces (Portas)** que declaram os contratos das operações de dados necessárias.

A camada de `persistence` é responsável por fornecer as **Implementações (Adaptadores)** concretas dessas interfaces, resolvendo a comunicação com o banco de dados. Os `Services` na camada de aplicação dependem e interagem apenas com as interfaces, sendo completamente agnósticos ao framework de persistência.

---

### 3.2 DTO Pattern (Data Transfer Object)

A comunicação de dados entre a camada de apresentação (Controllers) e a aplicação (Services) ocorre de forma isolada, nunca "vazando" as entidades de domínio ou os modelos de banco para o mundo externo. 

Utilizamos DTOs implementados como **Java Records** (imutáveis por natureza), que se dividem em três grandes propósitos:
- **Request DTOs:** Estruturam os dados e as cargas (payloads) que entram no módulo via API.
- **Response DTOs:** Estruturam e limitam os dados que são devolvidos de forma segura aos clientes.
- **Filter DTOs:** Encapsulam parâmetros complexos e paginações para listagens e consultas dinâmicas.

> 📌 **Convenção:** O contrato do payload JSON é sempre mantido em **português** utilizando a anotação `@JsonProperty`, enquanto os atributos internos na classe Java são rigorosamente nomeados em **inglês**.

---

### 3.3 Mapper Pattern (MapStruct)

As conversões bidirecionais contínuas entre as diferentes representações de dados de cada camada (`Request ↔ Entity ↔ Model ↔ Response`) são automatizadas e orquestradas através do framework **MapStruct**. 

Ele permite definir interfaces simples de mapeamento, gerando o código real de conversão e alocação de propriedades (type-safe) em tempo de compilação. Isso diminui drasticamente a quantidade de código *boilerplate* dentro do projeto.

---

### 3.4 Repository Pattern (Spring Data + Custom Query)

O acesso a banco é orquestrado em três níveis dentro da camada de persistência para suportar tanto queries triviais quanto avançadas:
1. **MongoRepository:** Interfaces padronizadas do ecossistema Spring Data para injetar operações CRUD nativas prontas.
2. **RepositoryCustom:** Interfaces criadas manualmente para estabelecer assinaturas de buscas complexas e filtros dinâmicos que o Spring Data não tem como inferir sozinho.
3. **RepositoryCustomImpl:** A implementação concreta das operações avançadas, normalmente utilizando as engines nativas de query (`MongoTemplate`) e projeções altamente granulares.

---

### 3.5 Entidades e Enums de Domínio

O núcleo representacional de um módulo não carrega nenhuma anotação ligada à web, entrega ou persistência. 
As **Entidades** são **POJOs puros** (onde utiliza-se o Lombok apenas para gerar os construtores, Getters/Setters e Builders) contendo puramente as informações da regra de negócio. 
Os **Enums**, por sua vez, agrupam as opções, os classificadores e constantes de negócio do respectivo módulo de forma rigorosa.

---

### 3.6 Modelos de Persistência (Models)

As representações físicas dos dados (classes que efetivamente são transformadas em documentos no MongoDB) são restritas à camada de persistência. Elas recebem o aparato técnico do framework:
- Anotação `@Document` para vínculo com as coleções no banco.
- Vínculos `@DBRef` para criar relacionamentos inter-documentos de forma declarativa.
- Anotações como `@CreatedDate` para auditoria automática de tempo.

A grande vantagem é que qualquer mudança no esquema ou estrutura do banco nunca corrompe ou interfere nas entidades de domínio, pois o fluxo será interceptado pelo Mapper.

---

### 3.7 Services (Application Layer)

As classes de Serviço orquestram os casos de uso vitais do módulo. Seu escopo de atuação abrange:
- **Orquestração Transacional:** Delimitação de limites de sucesso e rollback em operações de banco (uso do `@Transactional`).
- **Injeção via Construtor:** Toda dependência é inserida através do construtor da classe, fortalecendo a estabilidade e dispensando do uso direto de `@Autowired` na propriedade.
- **Mediação Lógica:** Eles recebem o tráfego do Controller, disparam as conversões nos Mappers, orquestram regras e executam a escrita ou leitura usando estritamente os Gateways.

---

### 3.8 Controllers (Presentation Layer)

Atuam única e exclusivamente como os portões REST daquele módulo. Regras essenciais incluem:
- Recebem os pacotes HTTP e os transformam nos *Request DTOs*, repassando a bola para os Services o mais rápido possível.
- **Jamais** devem possuir blocos lógicos de negócio.
- **Jamais** devem instanciar conexões a repositórios e nem usar os Gateways diretamente.
- São encarregados de receber a paginação e parâmetros de upload de arquivo nativos (arquivos `multipart`).

---

### 3.9 Schedulers (Infra Layer)

Rotinas secundárias que processam dados em plano de fundo ou que reagem a agendamentos temporais (como jobs do `@Scheduled`) se ancoram na infraestrutura própria do módulo. O Scheduler atua fundamentalmente como um "relógio" que, quando desperta, apenas invoca o `Service` apropriado para desencadear a ação pretendida, não abrigando processamento de negócio nele próprio.

---

## 4. Fluxo de Dependência entre Camadas

![Fluxo de Dependência entre Camadas](4.jpg)