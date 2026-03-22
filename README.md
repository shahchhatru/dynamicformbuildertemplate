# Dynamic Form Builder System — Requirements Document

> **Project:** LLPBMIS Form Configuration Engine
> **Status:** Planning Phase
> **Last Updated:** March 2026

---

## 1. Problem Statement

Currently, every form field change (label, visibility rule, option list, validation) requires a frontend code modification and redeployment. Business logic for field visibility, role-based rendering, and conditional sections is hardcoded across multiple React files using JavaScript functions, spread operators, and inline ternaries — none of which can be stored or modified without developer intervention.

**Goal:** Decouple form structure from application code. Store form schemas in the database. Provide an admin UI to build and modify forms visually. Serve assembled, role-aware form JSON from the backend. The frontend form library renders whatever JSON it receives — no redeployment needed.

---

## 2. System Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│  ADMIN PANEL: Visual Form Builder (Drag & Drop)                  │
│  ┌──────────┐   ┌──────────────┐   ┌──────────────────────────┐ │
│  │ Form     │   │ Decision     │   │ Section JSON             │ │
│  │ Pieces   │   │ Diamond      │   │ Editor                   │ │
│  │ Palette  │   │ Node Editor  │   │ (field config)           │ │
│  └────┬─────┘   └──────┬───────┘   └────────────┬─────────────┘ │
│       │                │                         │               │
│       ▼                ▼                         ▼               │
│                  SAVE TO BACKEND                                 │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                    POST /api/admin/forms
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  BACKEND: Form Assembly Engine                                   │
│                                                                  │
│  ┌─────────────────┐   ┌──────────────────┐                     │
│  │ form_sections    │   │ form_decision    │                     │
│  │ (JSONB schema)   │   │ _nodes (tree)    │                     │
│  └────────┬─────────┘   └────────┬─────────┘                     │
│           │                      │                               │
│           ▼                      ▼                               │
│        Assembly Engine: walk decision tree                       │
│        → evaluate SQL/expressions per node                       │
│        → concatenate winning JSON blocks                         │
│        → resolve labels by language                              │
│        → return final FormUIType[]                               │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                    GET /api/forms/:formKey?projectId=X
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  FRONTEND: Extended Form Library                                 │
│                                                                  │
│  Receives JSON → resolves component registry                     │
│                → resolves declarative validators                  │
│                → resolves declarative conditions                  │
│                → evaluates visibleWhen / disabledWhen             │
│                → renders <FormUI items={schema} context={ctx} /> │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3. Frontend: Visual Form Builder (Admin Panel)

### 3.1 Recommended React Libraries

| Library | Purpose | Why |
|---------|---------|-----|
| **@dnd-kit/core** + **@dnd-kit/sortable** | Drag and drop | Lightweight, accessible, framework-agnostic sensors, best React DnD library as of 2025. Tree-sortable support for nested structures. No legacy API baggage like react-beautiful-dnd (unmaintained). |
| **reactflow** (v11+) | Decision tree / flowchart canvas | Renders the diamond-node decision graph. Nodes are custom React components. Built-in edge routing, zoom, pan. Used by n8n, Activepieces-style UIs. MIT licensed. |
| **@monaco-editor/react** | JSON/SQL editor panels | For editing raw JSON schema or SQL conditions in decision nodes. Syntax highlighting, validation. |
| **zustand** or existing store | Builder state management | Lightweight, pairs with your existing @llpbmis/store pattern. |
| **react-hook-form** (optional) | Admin form fields only | For the builder's own config panels (not the dynamic forms). |

### 3.2 Builder UI Layout

```
┌─────────────────────────────────────────────────────────────────┐
│  HEADER: Form Name / Version / Save / Preview / Publish         │
├──────────┬──────────────────────────────────────┬───────────────┤
│          │                                      │               │
│  PIECE   │        CANVAS                        │  CONFIG       │
│  PALETTE │        (ReactFlow)                   │  PANEL        │
│          │                                      │               │
│  ┌─────┐ │   ┌───────┐    ┌───────┐            │  Selected     │
│  │Text │ │   │Block A│───▶│Block B│            │  node/piece   │
│  ├─────┤ │   └───────┘    └───┬───┘            │  properties   │
│  │Drop │ │                    │                 │               │
│  ├─────┤ │                ◇ Diamond             │  ┌─────────┐  │
│  │Radio│ │               ╱         ╲            │  │ Field   │  │
│  ├─────┤ │          true╱           ╲false      │  │ Config  │  │
│  │Check│ │         ┌───────┐    ┌───────┐       │  │ Panel   │  │
│  ├─────┤ │         │Block C│    │Block D│       │  └─────────┘  │
│  │File │ │         └───┬───┘    └───┬───┘       │               │
│  ├─────┤ │             └──────┬─────┘           │  ┌─────────┐  │
│  │Num  │ │                    │                 │  │Validator│  │
│  ├─────┤ │               ┌───────┐              │  │ Rules   │  │
│  │Date │ │               │Block E│              │  └─────────┘  │
│  ├─────┤ │               └───────┘              │               │
│  │Multi│ │                                      │  ┌─────────┐  │
│  ├─────┤ │                                      │  │Condition│  │
│  │Array│ │                                      │  │ Editor  │  │
│  ├─────┤ │                                      │  └─────────┘  │
│  │◇ Dia│ │                                      │               │
│  └─────┘ │                                      │               │
│          │                                      │               │
├──────────┴──────────────────────────────────────┴───────────────┤
│  PREVIEW: Live rendered form (read-only, uses actual FormUI)    │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 Piece Types in Palette

**Form Field Pieces** (drag onto a Section Block):

| Piece | Maps to InputType | Config Options |
|-------|-------------------|----------------|
| Text Input | `text` | label_en, label_ne, placeholder_en, placeholder_ne, defaultValue, validators[] |
| Number Input | `number` | label, placeholder, min, max, validators[] |
| Dropdown | `dropdown` | label, options[], placeholder, asyncOptions config |
| Multi Dropdown | `multiDropDown` | label, options[], placeholder |
| Radio | `radio` | label, options[] |
| Checkbox | `checkbox` | label, options[] |
| Nested Checkbox | `RadioNestedCheckbox` | label, options[] with subOptions |
| Date Picker | `datepicker` | label, minDate |
| File Upload | `file` / `multifile` | label, acceptType |
| Rich Editor | `editor` | label |
| Array (repeater) | `array` | subInputs[], subGridCol |
| Custom Component | `custom` | component (registry key), props |
| Conditional | `conditional` | conditionalInput, conditionExpr, subType |
| Map Input | `mapInput` | label |
| Phone Number | `phoneNumber` | label |
| Range | `range` | label, min, max |
| Label (display) | `label` | label |

**Structural Pieces** (containers):

| Piece | Purpose |
|-------|---------|
| Section Block | A `FormUIType` container with gridCol, title, name |
| Group | Wraps fields in a `type: "group"` with a name for form state nesting |
| Diamond (Decision Node) | Branches the flow — configure SQL or expression condition, true/false paths |

### 3.4 Builder Interactions

- **Drag field piece → onto Section Block**: Adds a `FormItemType` entry to that section's `inputs[]`
- **Drag Section Block → onto Canvas**: Adds a new `FormUIType` node in the flow
- **Drag Diamond → onto Canvas**: Inserts a decision node; user configures condition and connects true/false edges to section blocks
- **Click any piece**: Opens Config Panel on right with all editable properties
- **Click Diamond node**: Opens Condition Editor (expression builder for simple rules, Monaco SQL editor for complex queries)
- **Preview button**: Calls the backend assembly endpoint with mock context, renders result using actual `<FormUI />`

### 3.5 Condition Editor (Diamond Config)

Two modes:

**Simple Mode (Expression Builder):**
```
┌────────────────────────────────────────────┐
│  IF   [field ▼]  [operator ▼]  [value   ] │
│       user.role   equals        municipality│
│                                            │
│  ☐ AND  [field ▼]  [operator ▼]  [value ] │
│  ☐ OR   [field ▼]  [operator ▼]  [value ] │
└────────────────────────────────────────────┘
```

Operators: `equals`, `notEquals`, `includes`, `notIncludes`, `in`, `notIn`, `exists`, `notExists`, `greaterThan`, `lessThan`

**Advanced Mode (SQL):**
```
┌────────────────────────────────────────────┐
│  Available variables: ${userId} ${projectId}│
│  ${userRole} ${ministryId} ${districtId}   │
│                                            │
│  ┌──────────────────────────────────────┐  │
│  │ SELECT EXISTS(                       │  │
│  │   SELECT 1 FROM projects             │  │
│  │   WHERE id = ${projectId}            │  │
│  │   AND municipality_id IS NOT NULL    │  │
│  │ ) as result                          │  │
│  └──────────────────────────────────────┘  │
│                                            │
│  [Test Query]  Result: true ✅              │
└────────────────────────────────────────────┘
```

---

## 4. Frontend: Form Library Extensions

These are the changes needed in the `@llpbmis/form` and `@llpbmis/form-core` libraries to support backend-driven schemas.

### 4.1 Component Registry

```typescript
// form-core/componentRegistry.ts

type ComponentRegistry = Record<string, React.ComponentType<any>>;

const COMPONENT_REGISTRY: ComponentRegistry = {};

export function registerComponent(key: string, component: React.ComponentType<any>) {
  COMPONENT_REGISTRY[key] = component;
}

export function getComponent(key: string): React.ComponentType<any> | undefined {
  return COMPONENT_REGISTRY[key];
}

// Usage in app initialization:
registerComponent("ministriesDropdown", MinistriesDropDown);
registerComponent("districtDropdown", DistrictDropDown);
registerComponent("departmentDropdown", DepartmentDropDown);
registerComponent("cascadingDropdown", CustomDropDown);
registerComponent("infrastructureCategory", InfrastructureCategoryDropDown);
registerComponent("remarksInput", RemarksInput);
registerComponent("remarkList", RemarkList);
```

**FormUI resolution:** When `FormItemType.component` is a string, resolve via registry. Fall back to `CustomComponent` if provided directly (backward compatibility).

### 4.2 Declarative Validators

New type added to `FormItemType`:

```typescript
type ValidatorRule = {
  rule: "required" | "requiredArray" | "regex" | "min" | "max" 
      | "minLength" | "maxLength" | "email" | "phone" | "match";
  pattern?: string;       // regex pattern string
  value?: number;         // for min, max, minLength, maxLength
  matchField?: string;    // for "match" rule — field name to match against
  message: string;        // error message on failure
  successMessage?: string;
};
```

Library resolves at render time:

```typescript
function resolveValidators(rules: ValidatorRule[]): (value: any, formState?: any) => string | undefined {
  return (value, formState) => {
    for (const rule of rules) {
      const error = evaluateRule(rule, value, formState);
      if (error) return error;
    }
    return undefined;
  };
}

function evaluateRule(rule: ValidatorRule, value: any, formState?: any): string | undefined {
  switch (rule.rule) {
    case "required":
      return (!value && value !== 0) ? rule.message : undefined;
    case "requiredArray":
      return (!Array.isArray(value) || value.length === 0) ? rule.message : undefined;
    case "regex":
      return !new RegExp(rule.pattern!).test(String(value || "")) ? rule.message : undefined;
    case "min":
      return (Number(value) < rule.value!) ? rule.message : undefined;
    case "max":
      return (Number(value) > rule.value!) ? rule.message : undefined;
    case "minLength":
      return (String(value || "").length < rule.value!) ? rule.message : undefined;
    case "maxLength":
      return (String(value || "").length > rule.value!) ? rule.message : undefined;
    case "email":
      return !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(String(value || "")) ? rule.message : undefined;
    case "match":
      return (value !== formState?.[rule.matchField!]) ? rule.message : undefined;
    default:
      return undefined;
  }
}
```

### 4.3 Declarative Conditions

New type added to `FormItemType`:

```typescript
type ConditionExpression = {
  operator: "equals" | "notEquals" | "includes" | "notIncludes" 
          | "in" | "notIn" | "exists" | "notExists"
          | "greaterThan" | "lessThan" | "and" | "or";
  field?: string;               // cross-field reference
  value?: any;                  // single value comparison
  values?: any[];               // for in/notIn
  conditions?: ConditionExpression[];  // for and/or compound
};
```

Resolver:

```typescript
function resolveCondition(expr: ConditionExpression): (val: any, formState?: any) => boolean {
  return (val, formState) => evaluateCondition(expr, val, formState);
}

function evaluateCondition(expr: ConditionExpression, val: any, formState?: any): boolean {
  const targetVal = expr.field ? getNestedValue(formState, expr.field) : val;
  
  switch (expr.operator) {
    case "equals":      return targetVal === expr.value;
    case "notEquals":   return targetVal !== expr.value;
    case "includes":    return Array.isArray(targetVal) && targetVal.includes(expr.value);
    case "notIncludes": return !Array.isArray(targetVal) || !targetVal.includes(expr.value);
    case "in":          return (expr.values || []).includes(targetVal);
    case "notIn":       return !(expr.values || []).includes(targetVal);
    case "exists":      return targetVal != null && targetVal !== "";
    case "notExists":   return targetVal == null || targetVal === "";
    case "greaterThan": return Number(targetVal) > Number(expr.value);
    case "lessThan":    return Number(targetVal) < Number(expr.value);
    case "and":         return (expr.conditions || []).every(c => evaluateCondition(c, val, formState));
    case "or":          return (expr.conditions || []).some(c => evaluateCondition(c, val, formState));
    default:            return true;
  }
}
```

### 4.4 Visibility & Disabled Rules

New fields on `FormItemType`:

```typescript
type VisibilityRule = {
  source: "form" | "context";   // where to read the field value from
  field: string;                 // dot-notation path, e.g., "user.role"
} & ConditionExpression;

// Added to FormItemType:
{
  visibleWhen?: VisibilityRule;
  disabledWhen?: VisibilityRule;
}
```

### 4.5 Async Options

New field on `FormItemType` for dropdowns that fetch options from API:

```typescript
type AsyncOptionsConfig = {
  endpoint: string;              // e.g., "/api/ministries"
  labelField: string;            // field name in response for display text
  valueField: string;            // field name in response for value
  labelField_ne?: string;        // nepali label field
  dependsOn?: string;            // form field name for cascading
  dependsOnParam?: string;       // query param name, e.g., "ministry_id"
  searchable?: boolean;
};
```

### 4.6 FormUI Context Prop

```typescript
// New prop on FormUI
interface FormUIProps {
  items: FormUIType[];
  isDisabled?: boolean;
  context?: Record<string, any>;   // NEW: passed for visibleWhen/disabledWhen evaluation
}
```

### 4.7 Backward Compatibility

All new fields are optional. Existing forms that use `validator`, `condition`, `CustomComponent` directly continue to work. The resolver checks:

1. If `component` (string) exists and `CustomComponent` does not → resolve from registry
2. If `validators` (array) exists and `validator` (function) does not → resolve to function
3. If `conditionExpr` (object) exists and `condition` (function) does not → resolve to function
4. Existing function-based fields always take priority (no breaking changes)

---

## 5. Backend: Form Storage & Assembly Engine

### 5.1 Database Schema

```sql
-- Stores form JSON blocks (the rectangles in the flowchart)
CREATE TABLE form_sections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_key VARCHAR(100) NOT NULL,
    version INT NOT NULL DEFAULT 1,
    schema JSONB NOT NULL,                 -- FormUIType[] fragment with label_en/label_ne
    description TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    created_by INT REFERENCES users(id),
    UNIQUE(section_key, version)
);

-- Stores decision tree nodes (the diamonds in the flowchart)
CREATE TABLE form_decision_nodes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    form_key VARCHAR(100) NOT NULL,        -- which form this belongs to
    node_order INT NOT NULL,               -- execution order within same parent
    
    -- Tree structure for nesting
    parent_node_id UUID REFERENCES form_decision_nodes(id),
    parent_branch VARCHAR(5),              -- 'true' | 'false'
    
    -- Condition evaluation
    condition_type VARCHAR(20) NOT NULL,   -- 'always' | 'expression' | 'sql'
    condition_sql TEXT,                    -- parameterized SQL with ${variable} placeholders
    condition_expression JSONB,            -- ConditionExpression object
    
    -- Branch targets
    on_true_section_id UUID REFERENCES form_sections(id),
    on_false_section_id UUID REFERENCES form_sections(id),
    
    description TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    
    UNIQUE(form_key, parent_node_id, node_order)
);

-- Available context variables for SQL templates
CREATE TABLE form_context_variables (
    id SERIAL PRIMARY KEY,
    variable_name VARCHAR(50) NOT NULL UNIQUE,
    source VARCHAR(20) NOT NULL,           -- 'token' | 'query' | 'computed'
    description TEXT
);

-- Seed: always-available variables
INSERT INTO form_context_variables (variable_name, source, description) VALUES
('userId',         'token',    'Decoded from JWT, always available'),
('userRole',       'token',    'User role from JWT'),
('language',       'token',    'User language preference'),
('projectId',      'query',    'From route param or query string'),
('ministryId',     'computed', 'From user profile ministry.id'),
('districtId',     'computed', 'From user profile district.id'),
('municipalityId', 'computed', 'From user profile municipality.id');
```

### 5.2 Stored Schema Format (label_en / label_ne)

All text fields in the JSONB schema use dual-language keys. The backend resolves them before returning.

```json
{
  "gridCol": "auto auto",
  "type": "group",
  "name": "onboarding",
  "inputs": [
    {
      "type": "text",
      "name": "project_name_in_english",
      "label_en": "Project Name in English",
      "label_ne": "परियोजनाको नाम अंग्रेजीमा",
      "placeholder_en": "Enter project name",
      "placeholder_ne": "परियोजनाको नाम लेख्नुहोस्",
      "validators": [
        { "rule": "required", "message": "Name in english is required" }
      ]
    },
    {
      "type": "dropdown",
      "name": "development_dimension",
      "label_en": "Development Dimension",
      "label_ne": "विकासको आयाम",
      "options": [
        { "value": "economic", "text_en": "Economic Development", "text_ne": "आर्थिक विकास" },
        { "value": "social", "text_en": "Social Development", "text_ne": "सामाजिक विकास" }
      ]
    }
  ]
}
```

### 5.3 Assembly Engine

The backend walks the decision tree recursively:

1. **Fetch all nodes** for a `form_key` in one query (ordered by `node_order`)
2. **Group nodes** by `parent_node_id` + `parent_branch`
3. **Walk from root** (nodes with `parent_node_id = NULL`)
4. **For each node**, evaluate condition:
   - `always` → true
   - `expression` → evaluate ConditionExpression against context object
   - `sql` → replace `${variable}` with parameterized `$1, $2...`, execute, read `result` column
5. **Concat** the winning branch's `form_section.schema` into the output array
6. **Recurse** into child nodes of the winning branch
7. **Continue** to next sibling node at same level (this is the "rejoin" behavior)
8. **Resolve labels** based on `language` in context before returning

### 5.4 SQL Template Safety

- All `${variable}` placeholders are replaced with positional parameters (`$1`, `$2`)
- Values are passed as a parameter array — never string-concatenated
- Stored SQL is validated on save: must be a `SELECT` returning `result` column
- `INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `TRUNCATE` are rejected at save time
- Unknown variable names throw an error at assembly time

### 5.5 API Endpoints

```
GET  /api/forms/:formKey?projectId=X
     → Assembles and returns final FormUIType[] for the current user

GET  /api/admin/forms
     → Lists all form_keys with their decision trees

GET  /api/admin/forms/:formKey
     → Returns full decision tree + section schemas for builder UI

POST /api/admin/forms/:formKey
     → Saves/updates decision tree + section schemas from builder UI

POST /api/admin/forms/:formKey/preview
     → Assembles form with provided mock context (for builder preview)

GET  /api/admin/forms/variables
     → Returns available context variables for SQL editor autocomplete

POST /api/admin/forms/:formKey/test-condition
     → Tests a SQL condition with provided context, returns true/false
```

---

## 6. Data Flow — End to End

### 6.1 Admin Creates a Form

```
Admin opens Builder → drags pieces onto canvas → configures fields → 
adds diamond nodes with conditions → connects branches → clicks Save

POST /api/admin/forms/general_information
Body: {
  sections: [
    { section_key: "onboarding_base", schema: [...] },
    { section_key: "municipality_fields", schema: [...] },
    { section_key: "regular_fields", schema: [...] },
    ...
  ],
  decision_tree: [
    { node_order: 1, condition_type: "always", on_true_section: "onboarding_base" },
    { node_order: 2, condition_type: "sql", 
      condition_sql: "SELECT EXISTS(...) as result",
      on_true_section: "municipality_fields", 
      on_false_section: "regular_fields" },
    ...
  ]
}
```

### 6.2 User Opens a Form

```
Frontend: GET /api/forms/general_information?projectId=123
  ↓
Backend: Decode JWT → build context → walk decision tree → assemble JSON
  ↓
Response: { 
  schema: FormUIType[],        // fully assembled, labels resolved
  context: { userRole, hasMunicipalityId, ... }  // safe subset for visibleWhen
}
  ↓
Frontend: <FormUI items={schema} context={context} />
  ↓
Form Library: resolve component registry, validators, conditions → render
```

---

## 7. Migration Strategy

### Phase 1: Form Library Extensions (No backend needed)

- Add component registry system
- Add declarative validators (ValidatorRule[])
- Add declarative conditions (ConditionExpression)
- Add visibleWhen / disabledWhen
- Add asyncOptions support
- Add context prop to FormUI
- Ensure full backward compatibility with existing function-based fields
- **Test:** Refactor one existing form (e.g., BasisOfProjectSelection) to use declarative syntax while keeping it hardcoded in frontend. Verify identical behavior.

### Phase 2: Backend Storage & Assembly

- Create database tables
- Build assembly engine with SQL template resolver
- Build admin API endpoints
- **Test:** Store the BasisOfProjectSelection form in DB, serve via API, render on frontend. Compare output with Phase 1.

### Phase 3: Visual Builder (Admin Panel)

- Build drag-and-drop UI with @dnd-kit + reactflow
- Build config panels for field editing
- Build condition editor (simple + SQL modes)
- Build preview panel using actual FormUI
- **Test:** Recreate GeneralForm and ModerationStatus forms entirely through the builder UI.

### Phase 4: Full Migration

- Migrate all hardcoded forms to database
- Remove generator functions from frontend code
- Establish admin workflow for form changes (edit → preview → publish)

---

## 8. Frontend Library Summary

### Required npm packages (Admin Builder)

| Package | Version | Purpose |
|---------|---------|---------|
| `@dnd-kit/core` | ^6.x | Core drag and drop engine |
| `@dnd-kit/sortable` | ^8.x | Sortable lists for field ordering within sections |
| `@dnd-kit/utilities` | ^3.x | CSS transform utilities |
| `reactflow` | ^11.x | Flowchart canvas for decision tree visualization |
| `@monaco-editor/react` | ^4.x | Code editor for SQL conditions and raw JSON editing |
| `zustand` | ^4.x | Builder state management (or use existing store) |

### No changes needed (existing dependencies)

| Package | Currently used for |
|---------|-------------------|
| `semantic-ui-react` | Select, Dropdown components (used by custom components in registry) |
| `@llpbmis/form` | FormUI renderer — extended, not replaced |
| `@llpbmis/form-core` | useFormInput, useFormValue, Group — unchanged |
| `@llpbmis/store` | useSelector — unchanged |

---

## 9. Form Section JSON Schema Reference

This section defines the exact shape of JSON stored in `form_sections.schema` (JSONB column). This is the contract between the backend store and the frontend renderer.

### Top Level: FormUIType

```jsonc
{
  "gridCol": "auto auto",               // CSS grid template columns
  "title": "Section Title (optional)",   // rendered as section header
  "title_en": "English Title",           // bilingual, resolved by backend
  "title_ne": "नेपाली शीर्षक",
  "type": "group",                       // "group" | "array" | "conditionalArray" | "conditional" | undefined
  "name": "section_name",               // form state namespace
  "className": "custom-class",          // optional CSS class
  "inputs": [/* FormItemType[] */]
}
```

### Field Level: FormItemType

```jsonc
{
  "type": "text",                                // InputType enum
  "name": "field_name",                          // unique within section
  "label_en": "English Label",
  "label_ne": "नेपाली लेबल",
  "placeholder_en": "English placeholder",
  "placeholder_ne": "नेपाली placeholder",
  "defaultValue": "",
  "disabled": false,
  "hidden": false,
  "className": "custom-class",

  // Validators (serializable)
  "validators": [
    { "rule": "required", "message": "This field is required" },
    { "rule": "regex", "pattern": "^[0-9]+$", "message": "Numbers only" },
    { "rule": "min", "value": 0, "message": "Must be positive" }
  ],

  // Conditional rendering (serializable)
  "conditionalInput": "other_field_name",
  "conditionExpr": { 
    "operator": "equals", 
    "value": "Yes" 
  },

  // Visibility (serializable, evaluated on frontend with context)
  "visibleWhen": {
    "source": "context",
    "field": "hasMunicipalityId",
    "operator": "equals",
    "value": false
  },

  // Disabled state (serializable)
  "disabledWhen": {
    "source": "context",
    "field": "user.role",
    "operator": "equals",
    "value": "projectEvaluator"
  },

  // Options (for dropdown, radio, checkbox)
  "options": [
    { 
      "value": "option1", 
      "text_en": "English Text",    // resolved to "text" by backend
      "text_ne": "नेपाली",
      "key": "option1",
      "subOptions": [
        { "value": "sub1", "label_en": "Sub English", "label_ne": "Sub नेपाली" }
      ]
    }
  ],

  // Async options (for API-driven dropdowns)
  "asyncOptions": {
    "endpoint": "/api/ministries",
    "labelField": "name",
    "labelField_ne": "config.name_np",
    "valueField": "id",
    "dependsOn": "ministry_id",
    "dependsOnParam": "ministry_id"
  },

  // Custom registered component
  "component": "ministriesDropdown",
  "props": {
    "placeholder": "Select Ministry"
  },

  // Sub-inputs (for array type)
  "subInputs": [/* recursive FormItemType[] */],
  "subGridCol": "auto auto",
  "subName": "sub_field"
}
```

---

## 10. Decision Node Configuration Reference

### Expression Condition (stored in `condition_expression` JSONB)

```jsonc
// Simple
{ "operator": "equals", "field": "userRole", "value": "municipalityUser" }

// Compound AND
{
  "operator": "and",
  "conditions": [
    { "operator": "equals", "field": "userRole", "value": "municipalityUser" },
    { "operator": "exists", "field": "municipalityId" }
  ]
}

// Compound OR
{
  "operator": "or",
  "conditions": [
    { "operator": "equals", "field": "userRole", "value": "projectEntry" },
    { "operator": "equals", "field": "userRole", "value": "projectVerifier" }
  ]
}
```

### SQL Condition (stored in `condition_sql` TEXT)

```sql
-- Must return a single column named "result" (boolean)
-- ${variables} are replaced with parameterized values at runtime

-- Example: Check if project has municipality
SELECT EXISTS(
  SELECT 1 FROM projects 
  WHERE id = ${projectId} AND municipality_id IS NOT NULL
) as result

-- Example: Check user permission for ministry
SELECT EXISTS(
  SELECT 1 FROM user_ministries 
  WHERE user_id = ${userId} AND ministry_id = ${ministryId}
) as result

-- Example: Check if project is in evaluation stage
SELECT (stage >= 3) as result 
FROM projects WHERE id = ${projectId}
```

### Validation Rules for Stored SQL

On save, the backend validates:

- Must contain `as result` (returns boolean)
- Must start with `SELECT` (after trimming whitespace)
- Must NOT contain: `INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `TRUNCATE`, `GRANT`, `REVOKE`
- All `${variable}` names must exist in `form_context_variables` table
- Query is executed with a dry-run using `EXPLAIN` to validate syntax

---

## 11. Open Questions / Future Considerations

1. **Versioning workflow:** Should the builder support draft/published states? Can admins roll back to a previous version if a form change breaks something?

2. **Form submission validation on backend:** Currently all validation is frontend-only. Should the backend also validate submitted form data against the stored validators? (Recommended for security, but adds complexity.)

3. **Audit trail:** Should form schema changes be logged with who changed what and when?

4. **Multi-tenant:** If multiple provinces or departments use this system, should each have isolated form configurations?

5. **Performance:** For forms with many SQL-condition diamonds, should the backend batch SQL queries or cache assembled results per user-role?

6. **Builder permissions:** Who can access the form builder? Should there be a separate role like `formAdmin`?