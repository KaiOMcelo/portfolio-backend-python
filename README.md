# portfolio-backend-python

# Projeto: Sistema de Gestão de Clínicas (SaaS) - FisioClinica

**Nota Importante:** Este é um repositório "vitrine" criado para demonstrar minhas habilidades e a arquitetura de um projeto comercial (FisioClinica). O código-fonte completo é de propriedade privada e não está público.

---

### 1. O Pitch: O que é o FisioClinica?

O FisioClinica é um sistema SaaS (Software as a Service) completo para gestão de clínicas de fisioterapia. O projeto foi desenvolvido de ponta a ponta com foco em escalabilidade, segurança e automação de pagamentos.

A plataforma permite que clínicas gerenciem pacientes, agendamentos, prontuários (anamnese) e, o mais importante, processem pagamentos de planos de assinatura de forma automatizada.

### 2. Arquitetura e Tecnologias Utilizadas

Este projeto foi construído utilizando um stack moderno focado em soluções em nuvem (Cloud-native):

* **Linguagem (Backend):** Python
* **Plataforma Cloud:** Google Cloud Platform (GCP)
* **Banco de Dados:** Firebase Firestore (NoSQL)
* **Autenticação:** Firebase Authentication (Gerenciamento de login, senha, perfis de usuário)
* **Armazenamento de Arquivos:** Firebase Storage (para upload de documentos e imagens)
* **Gateway de Pagamento:** API REST do Mercado Pago

### 3. Funcionalidades de Destaque

Este projeto resolve problemas complexos do mundo real:

* **Gestão de Assinaturas (Mercado Pago):**
    * Criação de planos de assinatura dinâmicos (ex: Plano Mensal, Trimestral).
    * Integração completa com a API do Mercado Pago para gerar links de pagamento.
    * Gerenciamento de status de pagamento via Webhooks (identificando pagamentos aprovados, pendentes ou rejeitados).
    * Lógica de negócio para liberar ou bloquear o acesso do usuário ao sistema com base no status da assinatura.
* **Gestão de Pacientes (CRUD):** Sistema completo para criar, ler, atualizar e deletar registros de pacientes, incluindo formulários de anamnese customizáveis.
* **Segurança:** Autenticação de usuários e regras de segurança no Firestore para garantir que um usuário só possa ver seus próprios dados (isolamento de *tenants*).

---

### 4. Demonstração de Código (Prova de Conceito)

Para demonstrar a habilidade técnica central do projeto (integração de pagamentos), abaixo está um *snippet* de código (limpo e anonimizado) que ilustra como a criação de um plano de assinatura é tratada no backend Python.

**Atenção:** Todas as chaves de API e IDs são fictícios e o código foi simplificado para fins de demonstração.

```python
# Exemplo de snippet: Criação de um Plano de Assinatura no Mercado Pago
# Este código demonstra o uso do SDK oficial do Mercado Pago no backend.

import mercadopago
import os

# --- Configuração de Segurança ---
# NUNCA exponha seu Access Token. 
# A boa prática é usar Variáveis de Ambiente.
# sdk = mercadopago.SDK(os.environ.get("MERCADOPAGO_ACCESS_TOKEN"))

# --- Dados Fictícios para o Exemplo ---
sdk = mercadopago.SDK("TEST-ACCESS-TOKEN-FICTICIO-123456")

def criar_plano_assinatura_demo(valor_plano, nome_plano):
    """
    Função backend para criar um novo plano de assinatura no Mercado Pago.
    """
    
    # Define os dados do plano
    plan_data = {
        "reason": nome_plano,
        "auto_recurring": {
            "frequency": 1,
            "frequency_type": "months",  # Define a recorrência como mensal
            "transaction_amount": valor_plano,
            "currency_id": "BRL"
        },
        "back_url": "[https://www.meusite.com/sucesso](https://www.meusite.com/sucesso)",  # URL de retorno
        "status": "active"
    }

    # Bloco try/except para tratamento de erros da API
    try:
        # Envia a requisição para a API do Mercado Pago
        plan_result = sdk.preapproval_plan().create(plan_data)
        
        # Se sucesso, retorna a URL de checkout para o cliente
        if plan_result["status"] == 201:
            init_point = plan_result["response"]["init_point"]
            print(f"Plano '{nome_plano}' criado com sucesso.")
            print(f"URL de pagamento: {init_point}")
            return init_point
        else:
            print(f"Erro ao criar plano: {plan_result}")
            return None

    except Exception as e:
        print(f"Erro de API ao criar o plano: {e}")
        return None

# --- Exemplo de uso ---
# criar_plano_assinatura_demo(99.90, "Plano Mensal - FisioClinica")
