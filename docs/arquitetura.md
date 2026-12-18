# Arquitetura do sistema

**Projeto:** OSCE Trainer
**Versão documental:** 1.4
**Data:** 2026-11-15
**Estilo:** monólito modular Django com arquitetura em camadas
**Stack definida:** Python, Django, Django Templates, Bootstrap 5, PostgreSQL e provedor de IA (LLM — **pendente: escolha do provedor/biblioteca**)

## 1. Objetivo arquitetural

Construir uma aplicação web de treinamento clínico individual, multiusuário e extensível. O produto não é um chatbot médico nem um sistema de gestão acadêmica.

Estudantes podem criar estações de diferentes especialidades e origens, executar tentativas independentes e receber avaliações vinculadas à rubrica utilizada. Síndrome Coronariana é o primeiro caso-piloto, não uma especialização do código. Tuberculose Pediátrica será o segundo teste de generalização.

## 2. Princípios

1. Separar responsabilidades em camadas.
2. Organizar o domínio por módulos de negócio, sem transformar cada responsabilidade técnica em um app Django.
3. Manter regras clínicas e de autorização no backend.
4. Tratar a IA como colaborador probabilístico, nunca como fonte de verdade clínica.
5. Preservar versões imutáveis e histórico de tentativas.
6. Usar persistência relacional para entidades e relacionamentos; JSONB para estruturas clínicas variáveis e validadas.
7. Aplicar isolamento de dados por proprietário.
8. Preferir soluções explícitas, testáveis e simples.
9. Não antecipar microserviços, mensageria distribuída, plugins ou abstrações sem necessidade comprovada.

## 3. Arquitetura em camadas

### 3.1. Domínio (`domain/`)

Responsabilidade: representar conceitos, invariantes e regras centrais do produto.

Módulos de domínio:
- `accounts`: identidade e conceitos de usuário/perfil.
- `stations`: estação, versão, procedência, caso clínico e critérios.
- `simulations`: tentativa, mensagens, ações e recursos solicitados.
- `evaluations`: avaliação e resultado por critério.

Os módulos de domínio não dependem da apresentação nem chamam diretamente o SDK do provedor de IA.

**Decisão pragmática Django:** modelos ORM podem residir nos módulos de domínio para aproveitar o Django sem duplicar modelos em uma camada de persistência separada. Isso cria acoplamento consciente ao ORM. Regras importantes não devem ficar espalhadas em templates e views.

### 3.2. Aplicação (`application/`)

Responsabilidade: coordenar casos de uso e transações.

Exemplos:
- criar/editar estação;
- validar completude;
- criar nova versão;
- duplicar estação;
- iniciar tentativa;
- processar mensagem;
- solicitar recurso clínico;
- encerrar tentativa;
- gerar avaliação;
- retomar tentativa aberta.

Pode conter serviços de aplicação, comandos, consultas e DTOs quando úteis. Não criar classe para cada CRUD simples. Não conter código HTTP, templates ou chamadas diretas espalhadas ao SDK do provedor de IA.

### 3.3. Infraestrutura (`infrastructure/`)

Responsabilidade: implementar integrações técnicas externas e detalhes operacionais.

No MVP:
- adaptador do provedor de IA;
- cliente e configuração do provedor;
- validação/serialização dos contratos externos;
- logging técnico e métricas de integração.

A integração fica isolada atrás de um contrato interno. Não haverá suporte multi-provider configurável no MVP.

### 3.4. Apresentação (`presentation/`)

Responsabilidade: interface e protocolo de interação com o usuário.

No MVP:
- Django Views;
- Forms;
- URLs;
- templates Django;
- Bootstrap 5;
- apresentação de validações e estados.

Views recebem requisições, validam entrada, invocam casos de uso e escolhem a resposta HTTP. Não devem conter regras clínicas, orquestração extensa ou chamadas diretas ao provedor de IA.

### 3.5. Configuração e composição (`config/`)

Contém settings, URLs raiz, ASGI/WSGI, registro de apps, composição e configurações por ambiente.

### Observações

- `domain/*` contém módulos registrados como Django apps quando precisarem de models, migrations e integração com o app registry.
- `application/*` agrupa casos de uso por módulo de negócio.
- `infrastructure/*` contém implementações de integrações externas.
- `presentation/*` concentra interface e protocolo HTTP.
- `config/*` compõe a aplicação Django.
- Não criar diretórios vazios antecipadamente. `selectors`, `services`, `ports`, `repositories` e DTOs só surgem quando houver necessidade.
- A pasta `apps/` não será usada como recipiente obrigatório de todas as responsabilidades.
- O uso de ORM no domínio é pragmático, não uma alegação de domínio puro independente do Django.

## 4. Direção das dependências

```text
presentation ───────> application ───────> domain
                         │
                         ▼
                   infrastructure
```

A aplicação define os contratos necessários para operações externas. A infraestrutura implementa esses contratos. A apresentação não acessa diretamente o SDK do provedor de IA.

Restrições:
- domínio não importa apresentação nem SDKs externos;
- aplicação não importa Views, Forms ou templates;
- apresentação não implementa regras de domínio;
- infraestrutura não decide regras clínicas;
- evitar dependências circulares entre módulos.

## 5. Modelo conceitual

| Entidade | Responsabilidade |
|---|---|
| `User` | Identidade, autenticação e perfil |
| `Station` | Identidade permanente e proprietário |
| `StationVersion` | Fotografia imutável da configuração |
| `ClinicalCase` | Dados clínicos estruturados da versão |
| `ChecklistCriterion` | Critério avaliativo da versão |
| `Attempt` | Execução independente de uma versão |
| `ConversationMessage` | Mensagem integral da tentativa |
| `RequestedResource` | Solicitação e liberação de exame/recurso |
| `Assessment` | Avaliação da tentativa |
| `CriterionAssessment` | Resultado e evidências por critério |

Relacionamentos:

```text
User 1 ── N Station
Station 1 ── N StationVersion
StationVersion 1 ── 1 ClinicalCase
StationVersion 1 ── N ChecklistCriterion
StationVersion 1 ── N Attempt
Attempt 1 ── N ConversationMessage
Attempt 1 ── N RequestedResource
Attempt 1 ── 0..1 Assessment
Assessment 1 ── N CriterionAssessment
```

Nomes e cardinalidades finais serão confirmados na modelagem física. Não criar entidades apenas para refletir cada substantivo documental.

### 5.1 Modelagem física proposta (pendente de aprovação)

#### Tabelas e colunas principais

```sql
-- users (estende AbstractUser ou User customizado)
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(150) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    is_staff BOOLEAN DEFAULT FALSE,  -- administrador
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- stations (identidade permanente)
CREATE TABLE stations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    specialty VARCHAR(100),
    target_audience VARCHAR(100),
    status VARCHAR(20) NOT NULL DEFAULT 'draft',  -- draft, published, archived
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    archived_at TIMESTAMPTZ
);

-- station_versions (configuração imutável)
CREATE TABLE station_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    station_id UUID NOT NULL REFERENCES stations(id) ON DELETE CASCADE,
    version_number INTEGER NOT NULL,  -- sequencial por station
    status VARCHAR(20) NOT NULL DEFAULT 'draft',  -- draft, published, superseded
    source_type VARCHAR(30) NOT NULL,  -- student_created, academic_material, adapted, imported
    source_reference TEXT,
    structured_by_id UUID REFERENCES users(id),
    clinical_validation_status VARCHAR(20) NOT NULL DEFAULT 'pending',  -- pending, validated, rejected, needs_revision
    validated_by_id UUID REFERENCES users(id),
    validated_at TIMESTAMPTZ,
    validation_notes TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    published_at TIMESTAMPTZ,
    superseded_at TIMESTAMPTZ,
    UNIQUE (station_id, version_number)
);

-- clinical_cases (dados clínicos estruturados - JSONB com schema)
CREATE TABLE clinical_cases (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    station_version_id UUID NOT NULL UNIQUE REFERENCES station_versions(id) ON DELETE CASCADE,
    presentation TEXT NOT NULL,  -- porta da estação
    instructions TEXT,
    patient_profile JSONB NOT NULL,  -- schema: PatientProfile
    history JSONB NOT NULL,  -- schema: ClinicalHistory
    vitals JSONB,  -- schema: Vitals (opcional global, obrigatório se cenário exige)
    physical_exam JSONB,  -- schema: PhysicalExam (opcional global)
    disclosure_rules JSONB NOT NULL DEFAULT '{}',  -- schema: DisclosureRules
    resources JSONB NOT NULL DEFAULT '[]',  -- schema: Resource[] (exames, resultados)
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- checklist_criteria
CREATE TABLE checklist_criteria (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    station_version_id UUID NOT NULL REFERENCES station_versions(id) ON DELETE CASCADE,
    code VARCHAR(20) NOT NULL,  -- ex: C01, C02
    description TEXT NOT NULL,
    order_index INTEGER NOT NULL DEFAULT 0,
    is_evaluable BOOLEAN NOT NULL DEFAULT TRUE,  -- false se limitação técnica conhecida
    non_evaluable_reason TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (station_version_id, code)
);

-- attempts
CREATE TABLE attempts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    station_version_id UUID NOT NULL REFERENCES station_versions(id) ON DELETE RESTRICT,
    student_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    status VARCHAR(20) NOT NULL DEFAULT 'in_progress',  -- in_progress, completed, abandoned, archived
    started_at TIMESTAMPTZ DEFAULT NOW(),
    completed_at TIMESTAMPTZ,
    abandoned_at TIMESTAMPTZ,
    archived_at TIMESTAMPTZ,
    recovery_window_expires_at TIMESTAMPTZ,  -- para retomada
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- conversation_messages
CREATE TABLE conversation_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    attempt_id UUID NOT NULL REFERENCES attempts(id) ON DELETE CASCADE,
    sequence INTEGER NOT NULL,  -- incremental por attempt
    role VARCHAR(20) NOT NULL,  -- student, patient, system
    content TEXT NOT NULL,
    intent_data JSONB,  -- resultado do IntentInterpreter (se role=student)
    action_data JSONB,  -- ação processada (se role=patient/system)
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (attempt_id, sequence)
);

-- requested_resources
CREATE TABLE requested_resources (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    attempt_id UUID NOT NULL REFERENCES attempts(id) ON DELETE CASCADE,
    message_id UUID NOT NULL REFERENCES conversation_messages(id),
    resource_type VARCHAR(50) NOT NULL,  -- lab, imaging, physical_exam, ecg, other
    resource_key VARCHAR(100) NOT NULL,  -- ex: troponina, ecg_12_derivacoes
    status VARCHAR(20) NOT NULL DEFAULT 'requested',  -- requested, released, denied, pending_clarification
    released_data JSONB,  -- dados liberados (se released)
    denial_reason TEXT,
    requested_at TIMESTAMPTZ DEFAULT NOW(),
    released_at TIMESTAMPTZ,
    idempotency_key VARCHAR(100) UNIQUE  -- attempt_id + sequence + resource_key
);

-- assessments
CREATE TABLE assessments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    attempt_id UUID NOT NULL UNIQUE REFERENCES attempts(id) ON DELETE CASCADE,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',  -- pending, completed, failed
    evaluator_type VARCHAR(20) NOT NULL,  -- ai, human
    evaluator_version VARCHAR(50),  -- versão do modelo/avaliador
    summary TEXT,
    started_at TIMESTAMPTZ DEFAULT NOW(),
    completed_at TIMESTAMPTZ,
    failed_at TIMESTAMPTZ,
    error_message TEXT
);

-- criterion_assessments
CREATE TABLE criterion_assessments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    assessment_id UUID NOT NULL REFERENCES assessments(id) ON DELETE CASCADE,
    criterion_id UUID NOT NULL REFERENCES checklist_criteria(id),
    classification VARCHAR(20) NOT NULL,  -- completed, partial, not_completed, not_evaluable
    evidence_refs UUID[] NOT NULL DEFAULT '{}',  -- IDs de conversation_messages
    justification TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (assessment_id, criterion_id)
);
```

#### Índices recomendados

```sql
-- Isolamento por proprietário (queries frequentes)
CREATE INDEX idx_stations_owner ON stations(owner_id);
CREATE INDEX idx_attempts_student ON attempts(student_id);
CREATE INDEX idx_attempts_station_version ON attempts(station_version_id);

-- Versionamento
CREATE INDEX idx_station_versions_station ON station_versions(station_id, version_number DESC);
CREATE INDEX idx_station_versions_status ON station_versions(status) WHERE status = 'published';

-- Tentativas e mensagens
CREATE INDEX idx_conversation_messages_attempt ON conversation_messages(attempt_id, sequence);
CREATE INDEX idx_requested_resources_attempt ON requested_resources(attempt_id);

-- Auditoria e recuperação
CREATE INDEX idx_attempts_status_recovery ON attempts(status, recovery_window_expires_at) 
    WHERE status IN ('abandoned', 'in_progress');
```

#### Schemas JSONB (propostos — requerem validação)

```json
// PatientProfile
{
  "name": "string",
  "age": "integer",
  "sex": "M|F|other",
  "persona": "string",
  "chief_complaint": "string"
}

// ClinicalHistory
{
  "present_illness": "string",
  "onset_minutes_ago": "integer",
  "location": "string",
  "radiation": "string",
  "quality": "string",
  "intensity": "integer",
  "associated_symptoms": ["string"],
  "past_medical": {"has_htn": "boolean", "medications": ["string"]},
  "social": {"smoking": "string", "alcohol": "string"},
  "family_history": "string",
  "allergies": ["string"]
}

// Vitals
{
  "bp_systolic": "integer",
  "bp_diastolic": "integer",
  "hr": "integer",
  "rr": "integer",
  "spo2": "integer",
  "temperature": "number"
}

// PhysicalExam
{
  "general": "string",
  "cardiac": "string",
  "pulmonary": "string",
  "abdominal": "string",
  "extremities": "string"
}

// DisclosureRules
{
  "vitals": {"auto_release": true},
  "physical_exam": {"requires_explicit_request": true},
  "lab_results": {"requires_explicit_request": true, "delay_minutes": 0},
  "ecg": {"requires_explicit_request": true, "never_release_findings": true}
}

// Resource (item do array resources)
{
  "type": "lab|imaging|physical_exam|ecg|other",
  "key": "string",
  "label": "string",
  "data": "object",  // resultado estruturado
  "available": "boolean"
}
```

## 6. Autoria, origem e procedência

Autoria e origem são conceitos diferentes.

- `Station.owner`: proprietário.
- `StationVersion.source_type`: origem do conteúdo daquela versão.
- `source_reference`: referência original, quando houver.
- `structured_by`: responsável pela estruturação.
- `created_at`: data de criação da versão.
- `clinical_validation_status`: situação de validação.
- `validation_notes`: observações e pendências.

Valores iniciais de `source_type`:
- `student_created`;
- `academic_material`;
- `adapted`;
- `imported`.

A procedência pertence à versão, pois uma versão futura pode ter origem ou adaptação diferente. Origem não significa validação clínica.

## 7. Versionamento e fotografia da tentativa

`Station` é identidade permanente. `StationVersion` é configuração imutável. `Attempt` referencia exatamente uma versão.

A versão preserva apresentação inicial, ficha clínica, recursos e resultados, regras de divulgação, comportamento do paciente, checklist e metadados de origem/validação.

Depois de utilizada, uma versão não pode ser sobrescrita. Alterações relevantes criam nova versão.

A tentativa preserva versão, transcrição integral, recursos solicitados/liberados, estado, timestamps e avaliação relacionada. Edições posteriores não alteram o histórico.

Não introduzir event sourcing no MVP.

## 8. Persistência relacional e JSONB

Relacional:
- usuários, estações, versões, critérios, tentativas, mensagens, recursos, avaliações e resultados.

JSONB:
- história da doença atual;
- antecedentes;
- sinais vitais;
- exame físico;
- resultados de exames;
- regras variáveis de divulgação;
- blocos clínicos específicos.

Cada estrutura JSON deve ter schema/versionamento de formato e validação no backend. Critérios, tentativas e mensagens continuam como entidades próprias.

## 9. Simulação e responsabilidades da IA

Componentes lógicos, não necessariamente classes ou apps separados:

| Componente | Responsabilidade |
|---|---|
| `IntentInterpreter` | Interpretar mensagem em intenção estruturada |
| `ClinicalStateManager` | Verificar validade da ação e disponibilidade do dado |
| `PatientSimulator` | Formular resposta natural com dados autorizados |
| `ResponseParser` | Validar formato e campos retornados |
| `StationEvaluator` | Avaliar tentativa encerrada segundo rubrica |

Fluxo:
1. Validar usuário, propriedade e estado da tentativa.
2. Persistir mensagem com estratégia de idempotência.
3. Interpretar intenção por contrato estruturado.
4. Validar intenção e suficiência da solicitação no backend.
5. Consultar somente dados necessários e autorizados.
6. Liberar ou negar recurso conforme configuração.
7. Formular resposta natural limitada aos dados liberados.
8. Validar e persistir resposta e ação.
9. Retornar resposta.

A ficha integral não deve ser enviada à IA em toda interação. Conteúdo cadastrado pelo usuário é dado não confiável, nunca instrução de sistema.

### 9.1 Contratos da integração com IA (schemas propostos)

> **Proposta sujeita a aprovação e definição de provedor.** Não escolher provedor/biblioteca por conta própria.

#### Entrada/Saída por componente

**IntentInterpreter**
```json
// Input
{
  "message": "string",
  "context": {
    "attempt_id": "uuid",
    "station_version_id": "uuid",
    "message_sequence": 12,
    "recent_messages": [{"role": "student|patient", "content": "..."}],
    "station_summary": "string"  // resumo mínimo do cenário, sem ficha completa
  }
}

// Output
{
  "intent": "ask_anamnesis|request_exam|request_physical|state_hypothesis|request_ecg|request_lab|end_station|other",
  "target_resource": "string|null",  // ex: "troponina", "ecg_12_derivacoes"
  "parameters": {},  // parâmetros extras se houver
  "confidence": 0.95
}
```

**ClinicalStateManager**
```json
// Input
{
  "intent": { ... },  // saída do IntentInterpreter
  "station_version_snapshot": {  // dados da versão no momento da tentativa
    "clinical_case_id": "uuid",
    "disclosure_rules": { ... },
    "resources": [ ... ]
  },
  "attempt_state": {
    "id": "uuid",
    "status": "in_progress",
    "released_resources": ["troponina"],
    "message_sequence": 12
  }
}

// Output
{
  "authorized": true,
  "data_released": { "vitals": {...}, "lab_results": {...} },
  "denial_reason": null
}
// Se não autorizado:
{ "authorized": false, "data_released": null, "denial_reason": "recurso_nao_disponivel|solicitacao_ambigua|nao_investigado" }
```

**PatientSimulator**
```json
// Input
{
  "intent": { ... },
  "authorized_data": { ... },  // saída do ClinicalStateManager
  "patient_profile": { "name": "...", "age": 58, "persona": "...", "chief_complaint": "..." },
  "conversation_history": [{"role": "...", "content": "..."}]
}

// Output
{
  "response_text": "string",  // fala do paciente
  "emotional_state": "ansioso|calmo|confuso|dor_intensa",
  "revealed_data_keys": ["vitals.bp", "history.onset"]  // chaves do authorized_data efetivamente citadas
}
```

**ResponseParser**
```json
// Input
{
  "raw_response": "string",  // resposta bruta da IA (PatientSimulator ou StationEvaluator)
  "expected_schema": "PatientResponse|EvaluationResult"
}

// Output
{
  "parsed": { ... },  // objeto validado conforme schema
  "valid": true,
  "errors": null
}
// Se inválido:
{ "parsed": null, "valid": false, "errors": ["campo response_text ausente", "emotional_state inválido"] }
```

**StationEvaluator**
```json
// Input
{
  "transcript": [{"role": "student|patient", "content": "...", "message_id": "uuid"}],
  "rubric": [{"criterion_id": "uuid", "code": "C01", "description": "...", "is_evaluable": true}],
  "station_version_snapshot": { ... }
}

// Output
{
  "criterion_assessments": [
    {
      "criterion_id": "uuid",
      "classification": "completed|partial|not_completed|not_evaluable",
      "evidence_refs": ["uuid_msg_1", "uuid_msg_3"],
      "justification": "A estudante perguntou pela localização e irradiação da dor (msg #1, #3), obtendo resposta compatível com dor típica."
    }
  ],
  "summary": "Síntese qualitativa global da consulta..."
}
```

## 10. Avaliação

Somente após encerramento explícito (`Attempt.status = completed`):
1. Bloquear novas mensagens de atendimento (lock por `attempt_id`).
2. Recuperar transcrição integral (`ConversationMessage` ordenados por `sequence`) e versão exata (`StationVersion`).
3. Recuperar critérios daquela versão (`ChecklistCriterion`).
4. Solicitar avaliação estruturada ao `StationEvaluator` (contrato IA).
5. Validar evidências contra mensagens reais (IDs devem existir na transcrição).
6. Persistir `Assessment` + `CriterionAssessment`.
7. Apresentar relatório.

Classificações:
- `completed`: Realizado;
- `partial`: Parcialmente realizado;
- `not_completed`: Não realizado;
- `not_evaluable`: Não foi possível avaliar (limitação técnica ou cenário não prevê).

Não inferir execução sem evidência. Não inventar pontuação sem fórmula oficial.

### 10.1 Critérios não avaliáveis

- `ChecklistCriterion.is_evaluable = false` quando limitação técnica conhecida na versão (ex: ECG gráfico não disponível).
- `CriterionAssessment.classification = not_evaluable` com `justification` citando a limitação.
- **Regra:** Não penalizar a estudante por `not_evaluable` (RB-039).

## 11. Resiliência, concorrência e idempotência

- Persistir mensagem antes da chamada externa (RB-029).
- Operações repetíveis devem possuir estratégia de idempotência (chave: `attempt_id`, `message_sequence`, `operation_type`).
- Evitar duplicação de resposta, ação ou liberação de exame (RB-065, RB-072).
- Falha do provedor de IA mantém tentativa recuperável (RB-071, RB-075).
- Não marcar interação concluída antes de validar e persistir a resposta.
- Tentativa interrompida (`abandoned`) pode ser retomada (`in_progress`) enquanto dentro da janela de recuperação e versão ainda válida (RB-060, seção 3.1 regras-de-negocio.md).
- Encerramento e avaliação devem impedir execução concorrente duplicada (lock por `attempt_id`, RB-073).
- Logs técnicos para investigação de falhas sem expor dados sensíveis (RB-074).
- Limites de consumo de IA por usuário/operação aplicados no backend (RB-069, RB-070).

### 11.1 Política de timeout, retry e idempotência (detalhamento)

Ver seção 7.1 de `regras-de-negocio.md` para princípios completos. Resumo arquitetural:

| Operação | Timeout | Retry | Idempotência | Notas |
|----------|---------|-------|--------------|-------|
| `IntentInterpreter` | pendente | Sim (leitura) | Chave: attempt_id + seq + interpret | Não altera estado |
| `ClinicalStateManager` | pendente | **Não** (escrita) | Chave: attempt_id + seq + release_resource | Libera recurso; duplicação perigosa |
| `PatientSimulator` | pendente | Sim (leitura) | Chave: attempt_id + seq + simulate | Não altera estado clínico |
| `StationEvaluator` | pendente | Sim (leitura) | Chave: attempt_id + evaluate | Avaliação pode ser retentada se `failed` |
| Persistência mensagem | — | — | `message_sequence` incremental por attempt | Base para todas as chaves |

**Pendências:** definir valores numéricos de timeout, parâmetros de backoff, janela de recuperação.

## 12. Interface e testes

Interface: Django Templates e Bootstrap 5. Telas: autenticação, dashboard, minhas estações, edição, simulação, avaliação, histórico e administração.

Testar isolamento, permissões, procedência, imutabilidade, duplicação, schemas, solicitações ambíguas, liberação de recursos, falhas do provedor de IA, retomada, idempotência, concorrência, encerramento, evidências e generalização dos dois casos-piloto.
