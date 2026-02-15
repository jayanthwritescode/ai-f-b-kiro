# Mercury — System Design Document

## System Overview

Mercury is a modular, cloud-native AI platform that transforms raw transactional data into actionable market intelligence. The system combines statistical forecasting, economic modeling, and large language model orchestration to deliver insights through a conversational interface.

The architecture prioritizes:
- Modularity: Each analytical engine operates independently
- Explainability: All outputs include reasoning and confidence metrics
- Speed: Sub-3-second response times for interactive queries
- Simplicity: Minimal infrastructure for hackathon viability

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     USER INTERFACE LAYER                     │
│  ┌─────────────────┐         ┌──────────────────────┐      │
│  │  Web Dashboard  │         │   AI Copilot Chat    │      │
│  │  (React + D3)   │         │   (Chat Interface)   │      │
│  └────────┬────────┘         └──────────┬───────────┘      │
└───────────┼───────────────────────────────┼──────────────────┘
            │                               │
            └───────────────┬───────────────┘
                            │ HTTPS/REST
┌───────────────────────────┼──────────────────────────────────┐
│                    API GATEWAY LAYER                          │
│              (FastAPI / Express + Auth)                       │
└───────────────────────────┬──────────────────────────────────┘
                            │
            ┌───────────────┼───────────────┐
            │               │               │
┌───────────▼────┐  ┌───────▼──────┐  ┌────▼──────────┐
│   COPILOT      │  │   ANALYTICS  │  │   DATA        │
│ ORCHESTRATOR   │  │   API        │  │   INGESTION   │
│                │  │              │  │   SERVICE     │
│ - Query parse  │  │ - REST       │  │               │
│ - Intent route │  │ - Batch      │  │ - CSV upload  │
│ - Response gen │  │ - Export     │  │ - Validation  │
└───────┬────────┘  └───────┬──────┘  └────┬──────────┘
        │                   │              │
        │    ┌──────────────┴──────┬───────┘
        │    │                     │
┌───────▼────▼─────────────────────▼───────────────────────────┐
│                   ANALYTICAL ENGINES                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  FORECASTING │  │   PRICING    │  │    RISK      │       │
│  │    ENGINE    │  │   ENGINE     │  │  ANALYZER    │       │
│  │              │  │              │  │              │       │
│  │ - Prophet    │  │ - Elasticity │  │ - Volatility │       │
│  │ - ARIMA      │  │ - Optimizer  │  │ - Scoring    │       │
│  │ - ETS        │  │ - Simulator  │  │ - Alerts     │       │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘       │
│         │                 │                  │               │
│         └─────────────────┼──────────────────┘               │
│                           │                                  │
│                  ┌────────▼────────┐                         │
│                  │     MARGIN      │                         │
│                  │   SIMULATOR     │                         │
│                  │                 │                         │
│                  │ - Scenario calc │                         │
│                  │ - Sensitivity   │                         │
│                  └────────┬────────┘                         │
└───────────────────────────┼──────────────────────────────────┘
                            │
┌───────────────────────────▼──────────────────────────────────┐
│                      DATA LAYER                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  PostgreSQL  │  │    Redis     │  │   S3/Blob    │       │
│  │              │  │              │  │              │       │
│  │ - Transact.  │  │ - Cache      │  │ - Raw files  │       │
│  │ - Forecasts  │  │ - Sessions   │  │ - Exports    │       │
│  │ - Metadata   │  │ - Results    │  │ - Logs       │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│                    EXTERNAL SERVICES                          │
│  ┌──────────────────────────────────────────────────┐        │
│  │  LLM Provider (OpenAI / Anthropic / Local)       │        │
│  │  - Query understanding                            │        │
│  │  - Response generation                            │        │
│  │  - Explanation synthesis                          │        │
│  └──────────────────────────────────────────────────┘        │
└──────────────────────────────────────────────────────────────┘
```

## Component Breakdown

### 1. Data Layer

**Purpose**: Persistent storage for transactional data, analytical outputs, and system metadata.

**Components**:

**PostgreSQL Database**
- Schema: `transactions`, `products`, `forecasts`, `risk_scores`, `scenarios`
- Indexes: SKU, date, tenant_id
- Partitioning: By date for transaction tables
- Retention: 2 years historical data

**Redis Cache**
- Forecast results (TTL: 24 hours)
- Copilot session state (TTL: 1 hour)
- Frequently accessed aggregations
- Rate limiting counters

**Object Storage (S3/Azure Blob)**
- Raw CSV uploads
- Exported reports
- Model artifacts
- Audit logs

**Data Models**:

```sql
-- Core transaction table
transactions (
  id UUID PRIMARY KEY,
  sku VARCHAR(50),
  date DATE,
  quantity INTEGER,
  price DECIMAL(10,2),
  cost DECIMAL(10,2),
  created_at TIMESTAMP
)

-- Forecast outputs
forecasts (
  id UUID PRIMARY KEY,
  sku VARCHAR(50),
  forecast_date DATE,
  horizon_days INTEGER,
  predicted_quantity DECIMAL(10,2),
  lower_bound DECIMAL(10,2),
  upper_bound DECIMAL(10,2),
  confidence_level DECIMAL(3,2),
  model_type VARCHAR(20),
  created_at TIMESTAMP
)

-- Risk scores
risk_scores (
  id UUID PRIMARY KEY,
  sku VARCHAR(50),
  score INTEGER,
  volatility_component DECIMAL(5,2),
  uncertainty_component DECIMAL(5,2),
  elasticity_component DECIMAL(5,2),
  inventory_component DECIMAL(5,2),
  calculated_at TIMESTAMP
)
```

### 2. Forecasting Engine

**Purpose**: Generate demand predictions using time-series models.

**Approach**:

**Model Selection Logic**:
1. Data profiling: Analyze series length, seasonality, trend
2. Model candidates: Prophet (default), ARIMA (stationary), ETS (exponential smoothing)
3. Validation: Rolling window cross-validation
4. Selection: Lowest MAPE on validation set

**Prophet Implementation** (Primary):
```python
from prophet import Prophet

def generate_forecast(sku_data, horizon_days=30):
    # Prepare data
    df = sku_data[['date', 'quantity']].rename(
        columns={'date': 'ds', 'quantity': 'y'}
    )
    
    # Configure model
    model = Prophet(
        seasonality_mode='multiplicative',
        yearly_seasonality=True,
        weekly_seasonality=True,
        daily_seasonality=False,
        changepoint_prior_scale=0.05  # Regularization
    )
    
    # Fit and predict
    model.fit(df)
    future = model.make_future_dataframe(periods=horizon_days)
    forecast = model.predict(future)
    
    return {
        'forecast': forecast[['ds', 'yhat', 'yhat_lower', 'yhat_upper']],
        'components': model.plot_components(forecast),
        'accuracy': calculate_mape(df, forecast)
    }
```

**Anomaly Detection**:
- Z-score method: Flag points > 3 standard deviations
- Isolation Forest: Detect multivariate outliers
- Manual flags: User-marked promotions, stockouts

**Output Format**:
```json
{
  "sku": "PROD-12345",
  "forecast_date": "2026-02-15",
  "horizon": 30,
  "predictions": [
    {
      "date": "2026-02-16",
      "quantity": 145.2,
      "lower_80": 132.1,
      "upper_80": 158.3,
      "lower_95": 125.4,
      "upper_95": 165.0
    }
  ],
  "accuracy_metrics": {
    "mape": 12.4,
    "rmse": 18.7,
    "directional_accuracy": 0.85
  },
  "model": "prophet",
  "generated_at": "2026-02-15T10:30:00Z"
}
```

### 3. Pricing Engine

**Purpose**: Calculate price elasticity and recommend optimal pricing.

**Elasticity Calculation**:

```python
import numpy as np
from scipy import stats

def calculate_elasticity(sku_data):
    # Log-log regression: log(Q) = a + b*log(P)
    # Elasticity = b
    
    log_price = np.log(sku_data['price'])
    log_quantity = np.log(sku_data['quantity'])
    
    # Remove outliers
    mask = (log_quantity > -np.inf) & (log_price > -np.inf)
    
    # OLS regression
    slope, intercept, r_value, p_value, std_err = stats.linregress(
        log_price[mask], 
        log_quantity[mask]
    )
    
    return {
        'elasticity': slope,
        'r_squared': r_value**2,
        'p_value': p_value,
        'significant': p_value < 0.05,
        'interpretation': interpret_elasticity(slope)
    }

def interpret_elasticity(e):
    if abs(e) < 0.5:
        return 'inelastic'
    elif abs(e) < 1.0:
        return 'unit_elastic'
    else:
        return 'elastic'
```

**Price Optimization**:

```python
def optimize_price(current_price, elasticity, cost, objective='revenue'):
    if objective == 'revenue':
        # Revenue-maximizing price: P* = -1/elasticity * cost
        optimal = -1 / elasticity if elasticity < -1 else current_price
    elif objective == 'margin':
        # Margin-maximizing price (simplified)
        optimal = cost / (1 + 1/elasticity)
    
    # Apply constraints
    optimal = max(cost * 1.2, min(optimal, current_price * 2))
    
    return {
        'recommended_price': round(optimal, 2),
        'expected_quantity_change': elasticity * (optimal/current_price - 1),
        'expected_revenue_change': calculate_revenue_delta(
            current_price, optimal, elasticity
        )
    }
```

**Simulation Logic**:
- Input: Price change (% or absolute)
- Calculate: Quantity impact using elasticity
- Output: Revenue, margin, volume deltas

### 4. Risk Analyzer

**Purpose**: Quantify uncertainty and volatility for decision support.

**Risk Score Formula**:

```python
def calculate_risk_score(sku_data, forecast_data):
    # Component 1: Demand Volatility (0-25 points)
    cv = sku_data['quantity'].std() / sku_data['quantity'].mean()
    volatility_score = min(cv * 50, 25)
    
    # Component 2: Forecast Uncertainty (0-25 points)
    ci_width = (forecast_data['upper_95'] - forecast_data['lower_95']).mean()
    mean_forecast = forecast_data['predicted_quantity'].mean()
    uncertainty_score = min((ci_width / mean_forecast) * 50, 25)
    
    # Component 3: Price Sensitivity (0-25 points)
    elasticity = get_elasticity(sku_data['sku'])
    sensitivity_score = min(abs(elasticity) * 25, 25)
    
    # Component 4: Inventory Exposure (0-25 points)
    days_of_supply = calculate_days_of_supply(sku_data)
    if days_of_supply > 90:
        exposure_score = 25
    elif days_of_supply > 60:
        exposure_score = 15
    elif days_of_supply > 30:
        exposure_score = 5
    else:
        exposure_score = 0
    
    total_score = (
        volatility_score + 
        uncertainty_score + 
        sensitivity_score + 
        exposure_score
    )
    
    return {
        'total_score': int(total_score),
        'risk_level': classify_risk(total_score),
        'components': {
            'volatility': volatility_score,
            'uncertainty': uncertainty_score,
            'sensitivity': sensitivity_score,
            'exposure': exposure_score
        },
        'drivers': rank_drivers({
            'volatility': volatility_score,
            'uncertainty': uncertainty_score,
            'sensitivity': sensitivity_score,
            'exposure': exposure_score
        })
    }

def classify_risk(score):
    if score < 33:
        return 'LOW'
    elif score < 67:
        return 'MEDIUM'
    else:
        return 'HIGH'
```

**Alert Thresholds**:
- High risk: Score > 67
- Increasing risk: 20+ point increase in 7 days
- Forecast miss: Actual > 2x upper bound or < 0.5x lower bound

### 5. Margin Simulator

**Purpose**: Model financial outcomes across scenarios.

**Calculation Engine**:

```python
def simulate_scenario(base_data, adjustments):
    # Base metrics
    base_price = base_data['price']
    base_quantity = base_data['quantity']
    base_cost = base_data['cost']
    
    # Apply adjustments
    new_price = base_price * (1 + adjustments.get('price_change_pct', 0))
    new_cost = base_cost * (1 + adjustments.get('cost_change_pct', 0))
    
    # Demand impact (using elasticity)
    elasticity = get_elasticity(base_data['sku'])
    price_change_pct = (new_price / base_price) - 1
    quantity_change_pct = elasticity * price_change_pct
    new_quantity = base_quantity * (1 + quantity_change_pct)
    
    # Override if volume assumption provided
    if 'volume_assumption' in adjustments:
        new_quantity = adjustments['volume_assumption']
    
    # Calculate metrics
    revenue = new_price * new_quantity
    cogs = new_cost * new_quantity
    gross_profit = revenue - cogs
    gross_margin_pct = (gross_profit / revenue) * 100
    
    # Comparison to base
    base_revenue = base_price * base_quantity
    base_cogs = base_cost * base_quantity
    base_gross_profit = base_revenue - base_cogs
    
    return {
        'scenario_name': adjustments.get('name', 'Unnamed'),
        'assumptions': adjustments,
        'outputs': {
            'price': new_price,
            'quantity': new_quantity,
            'revenue': revenue,
            'cogs': cogs,
            'gross_profit': gross_profit,
            'gross_margin_pct': gross_margin_pct
        },
        'deltas': {
            'revenue_change': revenue - base_revenue,
            'revenue_change_pct': ((revenue / base_revenue) - 1) * 100,
            'profit_change': gross_profit - base_gross_profit,
            'margin_change_bps': (gross_margin_pct - 
                                  (base_gross_profit/base_revenue)*100) * 100
        }
    }
```

**Sensitivity Analysis**:
- Vary each input ±10%, ±20%
- Calculate output range
- Rank variables by impact (tornado chart data)

### 6. AI Copilot Orchestration Layer

**Purpose**: Translate natural language queries into analytical operations.

**Architecture**:

```
User Query → Intent Classification → Parameter Extraction → 
Engine Routing → Result Synthesis → Response Generation
```

**Implementation**:

```python
from openai import OpenAI

class CopilotOrchestrator:
    def __init__(self):
        self.client = OpenAI()
        self.tools = self.define_tools()
    
    def define_tools(self):
        return [
            {
                "type": "function",
                "function": {
                    "name": "get_forecast",
                    "description": "Get demand forecast for a SKU",
                    "parameters": {
                        "type": "object",
                        "properties": {
                            "sku": {"type": "string"},
                            "horizon_days": {"type": "integer"}
                        },
                        "required": ["sku"]
                    }
                }
            },
            {
                "type": "function",
                "function": {
                    "name": "simulate_price_change",
                    "description": "Simulate impact of price adjustment",
                    "parameters": {
                        "type": "object",
                        "properties": {
                            "sku": {"type": "string"},
                            "price_change_pct": {"type": "number"}
                        },
                        "required": ["sku", "price_change_pct"]
                    }
                }
            },
            {
                "type": "function",
                "function": {
                    "name": "get_risk_scores",
                    "description": "Get risk scores for SKUs",
                    "parameters": {
                        "type": "object",
                        "properties": {
                            "min_score": {"type": "integer"},
                            "category": {"type": "string"}
                        }
                    }
                }
            }
        ]
    
    def process_query(self, user_message, conversation_history):
        messages = conversation_history + [
            {"role": "user", "content": user_message}
        ]
        
        # LLM determines which tool to call
        response = self.client.chat.completions.create(
            model="gpt-4-turbo",
            messages=messages,
            tools=self.tools,
            tool_choice="auto"
        )
        
        # Execute tool calls
        if response.choices[0].message.tool_calls:
            results = []
            for tool_call in response.choices[0].message.tool_calls:
                function_name = tool_call.function.name
                arguments = json.loads(tool_call.function.arguments)
                
                # Route to appropriate engine
                result = self.execute_tool(function_name, arguments)
                results.append(result)
            
            # Generate natural language response
            final_response = self.synthesize_response(
                user_message, results, messages
            )
            return final_response
        
        return response.choices[0].message.content
    
    def execute_tool(self, function_name, arguments):
        if function_name == "get_forecast":
            return forecasting_engine.get_forecast(**arguments)
        elif function_name == "simulate_price_change":
            return pricing_engine.simulate(**arguments)
        elif function_name == "get_risk_scores":
            return risk_analyzer.get_scores(**arguments)
    
    def synthesize_response(self, query, results, context):
        # Generate explanation with data
        synthesis_prompt = f"""
        User asked: {query}
        
        Analysis results: {json.dumps(results, indent=2)}
        
        Provide a clear, actionable response that:
        1. Directly answers the question
        2. Highlights key insights
        3. Explains the reasoning
        4. Suggests next steps if appropriate
        
        Be concise and business-focused.
        """
        
        response = self.client.chat.completions.create(
            model="gpt-4-turbo",
            messages=context + [
                {"role": "system", "content": synthesis_prompt}
            ]
        )
        
        return {
            'message': response.choices[0].message.content,
            'data': results,
            'visualizations': self.generate_viz_configs(results)
        }
```

**Query Examples**:
- "What's the forecast for SKU-123 next week?" → `get_forecast(sku="SKU-123", horizon_days=7)`
- "Show high-risk items" → `get_risk_scores(min_score=67)`
- "Simulate 15% price increase on SKU-456" → `simulate_price_change(sku="SKU-456", price_change_pct=0.15)`

## Data Flow

### Forecast Generation Flow

```
1. User uploads CSV → Data Ingestion Service
2. Validation & parsing → PostgreSQL (transactions table)
3. Scheduled job triggers → Forecasting Engine
4. Engine fetches SKU data → Runs Prophet model
5. Forecast results → PostgreSQL (forecasts table) + Redis cache
6. Dashboard polls → API returns cached forecast
7. Visualization renders → User sees chart
```

### Copilot Query Flow

```
1. User types question → Frontend sends to API Gateway
2. Auth validation → Copilot Orchestrator
3. LLM analyzes query → Determines intent & parameters
4. Orchestrator routes → Appropriate engine(s)
5. Engine executes → Returns structured data
6. Orchestrator synthesizes → LLM generates response
7. Response + data → Frontend renders answer + viz
8. Session state → Redis (for follow-ups)
```

### Risk Alert Flow

```
1. Scheduled job (daily) → Risk Analyzer
2. Analyzer fetches → Latest forecasts + transactions
3. Calculates scores → Compares to thresholds
4. High-risk detected → Alert queue
5. Notification service → Email/dashboard badge
6. User clicks alert → Copilot pre-loaded with context
```

## Tech Stack Recommendation

### Frontend
- Framework: React 18 + TypeScript
- UI Library: Tailwind CSS + shadcn/ui
- Charts: Recharts or Chart.js
- State: Zustand or React Query
- Chat UI: Custom component with streaming support

### Backend
- API Framework: FastAPI (Python) or Express (Node.js)
- Language: Python 3.11+ (for ML libraries)
- API Docs: OpenAPI/Swagger auto-generated
- Auth: JWT tokens (simple implementation)

### AI/ML Layer
- Forecasting: Prophet, statsmodels
- LLM: OpenAI GPT-4-turbo (or Anthropic Claude)
- Orchestration: LangChain or custom function calling
- Embeddings: Not required for MVP

### Database
- Primary: PostgreSQL 15+ (with TimescaleDB extension optional)
- Cache: Redis 7+
- Object Storage: AWS S3 or local filesystem (hackathon)

### Infrastructure
- Hosting: Vercel (frontend) + Railway/Render (backend)
- Container: Docker + docker-compose
- CI/CD: GitHub Actions (optional)
- Monitoring: Simple logging to stdout

### Development Tools
- Package Manager: Poetry (Python) or npm (Node)
- Linting: Ruff (Python), ESLint (JS)
- Testing: pytest, Jest (minimal for hackathon)
- Version Control: Git + GitHub

## Security Considerations

### Authentication & Authorization
- JWT-based authentication
- API key for LLM provider (environment variable)
- No user registration required (demo mode)
- Session timeout: 1 hour

### Data Protection
- No PII collection
- Synthetic data only (clearly labeled)
- HTTPS enforced in production
- Database credentials in environment variables
- No data sharing between demo sessions

### Input Validation
- CSV upload: File size limit (10MB), format validation
- Query input: Length limits, SQL injection prevention
- API rate limiting: 100 requests/minute per session

### Audit & Compliance
- Log all queries (anonymized)
- Track model predictions for accuracy monitoring
- No GDPR concerns (synthetic data)
- Open source license compliance

## Deployment Architecture (MVP)

### Local Development
```
docker-compose up
├── postgres:15 (port 5432)
├── redis:7 (port 6379)
├── backend:latest (port 8000)
└── frontend:dev (port 3000)
```

### Production (Hackathon Demo)
```
Frontend: Vercel (auto-deploy from main branch)
Backend: Railway (Dockerfile deployment)
Database: Railway PostgreSQL (free tier)
Cache: Railway Redis (free tier)
Storage: Railway volumes or S3 free tier
```

### Environment Variables
```
# Backend
DATABASE_URL=postgresql://user:pass@host:5432/mercury
REDIS_URL=redis://host:6379
OPENAI_API_KEY=sk-...
JWT_SECRET=random-secret-key
ENVIRONMENT=production

# Frontend
VITE_API_URL=https://api.mercury.example.com
```

## Future Scalability Roadmap

### Phase 1: MVP (Hackathon)
- Single-tenant architecture
- Batch processing only
- Manual data upload
- 10K SKUs max

### Phase 2: Multi-Tenant (Post-Hackathon)
- Tenant isolation in database
- User authentication system
- API rate limiting per tenant
- 100K SKUs per tenant

### Phase 3: Real-Time (3-6 months)
- Streaming data ingestion (Kafka/Kinesis)
- Real-time forecast updates
- WebSocket for live dashboard
- Distributed caching (Redis Cluster)

### Phase 4: Enterprise (6-12 months)
- Microservices architecture
- Kubernetes deployment
- Custom model training interface
- Integration APIs (Shopify, WooCommerce, etc.)
- Advanced features: Cannibalization, substitution effects
- Multi-region deployment

### Scaling Bottlenecks & Solutions

**Forecast Generation**:
- Bottleneck: Prophet is CPU-intensive
- Solution: Celery task queue, horizontal scaling, model caching

**Database Queries**:
- Bottleneck: Large transaction tables
- Solution: TimescaleDB partitioning, read replicas, materialized views

**LLM API Calls**:
- Bottleneck: Latency and cost
- Solution: Response caching, prompt optimization, local model fallback

**Concurrent Users**:
- Bottleneck: Single backend instance
- Solution: Load balancer, stateless API design, Redis session store

## Known Limitations

### Technical Limitations
1. Forecasting requires minimum 90 days of history
2. Elasticity calculation needs price variation (min 10 unique prices)
3. No real-time data processing
4. Single-region deployment (latency for global users)
5. LLM dependency (requires internet, API costs)

### Model Limitations
1. Assumes stable market conditions (no black swans)
2. No external factors (weather, events, competition)
3. No cross-SKU effects (cannibalization)
4. Linear elasticity assumption (may not hold at extremes)
5. Risk scores are relative, not absolute

### Operational Limitations
1. Manual data upload (no automated pipelines)
2. No data quality monitoring
3. Limited error handling and recovery
4. No A/B testing framework
5. Minimal observability (basic logging only)

### Business Limitations
1. Retail/e-commerce focus only
2. Not suitable for B2B or services
3. No inventory optimization
4. No supplier or logistics integration
5. English language only

### Hackathon-Specific Limitations
1. Synthetic data may not reflect real complexity
2. Limited testing and validation
3. No production-grade error handling
4. Minimal UI polish
5. No mobile optimization
6. Single developer/small team constraints

---

**Document Version**: 1.0  
**Last Updated**: February 2026  
**Status**: Draft for Hackathon Submission  
**Architecture Review**: Pending
