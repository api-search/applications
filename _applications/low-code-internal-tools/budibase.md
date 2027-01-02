---
app: Budibase
app_slug: budibase
app_url: https://github.com/Budibase/budibase
author: API Evangelist
capabilities:
- attribution: Turbo EA
  id: BC-610.50
  key: analytics-bi-management
  layer: domain
  name: Analytics & BI Management
  providers:
  - Snowflake
  url: /capabilities/analytics-bi-management/
  via_parent: null
- attribution: API Evangelist extension
  id: AE-915
  key: AE-915
  layer: domain
  name: Managed Operational Databases
  providers:
  - Amazon DynamoDB
  - Apache CouchDB
  - ArangoDB
  - Firestore
  - Microsoft SQL Server
  - MongoDB
  - MySQL
  - Oracle Database
  - PostgreSQL
  - Redis
  url: /capabilities/it-infrastructure-management/
  via_parent: IT Infrastructure Management
- attribution: Turbo EA
  id: BC-830.20.30
  key: BC-830.20.30
  layer: domain
  name: Search and Discovery Management
  providers:
  - Elastic
  url: /capabilities/knowledge-curation-taxonomy-management/
  via_parent: Knowledge Curation & Taxonomy Management
- attribution: API Evangelist extension
  id: AE-922
  key: AE-922
  layer: domain
  name: Spreadsheets & No-Code Databases
  providers:
  - Airtable
  - Google Sheets
  url: /capabilities/it-infrastructure-management/
  via_parent: IT Infrastructure Management
- attribution: Turbo EA
  id: BC-4220.20
  key: observability-management
  layer: common
  name: Observability Management
  providers:
  - Datadog
  url: /capabilities/observability-management/
  via_parent: null
- attribution: Turbo EA
  id: BC-4280.30
  key: product-usage-analytics
  layer: common
  name: Product Usage Analytics
  providers:
  - PostHog
  url: /capabilities/product-usage-analytics/
  via_parent: null
- attribution: API Evangelist extension
  id: AE-160.10.30
  key: AE-160.10.30
  layer: common
  name: Social & Federated Login
  providers:
  - Google Identity Platform
  - Microsoft Entra
  url: /capabilities/customer-sign-in/
  via_parent: Customer Sign-In
- attribution: Turbo EA
  id: BC-600.50.20
  key: BC-600.50.20
  layer: common
  name: Storage Management
  providers:
  - Amazon S3
  url: /capabilities/it-infrastructure-management/
  via_parent: IT Infrastructure Management
- attribution: API Evangelist extension
  id: AE-150.40.10
  key: AE-150.40.10
  layer: common
  name: Team Chat Bridging
  providers:
  - Microsoft Teams
  - Slack
  url: /capabilities/in-app-chat/
  via_parent: In-App Chat
- attribution: API Evangelist extension
  id: AE-110.10.10
  key: AE-110.10.10
  layer: agent
  name: Hosted LLM Inference
  providers:
  - OpenAI
  url: /capabilities/model-inference/
  via_parent: Model Inference
category:
  id: low-code-internal-tools
  name: Low-code & Internal Tools
  url: /applications/low-code-internal-tools/
counts:
  declared: 0
  observed: 22
credits: []
evidence:
- route: dependency manifest
  url: https://github.com/Budibase/budibase/blob/master/packages/backend-core/package.json
- route: dependency manifest
  url: https://github.com/Budibase/budibase/blob/master/packages/server/package.json
- route: source code
  url: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
integrations:
- capability:
    attribution: API Evangelist extension
    id: AE-922
    key: AE-922
    name: Spreadsheets & No-Code Databases
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 52.9
    band: exemplar
    in_catalog: true
    kin_score: 75.9
    mcp: &id001
      source: https://github.com/Airtable/airtable-mcp-cli
      status: verified
    slug: airtable
    status: profiled
    tags: &id002
    - Application
    - Collaboration
    - Data
    - Database
    url: /providers/airtable/
  layer: domain
  name: Airtable
  provider: airtable
  says: ships the Airtable SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-915
    key: AE-915
    name: Managed Operational Databases
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: agent-native
    agent_readiness: 43.7
    band: exemplar
    in_catalog: true
    kin_score: 84.3
    mcp: &id003
      source: https://github.com/awslabs/mcp
      status: verified
    slug: amazon-dynamodb
    status: profiled
    tags: &id004
    - Amazon Web Services
    - Database
    - Document Store
    - Key-Value Store
    url: /providers/amazon-dynamodb/
  layer: domain
  name: Amazon DynamoDB
  provider: amazon-dynamodb
  says: ships the Amazon DynamoDB SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: Turbo EA
    id: BC-600.50.20
    key: BC-600.50.20
    name: Storage Management
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: agent-native
    agent_readiness: 43.3
    band: exemplar
    in_catalog: true
    kin_score: 78.2
    mcp: &id005
      source: https://github.com/awslabs/mcp
      status: verified
    slug: amazon-s3
    status: profiled
    tags: &id006
    - Amazon Web Services
    - Archives
    - Backup
    - Cloud Storage
    url: /providers/amazon-s3/
  layer: common
  name: Amazon S3
  provider: amazon-s3
  says: ships the Amazon S3 SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-915
    key: AE-915
    name: Managed Operational Databases
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 28.6
    band: developing
    in_catalog: true
    kin_score: 41.7
    mcp: &id007
      status: none
    slug: apache-couchdb
    status: profiled
    tags: &id008
    - Apache
    - Database
    - Document Store
    - JSON
    url: /providers/apache-couchdb/
  layer: domain
  name: Apache CouchDB
  provider: apache-couchdb
  says: ships the Apache CouchDB SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-915
    key: AE-915
    name: Managed Operational Databases
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 29.7
    band: developing
    in_catalog: true
    kin_score: 54.2
    mcp: &id009
      status: none
    slug: arangodb
    status: profiled
    tags: &id010
    - Company
    - Database
    - Graph Database
    - Multi-Model Database
    url: /providers/arangodb/
  layer: domain
  name: ArangoDB
  provider: arangodb
  says: ships the ArangoDB SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: Turbo EA
    id: BC-4220.20
    key: observability-management
    name: Observability Management
    url: /capabilities/observability-management/
    via_parent: null
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 53.7
    band: exemplar
    in_catalog: true
    kin_score: 80.5
    mcp: &id011
      source: https://github.com/datadog-labs/mcp-server
      status: verified
    slug: datadog
    status: profiled
    tags: &id012
    - Analytics
    - Dashboards
    - Datadog
    - Visualization
    url: /providers/datadog/
  layer: common
  name: Datadog
  provider: datadog
  says: ships the Datadog SDK or integration code
  source: https://github.com/Budibase/budibase/blob/master/packages/server/package.json
  tier: observed
- capability:
    attribution: Turbo EA
    id: BC-830.20.30
    key: BC-830.20.30
    name: Search and Discovery Management
    url: /capabilities/knowledge-curation-taxonomy-management/
    via_parent: Knowledge Curation & Taxonomy Management
  credit: null
  facts:
    agent_band: agent-aware
    agent_readiness: 28.5
    band: exemplar
    in_catalog: true
    kin_score: 76.2
    mcp: &id013
      source: https://www.elastic.co/docs/solutions/search/mcp
      status: verified
    slug: elastic
    status: profiled
    tags: &id014
    - Analytics
    - Observability
    - Search
    - Security
    url: /providers/elastic/
  layer: domain
  name: Elastic
  provider: elastic
  says: ships the Elastic SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-915
    key: AE-915
    name: Managed Operational Databases
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 45.0
    band: exemplar
    in_catalog: true
    kin_score: 66.9
    mcp: &id015
      source: https://firebase.google.com/docs/ai-assistance/mcp-server
      status: verified
    slug: google-firebase
    status: profiled
    tags: &id016
    - Analytics
    - Authentication
    - Backend-as-a-Service
    - Cloud Messaging
    url: /providers/google-firebase/
  layer: domain
  name: Firestore
  provider: firebase
  says: ships the Firestore SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-160.10.30
    key: AE-160.10.30
    name: Social & Federated Login
    url: /capabilities/customer-sign-in/
    via_parent: Customer Sign-In
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 34.1
    band: strong
    in_catalog: true
    kin_score: 64.4
    mcp: &id017
      status: none
    slug: google-identity-platform
    status: profiled
    tags: &id018
    - Authentication
    - Google Cloud
    - Identity
    - Multi-Tenancy
    url: /providers/google-identity-platform/
  layer: common
  name: Google Identity Platform
  provider: google-identity-platform
  says: ships the Google Identity Platform SDK or integration code
  source: https://github.com/Budibase/budibase/blob/master/packages/backend-core/package.json
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-922
    key: AE-922
    name: Spreadsheets & No-Code Databases
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 32.8
    band: exemplar
    in_catalog: true
    kin_score: 67.4
    mcp: &id019
      status: none
    slug: google-sheets
    status: profiled
    tags: &id020
    - Google Workspace
    - Productivity
    - Spreadsheets
    url: /providers/google-sheets/
  layer: domain
  name: Google Sheets
  provider: google-sheets
  says: ships the Google Sheets SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-160.10.30
    key: AE-160.10.30
    name: Social & Federated Login
    url: /capabilities/customer-sign-in/
    via_parent: Customer Sign-In
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 39.7
    band: exemplar
    in_catalog: true
    kin_score: 71.6
    mcp: &id021
      status: none
    slug: microsoft-entra
    status: profiled
    tags: &id022
    - Authentication
    - Azure AD
    - Entra
    - Identity and Access Management
    url: /providers/microsoft-entra/
  layer: common
  name: Microsoft Entra
  provider: microsoft-entra
  says: ships the Microsoft Entra SDK or integration code
  source: https://github.com/Budibase/budibase/blob/master/packages/server/package.json
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-915
    key: AE-915
    name: Managed Operational Databases
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 34.2
    band: exemplar
    in_catalog: true
    kin_score: 68.4
    mcp: &id023
      source: https://learn.microsoft.com/en-us/azure/data-api-builder/mcp/
      status: verified
    slug: microsoft-sql-server
    status: profiled
    tags: &id024
    - Cloud
    - Data Management
    - Database
    - Enterprise
    url: /providers/microsoft-sql-server/
  layer: domain
  name: Microsoft SQL Server
  provider: microsoft-sql-server
  says: ships the Microsoft SQL Server SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-150.40.10
    key: AE-150.40.10
    name: Team Chat Bridging
    url: /capabilities/in-app-chat/
    via_parent: In-App Chat
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 42.0
    band: exemplar
    in_catalog: true
    kin_score: 69.4
    mcp: &id025
      status: none
    slug: microsoft-teams
    status: profiled
    tags: &id026
    - Chat
    - Collaboration
    - Communications
    - Microsoft Teams
    url: /providers/microsoft-teams/
  layer: common
  name: Microsoft Teams
  provider: microsoft-teams
  says: ships the Microsoft Teams SDK or integration code
  source: https://github.com/Budibase/budibase/blob/master/packages/server/package.json
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-915
    key: AE-915
    name: Managed Operational Databases
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 62.4
    band: exemplar
    in_catalog: true
    kin_score: 77.9
    mcp: &id027
      source: https://github.com/mongodb-js/mongodb-mcp-server
      status: verified
    slug: mongodb
    status: profiled
    tags: &id028
    - Cloud Database
    - Database
    - Document Database
    - NoSQL
    url: /providers/mongodb/
  layer: domain
  name: MongoDB
  provider: mongodb
  says: ships the MongoDB SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-915
    key: AE-915
    name: Managed Operational Databases
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: agent-aware
    agent_readiness: 19.2
    band: thin
    in_catalog: true
    kin_score: 30.9
    mcp: &id029
      status: none
    slug: mysql
    status: profiled
    tags: &id030
    - Database
    - Open Source
    - RDBMS
    - Relational Database
    url: /providers/mysql/
  layer: domain
  name: MySQL
  provider: mysql
  says: ships the MySQL SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-110.10.10
    key: AE-110.10.10
    name: Hosted LLM Inference
    url: /capabilities/model-inference/
    via_parent: Model Inference
  credit: null
  facts:
    agent_band: agent-native
    agent_readiness: 58.9
    band: exemplar
    in_catalog: true
    kin_score: 87.7
    mcp: &id031
      source: https://platform.openai.com/docs/mcp
      status: verified
    slug: openai
    status: profiled
    tags: &id032
    - Artificial Intelligence
    - Generative AI
    - LLM
    - OpenAI
    url: /providers/openai/
  layer: agent
  name: OpenAI
  provider: openai
  says: ships the OpenAI SDK or integration code
  source: https://github.com/Budibase/budibase/blob/master/packages/server/package.json
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-915
    key: AE-915
    name: Managed Operational Databases
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 37.8
    band: strong
    in_catalog: true
    kin_score: 63.5
    mcp: &id033
      source: https://github.com/oracle/mcp
      status: verified
    slug: oracle-database
    status: profiled
    tags: &id034
    - Cloud
    - Database
    - Enterprise
    - Oracle
    url: /providers/oracle-database/
  layer: domain
  name: Oracle Database
  provider: oracle-database
  says: ships the Oracle Database SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-915
    key: AE-915
    name: Managed Operational Databases
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: human-only
    agent_readiness: 0.6
    band: emerging
    in_catalog: true
    kin_score: 12.1
    mcp: &id035
      status: none
    slug: postgresql
    status: profiled
    tags: &id036
    - Database
    - Open Source
    - Relational Database
    - SQL
    url: /providers/postgresql/
  layer: domain
  name: PostgreSQL
  provider: postgresql
  says: ships the PostgreSQL SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: Turbo EA
    id: BC-4280.30
    key: product-usage-analytics
    name: Product Usage Analytics
    url: /capabilities/product-usage-analytics/
    via_parent: null
  credit: null
  facts:
    agent_band: agent-native
    agent_readiness: 65.5
    band: exemplar
    in_catalog: true
    kin_score: 81.8
    mcp: &id037
      source: https://github.com/PostHog/mcp
      status: verified
    slug: posthog
    status: profiled
    tags: &id038
    - A/B Testing
    - Analytics
    - Feature Flags
    - Open Source
    url: /providers/posthog/
  layer: common
  name: PostHog
  provider: posthog
  says: ships the PostHog SDK or integration code
  source: https://github.com/Budibase/budibase/blob/master/packages/backend-core/package.json
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-915
    key: AE-915
    name: Managed Operational Databases
    url: /capabilities/it-infrastructure-management/
    via_parent: IT Infrastructure Management
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 41.2
    band: developing
    in_catalog: true
    kin_score: 49.5
    mcp: &id039
      source: https://github.com/redis/mcp-redis
      status: verified
    slug: redis
    status: profiled
    tags: &id040
    - Cache
    - Database
    - In-Memory
    - Key-Value Store
    url: /providers/redis/
  layer: domain
  name: Redis
  provider: redis
  says: ships the Redis SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
- capability:
    attribution: API Evangelist extension
    id: AE-150.40.10
    key: AE-150.40.10
    name: Team Chat Bridging
    url: /capabilities/in-app-chat/
    via_parent: In-App Chat
  credit: null
  facts:
    agent_band: agent-ready
    agent_readiness: 43.6
    band: exemplar
    in_catalog: true
    kin_score: 81.2
    mcp: &id041
      source: https://docs.slack.dev/ai/mcp-server/
      status: verified
    slug: slack
    status: profiled
    tags: &id042
    - Bots
    - Chat
    - Collaboration
    - Messaging
    url: /providers/slack/
  layer: common
  name: Slack
  provider: slack
  says: ships the Slack SDK or integration code
  source: https://github.com/Budibase/budibase/blob/master/packages/server/package.json
  tier: observed
- capability:
    attribution: Turbo EA
    id: BC-610.50
    key: analytics-bi-management
    name: Analytics & BI Management
    url: /capabilities/analytics-bi-management/
    via_parent: null
  credit: null
  facts:
    agent_band: agent-native
    agent_readiness: 49.0
    band: exemplar
    in_catalog: true
    kin_score: 81.9
    mcp: &id043
      source: https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp
      status: verified
    slug: snowflake
    status: profiled
    tags: &id044
    - Data
    - Data Lakehouse
    - Data Warehouse
    - Snowflake
    url: /providers/snowflake/
  layer: domain
  name: Snowflake
  provider: snowflake
  says: ships the Snowflake SDK or integration code
  source: https://github.com/Budibase/budibase/tree/master/packages/server/src/integrations
  tier: observed
kind: self-hosted
layout: application-app
license: CC BY-NC-SA 4.0
no_rows_reason: null
noindex: false
permalink: /applications/low-code-internal-tools/budibase/
providers:
- agent_band: agent-ready
  agent_readiness: 52.9
  band: exemplar
  in_catalog: true
  kin_score: 75.9
  mcp: *id001
  name: Airtable
  slug: airtable
  status: profiled
  tags: *id002
  url: /providers/airtable/
- agent_band: agent-native
  agent_readiness: 43.7
  band: exemplar
  in_catalog: true
  kin_score: 84.3
  mcp: *id003
  name: Amazon DynamoDB
  slug: amazon-dynamodb
  status: profiled
  tags: *id004
  url: /providers/amazon-dynamodb/
- agent_band: agent-native
  agent_readiness: 43.3
  band: exemplar
  in_catalog: true
  kin_score: 78.2
  mcp: *id005
  name: Amazon S3
  slug: amazon-s3
  status: profiled
  tags: *id006
  url: /providers/amazon-s3/
- agent_band: agent-ready
  agent_readiness: 28.6
  band: developing
  in_catalog: true
  kin_score: 41.7
  mcp: *id007
  name: Apache CouchDB
  slug: apache-couchdb
  status: profiled
  tags: *id008
  url: /providers/apache-couchdb/
- agent_band: agent-ready
  agent_readiness: 29.7
  band: developing
  in_catalog: true
  kin_score: 54.2
  mcp: *id009
  name: ArangoDB
  slug: arangodb
  status: profiled
  tags: *id010
  url: /providers/arangodb/
- agent_band: agent-ready
  agent_readiness: 53.7
  band: exemplar
  in_catalog: true
  kin_score: 80.5
  mcp: *id011
  name: Datadog
  slug: datadog
  status: profiled
  tags: *id012
  url: /providers/datadog/
- agent_band: agent-aware
  agent_readiness: 28.5
  band: exemplar
  in_catalog: true
  kin_score: 76.2
  mcp: *id013
  name: Elastic
  slug: elastic
  status: profiled
  tags: *id014
  url: /providers/elastic/
- agent_band: agent-ready
  agent_readiness: 45.0
  band: exemplar
  in_catalog: true
  kin_score: 66.9
  mcp: *id015
  name: Firestore
  slug: google-firebase
  status: profiled
  tags: *id016
  url: /providers/google-firebase/
- agent_band: agent-ready
  agent_readiness: 34.1
  band: strong
  in_catalog: true
  kin_score: 64.4
  mcp: *id017
  name: Google Identity Platform
  slug: google-identity-platform
  status: profiled
  tags: *id018
  url: /providers/google-identity-platform/
- agent_band: agent-ready
  agent_readiness: 32.8
  band: exemplar
  in_catalog: true
  kin_score: 67.4
  mcp: *id019
  name: Google Sheets
  slug: google-sheets
  status: profiled
  tags: *id020
  url: /providers/google-sheets/
- agent_band: agent-ready
  agent_readiness: 39.7
  band: exemplar
  in_catalog: true
  kin_score: 71.6
  mcp: *id021
  name: Microsoft Entra
  slug: microsoft-entra
  status: profiled
  tags: *id022
  url: /providers/microsoft-entra/
- agent_band: agent-ready
  agent_readiness: 34.2
  band: exemplar
  in_catalog: true
  kin_score: 68.4
  mcp: *id023
  name: Microsoft SQL Server
  slug: microsoft-sql-server
  status: profiled
  tags: *id024
  url: /providers/microsoft-sql-server/
- agent_band: agent-ready
  agent_readiness: 42.0
  band: exemplar
  in_catalog: true
  kin_score: 69.4
  mcp: *id025
  name: Microsoft Teams
  slug: microsoft-teams
  status: profiled
  tags: *id026
  url: /providers/microsoft-teams/
- agent_band: agent-ready
  agent_readiness: 62.4
  band: exemplar
  in_catalog: true
  kin_score: 77.9
  mcp: *id027
  name: MongoDB
  slug: mongodb
  status: profiled
  tags: *id028
  url: /providers/mongodb/
- agent_band: agent-aware
  agent_readiness: 19.2
  band: thin
  in_catalog: true
  kin_score: 30.9
  mcp: *id029
  name: MySQL
  slug: mysql
  status: profiled
  tags: *id030
  url: /providers/mysql/
- agent_band: agent-native
  agent_readiness: 58.9
  band: exemplar
  in_catalog: true
  kin_score: 87.7
  mcp: *id031
  name: OpenAI
  slug: openai
  status: profiled
  tags: *id032
  url: /providers/openai/
- agent_band: agent-ready
  agent_readiness: 37.8
  band: strong
  in_catalog: true
  kin_score: 63.5
  mcp: *id033
  name: Oracle Database
  slug: oracle-database
  status: profiled
  tags: *id034
  url: /providers/oracle-database/
- agent_band: human-only
  agent_readiness: 0.6
  band: emerging
  in_catalog: true
  kin_score: 12.1
  mcp: *id035
  name: PostgreSQL
  slug: postgresql
  status: profiled
  tags: *id036
  url: /providers/postgresql/
- agent_band: agent-native
  agent_readiness: 65.5
  band: exemplar
  in_catalog: true
  kin_score: 81.8
  mcp: *id037
  name: PostHog
  slug: posthog
  status: profiled
  tags: *id038
  url: /providers/posthog/
- agent_band: agent-ready
  agent_readiness: 41.2
  band: developing
  in_catalog: true
  kin_score: 49.5
  mcp: *id039
  name: Redis
  slug: redis
  status: profiled
  tags: *id040
  url: /providers/redis/
- agent_band: agent-ready
  agent_readiness: 43.6
  band: exemplar
  in_catalog: true
  kin_score: 81.2
  mcp: *id041
  name: Slack
  slug: slack
  status: profiled
  tags: *id042
  url: /providers/slack/
- agent_band: agent-native
  agent_readiness: 49.0
  band: exemplar
  in_catalog: true
  kin_score: 81.9
  mcp: *id043
  name: Snowflake
  slug: snowflake
  status: profiled
  tags: *id044
  url: /providers/snowflake/
siblings:
- name: Appsmith
  rows: 29
  url: /applications/low-code-internal-tools/appsmith/
- name: Baserow
  rows: 12
  url: /applications/low-code-internal-tools/baserow/
- name: NocoDB
  rows: 41
  url: /applications/low-code-internal-tools/nocodb/
- name: Retool
  rows: 56
  url: /applications/low-code-internal-tools/retool/
- name: ToolJet
  rows: 48
  url: /applications/low-code-internal-tools/tooljet/
sitemap: true
title: 'Budibase: Low-code & Internal Tools reference app'
---
