# 📦 E-commerce: Modelo Conceitual Refinado

Este repositório contém a modelagem de um sistema de E-commerce com foco em escalabilidade e regras de negócio específicas para clientes híbridos (PF/PJ) e logística.

## 🚀 Melhorias Implementadas

* **Modelo de Cliente Dual:** Implementada a especialização para diferenciar CPF de CNPJ, garantindo que uma conta possua apenas um tipo de identificação.

* **Multi-Pagamento:** O sistema permite o cadastro de diversas formas de pagamento vinculadas ao perfil do cliente.

* **Módulo de Entrega:** Criação de uma entidade dedicada para logística, facilitando o rastreio e atualizações de status independentes do fechamento do pedido.

## 📖 Dicionário de Dados

### 👤 Gestão de Clientes (Especialização)

| Entidade | Atributo | Tipo | Descrição |
| :--- | :--- | :--- | :--- |
| **CLIENTE** | `id_cliente` | PK (INT) | Identificador único do cliente. |
| **PESSOA_FISICA** | `cpf` | Unique (CHAR) | CPF único para validar a identidade de pessoa física. |
| **PESSOA_JURIDICA** | `cnpj` | Unique (CHAR) | CNPJ único para faturamento B2B. |

### 💳 Meios de Pagamento e Pedidos

| Entidade | Atributo | Tipo | Descrição |
| :--- | :--- | :--- | :--- |
| **PAGAMENTO** | `id_pagamento` | PK (INT) | Identificador único da forma de pagamento. |
| **PAGAMENTO** | `tipo_pagamento` | ENUM | Define se é Cartão, Boleto ou PIX. |
| **PEDIDO** | `status_pedido` | VARCHAR | Rastreia se o pedido está 'Pago' ou 'Enviado'. |

### 🚚 Logística e Entrega

| Entidade | Atributo | Tipo | Descrição |
| :--- | :--- | :--- | :--- |
| **ENTREGA** | `id_entrega` | PK (INT) | Identificador único da entrega. |
| **ENTREGA** | `cod_rastreio` | VARCHAR | Código único para acompanhamento logístico. |
| **ENTREGA** | `status_entrega` | VARCHAR | Status atual (Ex: 'Em trânsito', 'Entregue'). |

## 🎨 1. Esquema Lógico (Notação Pé de Galinha - Crow's Foot)

*Focado na implementação técnica, chaves e tipos de dados.*

```erDiagram
    CLIENTE ||--o| PESSOA_FISICA : "especializa (id_cliente FK)"
    CLIENTE ||--o| PESSOA_JURIDICA : "especializa (id_cliente FK)"
    CLIENTE ||--o{ PAGAMENTO : "cadastra"
    CLIENTE ||--o{ PEDIDO : "realiza"

    PESSOA_FISICA {
        string cpf
        string nome_completo
    }
    PESSOA_JURIDICA {
        string cnpj
        string razao_social
    }
    
    PEDIDO ||--|{ ITEM_PEDIDO : "possui"
    PEDIDO ||--|| ENTREGA : "gera"
    
    ITEM_PEDIDO {
        int quantidade
        float valor_unitario
    }
    
    ENTREGA {
        string status
        string codigo_rastreio
        date data_estimada
    }
```

## 🎨 2. Esquema Conceitual (Modelo ER Clássico - Notação de Chen)

*Focado nas regras de negócio e nos relacionamentos semânticos.*

```mermaid
graph TD
    CLIENTE[CLIENTE] --- R1{é um}
    R1 --- PF[PESSOA FÍSICA]
    R1 --- PJ[PESSOA JURÍDICA]

    CLIENTE -- "1" --- R2{cadastra}
    R2 -- "n" --- PAGAMENTO[PAGAMENTO]

    CLIENTE -- "1" --- R3{realiza}
    R3 -- "n" --- PEDIDO[PEDIDO]
    
    PEDIDO -- "1" --- R4{gera}
    R4 -- "1" --- ENTREGA[ENTREGA]
