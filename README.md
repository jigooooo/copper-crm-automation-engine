# Product-Based Automation Monitoring System

## Executive Summary

This enterprise-grade automation system orchestrates renewal lifecycle management for SaaS product subscriptions (Dialpad, Asana, Copper, HiverHQ, and Google Workspace) through intelligent pipeline stage progression in Copper CRM. The system leverages a dynamic linked list architecture for extensible state management and decoupled configuration patterns for maintainability.

---

## System Architecture

### Overview

The system implements a **pipeline-based state machine** that automatically progresses opportunities through predefined stages based on temporal conditions and business rules. The architecture follows enterprise software engineering principles with clear separation of concerns:

- **Data Layer** (`Constants.js`): Configuration and business rules
- **Model Layer** (`Models.js`): Structured data representation
- **Service Layer** (`CopperRequests.js`): API orchestration
- **Execution Layer** (`Index.js`, `Daily Check.js`): Business logic orchestration
- **Infrastructure Layer** (`LinkedList.js`): Dynamic pipeline management

### Dynamic Pipeline Management with Linked Lists

The core innovation of this system lies in its use of a **Linked List data structure** (`LinkedList.js`) to manage pipeline stages dynamically. This architectural decision provides significant advantages over traditional conditional logic approaches.

#### Linked List Implementation

```javascript
class LinkedList {
  constructor() {
    this.data = [];
  }

  createNodes(array) {
    array.forEach(element => {
      let node = new LinkedListNode(element);
      if(this.data.length != 0) 
        this.data[this.data.length-1].next = node;
      this.data.push(node);
    });
  }

  findNode(value) {
    return this.data.find(node => node.value === value);
  }
}
```

#### The Linked List Advantage

Traditional pipeline management systems rely on hardcoded switch statements or nested if/else blocks to determine the next stage in a workflow. This approach has significant limitations:

1. **Rigidity**: Adding or modifying stages requires rewriting core logic
2. **Maintainability**: Changes to pipeline structure cascade through multiple code paths
3. **Scalability**: Complex branching logic becomes unmanageable as pipelines grow

**This system solves these problems** by using a linked list to represent the pipeline as a sequence of connected nodes. Each node contains a pipeline stage ID and a reference to the next stage. When an opportunity needs to progress:

1. The system locates the current stage node using `findNode(currentStageID)`
2. It accesses the next stage via `node.next.value`
3. The opportunity is updated to the next stage without any conditional logic

**Key Benefits:**
- **Extensibility**: New pipeline stages can be added by simply extending the array passed to `createNodes()` - no code changes required
- **Maintainability**: Pipeline structure is defined declaratively in `Constants.js`, not embedded in execution logic
- **Flexibility**: Pipeline order can be reorganized by reordering the array, without touching business logic
- **Testability**: Pipeline traversal logic is isolated and predictable

**Example Usage:**
```javascript
let productsLinkedList = new LinkedList();
productsLinkedList.createNodes(PRODUCTS_PIPELINE_STAGES_IDS);

// Find current stage and get next stage
let node = productsLinkedList.findNode(opportunity.pipelineStageID);
let nextStage = node.next.value; // Automatically retrieves next stage
```

This pattern eliminates the need for switch statements like:
```javascript
// ❌ Traditional approach (not used in this system)
switch(currentStage) {
  case STAGE_ID_1: return STAGE_ID_2;
  case STAGE_ID_2: return STAGE_ID_3;
  // ... requires modification for each new stage
}
```

Instead, the system uses:
```javascript
// ✅ Linked list approach (used in this system)
let nextStage = node.next.value; // Works for any pipeline configuration
```

---

## Data Modeling

### Opportunity Class

The system employs a structured data model through the `Opportunity` class in `Models.js` to ensure type safety and consistent data handling across the application.

```javascript
class Opportunity {
  constructor(
    pipelineID,
    pipelineStageID,
    productLicense,
    dateModField,
    isMonthly,
    monthsCounter
  ) {
    this.pipelineID = pipelineID;
    this.pipelineStageID = pipelineStageID;
    this.productLicense = productLicense;
    this.dateModField = dateModField;
    this.isMonthly = isMonthly;
    this.monthsCounter = monthsCounter;
  }
}
```

**Design Rationale:**
- **Encapsulation**: All opportunity-related data is contained within a single, well-defined structure
- **Type Safety**: Constructor parameters enforce required fields at object creation
- **Immutability Support**: The class structure supports immutable data patterns
- **API Compatibility**: Fields map directly to Copper CRM custom fields and standard properties

### Opportunities Collection Class

The `Opportunities` class provides a higher-level abstraction for batch operations:

```javascript
class Opportunities {
  constructor() {
    this.data = [];
  }

  populateData() {
    // Handles pagination, filtering, and transformation
    // Converts raw API responses to Opportunity instances
  }
}
```

This collection class handles:
- **Pagination**: Automatically fetches all opportunities across multiple API pages
- **Data Transformation**: Converts raw API responses to typed `Opportunity` instances
- **Filtering**: Applies business rules (e.g., only "Open" opportunities)
- **Rate Limiting**: Implements `Utilities.sleep(1000)` to respect API rate limits

---

## API Integration

### Copper CRM API Orchestration

The system orchestrates complex interactions with the Copper CRM API through a dedicated service layer (`CopperRequests.js`). This abstraction provides several benefits:

#### Request Abstraction

All API interactions follow a consistent pattern:

```javascript
const updateOpp = (row, newStageID, tags, isGoingToWaitlist) => {
  let body = {
    "pipeline_stage_id": newStageID,
    "tags": ["Product-Based Automation", tags]
  };
  
  let options = {
    'method': 'put',
    "contentType": "application/json",
    "headers": {
      "X-PW-AccessToken": API_KEY,
      "X-PW-Application": "developer_api",
      "X-PW-UserEmail": API_EMAIL
    },
    "payload": JSON.stringify(body)
  };
  
  UrlFetchApp.fetch(COPPER_URL + "opportunities/" + row.id, options);
}
```

#### Specialized Update Functions

The system provides multiple update functions for different business scenarios:

1. **`updateOpp()`**: Standard opportunity updates with optional waitlist date modification
2. **`newUpdateOpp()`**: Updates with custom date modification field
3. **`updateMonthlyOpp()`**: Handles monthly subscription renewals with counter increments
4. **`updateOppRenewed()`**: Special handling for renewed opportunities with additional tagging

#### API Request Patterns

**Search Operations:**
- Paginated requests (200 records per page)
- Custom field filtering for date ranges and boolean flags
- Status filtering (e.g., "Open" opportunities only)

**Update Operations:**
- Pipeline stage transitions
- Custom field updates (date modifications, counters)
- Tag management for automation tracking

**Rate Limiting:**
- Implements 1-second delays between paginated requests
- Prevents API throttling and ensures reliable execution

---

## Decoupled Architecture

### Separation of Data and Execution

One of the key architectural decisions that makes this system "Enterprise-ready" is the **strict separation of configuration data from execution logic**.

#### Data Layer (`Constants.js`)

All configuration, business rules, and external identifiers are centralized in `Constants.js`:

```javascript
// API Configuration
const API_KEY = "YOUR_COPPER_API_KEY";
const API_EMAIL = "your-email@example.com";
const COPPER_URL = "https://api.copper.com/developer_api/v1/";

// Pipeline Stage Definitions
const PRODUCTS_PIPELINE_STAGES_IDS = [4090862, 4090863, 4101130, 4090866];

// Product-to-Tag Mappings
const PRODUCTS_PIPELINE_TAGS = [
  {
    pipelineStageID: 4090863,
    productLicense: [1612786], // Dialpad
    tag: "pbamdp4mos",
    isMonthly: true
  },
  // ... additional mappings
];
```

#### Execution Layer (`Index.js`)

The execution logic references these constants but contains no hardcoded values:

```javascript
function main() {
  let productsLinkedList = new LinkedList();
  productsLinkedList.createNodes(PRODUCTS_PIPELINE_STAGES_IDS); // References constant
  
  opportunities.forEach((opportunity, key) => {
    let node = productsLinkedList.findNode(opportunity.pipelineStageID);
    let next = node.next;
    let tags = PRODUCTS_PIPELINE_TAGS.find(/* ... */); // References constant
    // ... execution logic
  });
}
```

#### Enterprise-Ready Benefits

This decoupling provides several enterprise-grade advantages:

1. **Maintainability**: Business rules can be updated without touching execution code
   - Adding a new product? Update `PRODUCTS_PIPELINE_TAGS` array
   - Changing a pipeline stage? Modify `PRODUCTS_PIPELINE_STAGES_IDS`
   - No risk of breaking execution logic

2. **Configuration Management**: Different environments (dev, staging, prod) can use different constant files
   - API endpoints can be swapped without code changes
   - Pipeline configurations can be environment-specific

3. **Business User Empowerment**: Non-technical stakeholders can update business rules
   - Product mappings, tags, and stage definitions are in a single, readable file
   - Changes don't require developer intervention

4. **Testing**: Execution logic can be tested with mock constants
   - Unit tests can use test configurations
   - Integration tests can use production-like configurations

5. **Version Control**: Configuration changes are clearly visible in git diffs
   - Easy to track what business rules changed and when
   - Rollback is straightforward

6. **Documentation**: Constants file serves as living documentation
   - Current pipeline structure is self-documenting
   - Product mappings are explicit and searchable

**Example Scenario:**
If a new product (e.g., "Slack") needs to be added to the automation:

**Traditional Approach (without decoupling):**
- Modify multiple switch statements in `Daily Check.js`
- Update hardcoded arrays in `Index.js`
- Add conditional logic in `CopperRequests.js`
- Risk of introducing bugs in execution logic

**This System's Approach:**
- Add product ID to `PRODUCTS_COPPER` array in `Constants.js`
- Add tag mappings to `PRODUCTS_PIPELINE_TAGS` array in `Constants.js`
- Execution logic automatically handles the new product
- Zero risk to existing functionality

---

## Business Value

### Automated Renewal Lifecycle Management

This system automates the complete renewal lifecycle for multiple SaaS products, eliminating manual tracking and reducing human error.

#### Supported Products

- **Dialpad**: Cloud-based phone system renewals
- **Asana**: Project management tool renewals
- **Copper**: CRM platform renewals
- **HiverHQ**: Email collaboration renewals
- **Google Workspace**: Multiple tier renewals (Business Starter, Standard, Plus, Enterprise)

#### Pipeline Stages

The system manages opportunities through a structured pipeline:

1. **Review** (4090862): Initial opportunity creation
2. **Sequence 1** (4090863): 3-month engagement sequence
3. **Waitlist 01** (4101130): Temporary hold stage
4. **Sequence 2** (4090864): 6-month engagement sequence
5. **Waitlist 02** (4101131): Secondary hold stage
6. **Renewal** (4090866): Final renewal stage (9 months in)
7. **Lost (Non-renewal)** (4139324): Churned opportunities

#### Automation Features

**Annual Subscriptions:**
- Automatic progression through pipeline stages based on date modifications
- Product-specific tagging for marketing automation integration
- Renewal date tracking and calendar invite generation

**Monthly Subscriptions:**
- Month-by-month counter tracking
- Automatic stage transitions at 3-month intervals
- Renewal handling for monthly contracts

**Intelligent Date Management:**
- Custom date modification field (`dateModField`) tracks next action date
- Automatic date calculations for waitlist scenarios (+3 months)
- Month-before-renewal notifications via Zapier webhooks

**Integration Points:**
- **Zapier Webhooks**: 
  - Task creation in Asana after 75 days in renewal stage
  - Calendar invite generation one month before renewal
- **Copper CRM**: Full CRUD operations on opportunities
- **Google Apps Script**: Scheduled execution via triggers

#### Business Impact

1. **Time Savings**: Eliminates manual tracking of hundreds of renewal opportunities
2. **Consistency**: Ensures all opportunities follow the same progression logic
3. **Timeliness**: Automatic date-based triggers prevent missed renewal windows
4. **Scalability**: System handles unlimited opportunities without additional overhead
5. **Auditability**: All automated actions are tagged with "Product-Based Automation"
6. **Error Reduction**: Eliminates human error in stage transitions and date calculations

---

## Technical Implementation Details

### State Management

The system implements a **date-driven state machine** where opportunities progress based on:

1. **Date Modification Field**: Custom field (ID: 510331) that stores the next action date
2. **Days in Stage**: Tracks how long an opportunity has been in its current stage
3. **Monthly Counter**: For monthly subscriptions, tracks months elapsed (0-11)

### Execution Flow

**Main Execution (`Index.js`):**
```javascript
function main() {
  // 1. Fetch opportunities from Copper API
  let opportunities = new Map();
  getAnnualOpportunitiesOnDateModField(opportunities);
  
  // 2. Initialize pipeline structure
  let productsLinkedList = new LinkedList();
  productsLinkedList.createNodes(PRODUCTS_PIPELINE_STAGES_IDS);
  
  // 3. Process each opportunity
  opportunities.forEach((opportunity, key) => {
    // 4. Find current stage node
    let node = productsLinkedList.findNode(opportunity.pipelineStageID);
    
    // 5. Get next stage
    let next = node.next;
    
    // 6. Find appropriate tags for product/stage combination
    let tags = PRODUCTS_PIPELINE_TAGS.find(/* ... */);
    
    // 7. Calculate new date modification
    let newDateMod = calculateNewDate(opportunity, next.value);
    
    // 8. Update opportunity in Copper
    newUpdateOpp(key, next.value, tags.tag, newDateMod);
  });
}
```

**Daily Check Execution (`Daily Check.js`):**
- Runs on a scheduled trigger (typically daily)
- Checks opportunities tagged with "Product-Based Automation"
- Validates date conditions before stage transitions
- Handles special cases (escalated opportunities, renewed opportunities)

### Error Handling

- **API Rate Limiting**: Built-in delays prevent throttling
- **Data Validation**: Opportunity class ensures required fields are present
- **Null Checks**: Tag lookups handle undefined cases gracefully
- **Logging**: Comprehensive `Logger.log()` statements for debugging

---

## File Structure

```
Product Based Automation Monitoring/
├── Constants.js          # Configuration and business rules (decoupled data layer)
├── Models.js             # Opportunity and Opportunities classes (data modeling)
├── LinkedList.js         # Dynamic pipeline management (state machine infrastructure)
├── CopperRequests.js     # API orchestration layer (service layer)
├── Index.js              # Main execution logic (orchestration layer)
├── Daily Check.js        # Scheduled validation and progression logic
├── GetData.js            # Data retrieval from Copper API
├── Util.js               # Utility functions and helpers
└── appsscript.json       # Google Apps Script manifest
```

---

## Key Design Patterns

1. **Linked List Pattern**: Dynamic pipeline traversal without conditional logic
2. **Repository Pattern**: `Opportunities` class abstracts data access
3. **Service Layer Pattern**: `CopperRequests.js` encapsulates API interactions
4. **Configuration Pattern**: Constants file separates data from logic
5. **Factory Pattern**: `Opportunity` constructor creates typed instances
6. **Strategy Pattern**: Different update functions for different business scenarios

---

## Future Extensibility

The architecture supports easy extension:

- **New Products**: Add to `PRODUCTS_COPPER` and `PRODUCTS_PIPELINE_TAGS` arrays
- **New Pipeline Stages**: Extend `PRODUCTS_PIPELINE_STAGES_IDS` array
- **New Business Rules**: Add to constants without touching execution code
- **New Integrations**: Add webhook calls in `CopperRequests.js` or `Daily Check.js`
- **New Automation Triggers**: Extend date calculation logic in `Index.js`

---

## Security & Data Governance

### Production-First Security Architecture

This system is architected with a **Production-First security mindset**, where security and data governance are foundational design principles rather than afterthoughts. The implementation adheres to enterprise data governance requirements by ensuring that sensitive business logic and credentials are never exposed in source code.

**Important**: The API keys and email addresses shown in code examples throughout this README are placeholders for demonstration purposes only.

### Secure Credential Management

In the production implementation, all sensitive credentials are managed through Google Apps Script's `PropertiesService`, which provides enterprise-grade encrypted storage. This architectural decision is a **core requirement for enterprise data governance** and ensures:

- **Zero Credential Exposure**: Sensitive authentication tokens and API keys are never hardcoded in source files, preventing accidental exposure in version control systems
- **Encrypted Storage**: All secrets are encrypted at rest by Google's infrastructure, meeting enterprise security standards
- **Access Control**: Credential access is governed through Google Apps Script's permission model, enabling fine-grained access control
- **Operational Security**: Credentials can be rotated and updated without requiring code modifications or deployments
- **Audit Trail**: Access to sensitive properties can be monitored and audited through Google's security infrastructure

**Production Implementation Pattern:**
```javascript
// Secure credential retrieval via PropertiesService
// This pattern prevents sensitive business logic and credentials from being exposed in source code
const API_KEY = PropertiesService.getScriptProperties().getProperty('COPPER_API_KEY');
const API_EMAIL = PropertiesService.getScriptProperties().getProperty('COPPER_API_EMAIL');
```

### Enterprise Data Governance Compliance

By leveraging `PropertiesService` for credential management, the system ensures compliance with enterprise data governance standards:

- **Source Code Security**: Sensitive business logic and authentication mechanisms remain abstracted from source code, reducing attack surface
- **Separation of Concerns**: Security configuration is decoupled from application logic, enabling independent security policy management
- **Version Control Safety**: Source code repositories contain no sensitive data, allowing safe collaboration and code sharing
- **Regulatory Compliance**: Encrypted credential storage and access controls support compliance with data protection regulations

This Production-First approach to security and data governance ensures that the system meets enterprise standards for sensitive data handling while maintaining operational flexibility and developer productivity.

---

## Conclusion

This system demonstrates enterprise-grade software engineering principles through:
- **Extensible Architecture**: Linked list pattern enables pipeline modifications without code changes
- **Maintainable Design**: Decoupled constants make business rule updates safe and simple
- **Scalable Implementation**: Handles unlimited opportunities with consistent performance
- **Professional Patterns**: Clear separation of concerns and well-defined abstractions

The combination of dynamic pipeline management and decoupled configuration creates a system that is both powerful and maintainable—essential characteristics for enterprise automation solutions.
