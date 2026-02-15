# Design Document: LifeSync Platform

## Overview

LifeSync is a web-based platform that integrates health tracking, financial management, and productivity optimization into a unified system. The platform uses AI-powered analysis to provide personalized recommendations across all life management domains.

The system is designed with a modular architecture where three core subsystems (Health Tracker, Finance Manager, and Productivity Manager) operate independently but share data through a central AI Analyzer that identifies cross-domain patterns and generates holistic insights.

**Key Design Principles:**
- **Modularity**: Each life management domain is a separate module with clear interfaces
- **AI-Driven Insights**: Machine learning analyzes patterns across domains to provide actionable recommendations
- **User-Centric Configuration**: Users control reminder frequencies, notification preferences, and data visibility
- **Privacy-First**: All sensitive data is encrypted, and users maintain full control over their information
- **Educational Focus**: Financial literacy is embedded throughout the interface, especially for users new to personal finance

## Architecture

The platform follows a three-tier architecture:

### Presentation Layer (Frontend)
- **Web Application**: React-based single-page application
- **Dashboard**: Unified view aggregating health, finance, and productivity metrics
- **Module-Specific Views**: Dedicated interfaces for health tracking, finance management, and productivity
- **Notification System**: Real-time alerts and reminders

### Application Layer (Backend)
- **API Gateway**: RESTful API handling all client requests
- **Health Tracker Service**: Manages health metrics, reminders, and tracking
- **Finance Manager Service**: Handles financial analysis, education, and recommendations
- **Productivity Manager Service**: Manages goals, tasks, and procrastination tracking
- **AI Analyzer Service**: Performs cross-domain analysis and generates insights
- **Notification Service**: Manages and delivers notifications across all channels
- **Authentication Service**: Handles user authentication and authorization

### Data Layer
- **User Database**: Stores user profiles, preferences, and authentication data
- **Health Data Store**: Time-series database for health metrics
- **Finance Data Store**: Stores financial information, transactions, and analysis results
- **Productivity Data Store**: Stores goals, tasks, and completion history
- **Content Database**: Stores financial education content and scheme information

```mermaid
graph TB
    subgraph "Presentation Layer"
        WebApp[Web Application]
        Dashboard[Unified Dashboard]
        HealthUI[Health Tracking UI]
        FinanceUI[Finance Management UI]
        ProductivityUI[Productivity UI]
    end
    
    subgraph "Application Layer"
        API[API Gateway]
        HealthSvc[Health Tracker Service]
        FinanceSvc[Finance Manager Service]
        ProductivitySvc[Productivity Manager Service]
        AISvc[AI Analyzer Service]
        NotifSvc[Notification Service]
        AuthSvc[Authentication Service]
    end
    
    subgraph "Data Layer"
        UserDB[(User Database)]
        HealthDB[(Health Data Store)]
        FinanceDB[(Finance Data Store)]
        ProductivityDB[(Productivity Data Store)]
        ContentDB[(Content Database)]
    end
    
    WebApp --> API
    Dashboard --> API
    HealthUI --> API
    FinanceUI --> API
    ProductivityUI --> API
    
    API --> AuthSvc
    API --> HealthSvc
    API --> FinanceSvc
    API --> ProductivitySvc
    API --> AISvc
    API --> NotifSvc
    
    HealthSvc --> HealthDB
    FinanceSvc --> FinanceDB
    FinanceSvc --> ContentDB
    ProductivitySvc --> ProductivityDB
    AuthSvc --> UserDB
    
    AISvc --> HealthDB
    AISvc --> FinanceDB
    AISvc --> ProductivityDB
```

## Components and Interfaces

### 1. Health Tracker Service

**Responsibilities:**
- Monitor screen time and trigger walking reminders
- Manage water intake goals and reminders
- Store and retrieve health metrics
- Generate health progress reports

**Key Interfaces:**

```typescript
interface HealthTrackerService {
  // Screen time management
  recordScreenTime(userId: string, duration: number, timestamp: Date): Promise<void>
  getScreenTimeThreshold(userId: string): Promise<number>
  setScreenTimeThreshold(userId: string, threshold: number): Promise<void>
  
  // Water intake management
  setWaterIntakeGoal(userId: string, goalInML: number): Promise<void>
  logWaterConsumption(userId: string, amountInML: number, timestamp: Date): Promise<void>
  getWaterIntakeProgress(userId: string, date: Date): Promise<WaterIntakeProgress>
  setWaterReminderInterval(userId: string, intervalInMinutes: number): Promise<void>
  
  // Health metrics retrieval
  getHealthMetrics(userId: string, startDate: Date, endDate: Date): Promise<HealthMetrics>
  exportHealthData(userId: string, format: ExportFormat): Promise<Blob>
}

interface WaterIntakeProgress {
  goalInML: number
  consumedInML: number
  percentageComplete: number
  lastLoggedAt: Date
}

interface HealthMetrics {
  screenTimeData: ScreenTimeEntry[]
  waterIntakeData: WaterIntakeEntry[]
  walkingRemindersCount: number
}
```

### 2. Finance Manager Service

**Responsibilities:**
- Provide financial education content
- Calculate investment allocations
- Discover relevant schemes and freelancing platforms
- Store and analyze financial data

**Key Interfaces:**

```typescript
interface FinanceManagerService {
  // Financial education
  getFinancialTerm(termId: string): Promise<FinancialTerm>
  searchFinancialTerms(query: string): Promise<FinancialTerm[]>
  getTermsByCategory(category: string): Promise<FinancialTerm[]>
  
  // Investment allocation
  calculateInvestmentAllocation(amount: number, riskProfile?: RiskProfile): Promise<InvestmentAllocation>
  adjustAllocation(allocation: InvestmentAllocation, adjustments: AllocationAdjustment[]): Promise<InvestmentAllocation>
  
  // Financial data management
  submitFinancialInfo(userId: string, info: FinancialInfo): Promise<void>
  getFinancialSummary(userId: string): Promise<FinancialSummary>
  
  // Scheme discovery
  findSchemes(userId: string, requirements: SchemeRequirements): Promise<Scheme[]>
  
  // Freelancing platforms
  recommendFreelancingPlatforms(userId: string, domain: string, skills: string[]): Promise<FreelancingPlatform[]>
}

interface InvestmentAllocation {
  totalAmount: number
  allocations: {
    assetType: AssetType
    percentage: number
    amount: number
    rationale: string
  }[]
}

interface FinancialTerm {
  id: string
  term: string
  definition: string
  category: string
  examples: string[]
  relatedTerms: string[]
}

interface Scheme {
  id: string
  name: string
  description: string
  eligibilityCriteria: string[]
  benefits: string[]
  applicationDeadline: Date
  applicationLink: string
}
```

### 3. Productivity Manager Service

**Responsibilities:**
- Manage goals and track progress
- Handle task scheduling and reminders
- Track procrastination patterns
- Provide productivity insights

**Key Interfaces:**

```typescript
interface ProductivityManagerService {
  // Goal management
  createGoal(userId: string, goal: GoalInput): Promise<Goal>
  updateGoalProgress(userId: string, goalId: string, progress: number): Promise<Goal>
  getGoals(userId: string, filter?: GoalFilter): Promise<Goal[]>
  getGoalHistory(userId: string, goalId: string): Promise<GoalProgressEntry[]>
  
  // Task management
  createTask(userId: string, task: TaskInput): Promise<Task>
  updateTask(userId: string, taskId: string, updates: TaskUpdate): Promise<Task>
  markTaskComplete(userId: string, taskId: string): Promise<Task>
  getTasks(userId: string, filter?: TaskFilter): Promise<Task[]>
  
  // Procrastination tracking
  trackTaskDelay(userId: string, taskId: string): Promise<ProcrastinationMetrics>
  getOptimalStartTime(userId: string, task: Task): Promise<Date>
  getProcrastinationPatterns(userId: string): Promise<ProcrastinationPattern[]>
}

interface Goal {
  id: string
  userId: string
  description: string
  targetMetric: number
  currentProgress: number
  frequency: 'daily' | 'weekly' | 'monthly'
  createdAt: Date
  lastUpdated: Date
}

interface Task {
  id: string
  userId: string
  title: string
  description: string
  dueDate: Date
  reminderTimes: Date[]
  status: 'pending' | 'in_progress' | 'completed'
  createdAt: Date
  firstActionAt?: Date
  completedAt?: Date
}

interface ProcrastinationMetrics {
  taskId: string
  delayInHours: number
  isPattern: boolean
  encouragementMessage: string
}
```

### 4. AI Analyzer Service

**Responsibilities:**
- Analyze user financial situation
- Generate personalized recommendations
- Identify cross-domain patterns
- Provide holistic life optimization insights

**Key Interfaces:**

```typescript
interface AIAnalyzerService {
  // Financial analysis
  analyzeFinancialSituation(userId: string, financialInfo: FinancialInfo): Promise<FinancialAnalysis>
  
  // Cross-domain insights
  generateHolisticInsights(userId: string): Promise<HolisticInsight[]>
  identifyCorrelations(userId: string): Promise<Correlation[]>
  
  // Recommendations
  generateRecommendations(userId: string, domain: 'health' | 'finance' | 'productivity' | 'all'): Promise<Recommendation[]>
}

interface FinancialAnalysis {
  userId: string
  summary: {
    monthlyIncome: number
    monthlyExpenses: number
    monthlySavings: number
    totalDebt: number
    savingsRate: number
  }
  recommendations: FinancialRecommendation[]
  costReductionOpportunities: CostReduction[]
  suggestedSavingsGoals: SavingsGoal[]
}

interface HolisticInsight {
  id: string
  title: string
  description: string
  affectedDomains: ('health' | 'finance' | 'productivity')[]
  actionableSteps: string[]
  expectedOutcome: string
  confidence: number
}

interface Correlation {
  domain1: string
  metric1: string
  domain2: string
  metric2: string
  correlationStrength: number
  interpretation: string
}
```

### 5. Notification Service

**Responsibilities:**
- Deliver notifications across all modules
- Respect user notification preferences
- Handle quiet hours and notification throttling
- Support multiple delivery channels

**Key Interfaces:**

```typescript
interface NotificationService {
  // Send notifications
  sendNotification(userId: string, notification: Notification): Promise<void>
  scheduleNotification(userId: string, notification: Notification, scheduledTime: Date): Promise<string>
  cancelScheduledNotification(notificationId: string): Promise<void>
  
  // Manage preferences
  getNotificationPreferences(userId: string): Promise<NotificationPreferences>
  updateNotificationPreferences(userId: string, preferences: NotificationPreferences): Promise<void>
  
  // Notification history
  getNotificationHistory(userId: string, filter?: NotificationFilter): Promise<Notification[]>
}

interface Notification {
  id: string
  userId: string
  type: NotificationType
  title: string
  message: string
  priority: 'low' | 'medium' | 'high'
  deliveryMethods: ('push' | 'email' | 'in_app')[]
  createdAt: Date
}

interface NotificationPreferences {
  userId: string
  enabledCategories: NotificationType[]
  deliveryMethods: ('push' | 'email' | 'in_app')[]
  quietHours: {
    start: string // HH:MM format
    end: string   // HH:MM format
  }
}
```

### 6. Authentication Service

**Responsibilities:**
- Handle user registration and login
- Manage sessions and tokens
- Enforce security policies
- Support multi-factor authentication

**Key Interfaces:**

```typescript
interface AuthenticationService {
  // User management
  register(email: string, password: string, profile: UserProfile): Promise<User>
  login(email: string, password: string): Promise<AuthToken>
  logout(userId: string, token: string): Promise<void>
  
  // Security
  enableMFA(userId: string): Promise<MFASetup>
  verifyMFA(userId: string, code: string): Promise<boolean>
  changePassword(userId: string, oldPassword: string, newPassword: string): Promise<void>
  
  // Account management
  deleteAccount(userId: string): Promise<void>
  verifyNewDevice(userId: string, deviceId: string, verificationCode: string): Promise<boolean>
}

interface User {
  id: string
  email: string
  profile: UserProfile
  createdAt: Date
  lastLoginAt: Date
  mfaEnabled: boolean
}

interface AuthToken {
  token: string
  expiresAt: Date
  refreshToken: string
}
```

## Data Models

### User Profile
```typescript
interface UserProfile {
  userId: string
  firstName: string
  lastName: string
  dateOfBirth: Date
  gender?: string
  occupation?: string
  domain?: string
  skills: string[]
  preferences: {
    dashboardWidgets: string[]
    theme: 'light' | 'dark'
    language: string
  }
}
```

### Health Data Models
```typescript
interface ScreenTimeEntry {
  userId: string
  duration: number // in minutes
  timestamp: Date
  deviceType: string
}

interface WaterIntakeEntry {
  userId: string
  amountInML: number
  timestamp: Date
}

interface HealthConfiguration {
  userId: string
  screenTimeThreshold: number // in minutes
  waterIntakeGoal: number // in ML
  waterReminderInterval: number // in minutes
}
```

### Finance Data Models
```typescript
interface FinancialInfo {
  userId: string
  monthlyIncome: number
  monthlyExpenses: ExpenseBreakdown
  savings: number
  debts: Debt[]
  existingInvestments: Investment[]
  riskTolerance: 'low' | 'medium' | 'high'
}

interface ExpenseBreakdown {
  housing: number
  food: number
  transportation: number
  utilities: number
  entertainment: number
  healthcare: number
  other: number
}

interface Debt {
  type: string
  amount: number
  interestRate: number
  monthlyPayment: number
}

interface Investment {
  type: AssetType
  amount: number
  purchaseDate: Date
  currentValue: number
}

enum AssetType {
  GOLD = 'gold',
  SILVER = 'silver',
  COPPER = 'copper',
  EQUITY = 'equity',
  MULTI_ASSET_FUND = 'multi_asset_fund',
  FIXED_DEPOSIT = 'fixed_deposit',
  MUTUAL_FUND = 'mutual_fund',
  BONDS = 'bonds'
}
```

### Productivity Data Models
```typescript
interface GoalInput {
  description: string
  targetMetric: number
  frequency: 'daily' | 'weekly' | 'monthly'
  category: string
}

interface TaskInput {
  title: string
  description: string
  dueDate: Date
  reminderTimes: Date[]
  priority: 'low' | 'medium' | 'high'
  category: string
}

interface GoalProgressEntry {
  goalId: string
  progress: number
  timestamp: Date
  notes?: string
}

interface ProcrastinationPattern {
  userId: string
  taskCategory: string
  averageDelayInHours: number
  frequency: number
  suggestedStartTimeOffset: number // hours before due date
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Health Tracking Properties

**Property 1: Screen time threshold triggers walking reminders**
*For any* user and screen time measurement, when the screen time exceeds the user's configured threshold, a walking reminder notification should be generated.
**Validates: Requirements 1.1, 1.3**

**Property 2: Configuration persistence**
*For any* valid configuration value (screen time threshold, water intake goal, reminder interval), setting the value and then retrieving it should return the same value.
**Validates: Requirements 1.2, 2.1, 2.2**

**Property 3: Walking reminder frequency tracking**
*For any* sequence of walking reminder generations for a user, the tracked count should equal the number of reminders generated.
**Validates: Requirements 1.4**

**Property 4: Water intake reminder scheduling**
*For any* configured water reminder interval, when that interval elapses since the last reminder, a new water intake reminder should be sent.
**Validates: Requirements 2.3**

**Property 5: Water intake progress calculation**
*For any* water consumption log, the user's daily progress should increase by the logged amount, and the percentage complete should equal (consumed / goal) * 100.
**Validates: Requirements 2.4, 2.5**

**Property 6: Health data export round trip**
*For any* user's health data, exporting the data and then parsing the exported file should yield data equivalent to the original.
**Validates: Requirements 3.5**

**Property 7: Historical data retrieval span**
*For any* user with health data, retrieving historical data should return all available data for at least the past 30 days.
**Validates: Requirements 3.4**

### Financial Management Properties

**Property 8: Financial term completeness**
*For any* financial term in the system, it should have a non-empty definition, belong to exactly one category, and have at least one example.
**Validates: Requirements 4.1, 4.3, 4.5**

**Property 9: Financial term UI interaction**
*For any* financial term displayed in the UI, hovering or clicking on it should display its definition.
**Validates: Requirements 4.2**

**Property 10: Investment allocation invariants**
*For any* investment amount and generated allocation, the sum of all asset amounts should equal the input amount, all percentages should sum to 100%, and all amounts should be non-negative.
**Validates: Requirements 5.2, 5.4, 5.6**

**Property 11: Investment allocation completeness**
*For any* generated investment allocation, it should include all required asset types (gold, silver, copper, equity, multi-asset funds, fixed deposits) with non-empty rationales for each.
**Validates: Requirements 5.3, 5.5**

**Property 12: Financial analysis generation**
*For any* submitted financial information, the AI analyzer should generate an analysis containing recommendations, cost reduction opportunities, and savings goals, each with non-empty explanations.
**Validates: Requirements 6.2, 6.3, 6.4, 6.5, 6.6**

**Property 13: Scheme filtering accuracy**
*For any* user demographics and scheme search, all returned schemes should match the user's eligibility criteria, and each scheme should have complete information (eligibility, benefits, deadline, application link).
**Validates: Requirements 7.2, 7.3, 7.4, 7.5**

**Property 14: Freelancing platform recommendation completeness**
*For any* user domain and skills, recommended freelancing platforms should be relevant to the domain, and each recommendation should include description, earning potential, registration links, and getting-started guides.
**Validates: Requirements 8.2, 8.3, 8.4, 8.5**

### Productivity Management Properties

**Property 15: Goal creation and progress tracking**
*For any* valid goal input, creating the goal should succeed, and logging progress should increase the current progress by the logged amount while maintaining progress <= target.
**Validates: Requirements 9.1, 9.3**

**Property 16: Goal completion notification**
*For any* goal, when progress reaches or exceeds the target metric, a completion notification should be sent to the user.
**Validates: Requirements 9.5**

**Property 17: Goal history persistence**
*For any* sequence of progress logs for a goal, retrieving the goal history should return all logs in chronological order.
**Validates: Requirements 9.6**

**Property 18: Task creation with complete data**
*For any* valid task input with title, description, due date, and reminder times, creating the task should store all fields correctly and the task should be retrievable with identical data.
**Validates: Requirements 10.1, 11.1, 11.2**

**Property 19: Task reminder delivery**
*For any* task with configured reminder times, when each reminder time is reached, a notification should be sent to the user.
**Validates: Requirements 11.3**

**Property 20: Task status updates**
*For any* task, marking it as complete should update its status to 'completed' and set a completion timestamp.
**Validates: Requirements 11.4**

**Property 21: Task sorting correctness**
*For any* list of tasks, displaying them organized by due date and priority should result in tasks ordered first by due date (earliest first), then by priority (high, medium, low) for tasks with the same due date.
**Validates: Requirements 11.5**

**Property 22: Task rescheduling preservation**
*For any* task, updating its due date and reminder times should preserve all other task fields (title, description, status).
**Validates: Requirements 11.6**

**Property 23: Procrastination delay tracking**
*For any* task, the time between task creation and first action should be recorded, and this delay should be retrievable.
**Validates: Requirements 10.3**

**Property 24: Procrastination pattern detection**
*For any* user with multiple tasks showing consistent delays, the procrastination tracker should identify the pattern and provide encouragement messages.
**Validates: Requirements 10.2, 10.4**

**Property 25: Early task start reinforcement**
*For any* task started before its suggested optimal start time, positive reinforcement should be provided to the user.
**Validates: Requirements 10.6**

### Cross-Domain Integration Properties

**Property 26: Dashboard data aggregation**
*For any* user, accessing the dashboard should display summaries from all three domains (health metrics, financial status, productivity metrics) that accurately reflect the user's current data.
**Validates: Requirements 12.2, 12.3, 12.4**

**Property 27: Dashboard widget customization persistence**
*For any* dashboard widget configuration, saving the configuration and then retrieving it should return the same widget selection.
**Validates: Requirements 12.5**

**Property 28: Real-time dashboard updates**
*For any* data change in health, finance, or productivity domains, the dashboard should reflect the change without requiring a page refresh.
**Validates: Requirements 12.6**

**Property 29: Cross-domain correlation identification**
*For any* user with data in multiple domains (health, finance, productivity), the AI analyzer should calculate correlations and generate insights that reference at least two domains.
**Validates: Requirements 14.1, 14.2**

**Property 30: Health-productivity correlation detection**
*For any* user with poor health metrics (below thresholds) and decreased productivity (missed goals/tasks), the AI analyzer should identify this specific correlation.
**Validates: Requirements 14.3**

**Property 31: Holistic recommendation completeness**
*For any* cross-domain insight, it should include actionable steps affecting multiple domains and expected outcomes for each domain.
**Validates: Requirements 14.4, 14.5**

### Security and Authentication Properties

**Property 32: Authentication requirement enforcement**
*For any* request to access user data without valid authentication, the system should deny access and return an authentication error.
**Validates: Requirements 13.1**

**Property 33: Password strength validation**
*For any* password that doesn't meet strength requirements (minimum length, character variety), account creation should be rejected with a descriptive error.
**Validates: Requirements 13.3**

**Property 34: Multi-factor authentication enforcement**
*For any* user with MFA enabled, login attempts should require both password and MFA code verification.
**Validates: Requirements 13.4**

**Property 35: New device verification notification**
*For any* login from a device not previously associated with the user account, a verification notification should be sent.
**Validates: Requirements 13.5**

**Property 36: Account deletion completeness**
*For any* user account deletion, all associated data across all domains (health, finance, productivity, preferences) should be removed and no longer retrievable.
**Validates: Requirements 13.6**

### Notification System Properties

**Property 37: Notification preference enforcement**
*For any* notification type disabled in user preferences, no notifications of that type should be sent from any module.
**Validates: Requirements 15.2, 15.5**

**Property 38: Delivery method respect**
*For any* notification sent to a user, it should only use delivery methods (push, email, in-app) that the user has enabled in their preferences.
**Validates: Requirements 15.3**

**Property 39: Quiet hours suppression**
*For any* non-urgent notification scheduled during a user's configured quiet hours, the notification should be suppressed until quiet hours end.
**Validates: Requirements 15.4**

## Error Handling

### Input Validation Errors
- **Invalid configuration values**: Return descriptive error messages indicating valid ranges
- **Malformed financial data**: Reject with specific field-level validation errors
- **Invalid task/goal inputs**: Provide clear feedback on which fields are invalid

### Authentication Errors
- **Invalid credentials**: Return generic "invalid credentials" message (security best practice)
- **Expired tokens**: Return 401 with token refresh instructions
- **MFA failures**: Provide retry mechanism with attempt limiting

### Data Access Errors
- **Missing data**: Return empty results with appropriate status codes (404 for specific resources, 200 with empty array for lists)
- **Database connection failures**: Return 503 Service Unavailable with retry-after header
- **Concurrent modification**: Use optimistic locking and return 409 Conflict

### AI Analysis Errors
- **Insufficient data**: Return message indicating minimum data requirements
- **Analysis timeout**: Return partial results with indication that full analysis is pending
- **Model unavailability**: Fallback to rule-based recommendations

### External Service Errors
- **Scheme finder API failures**: Cache previous results and indicate data may be stale
- **Notification delivery failures**: Queue for retry with exponential backoff
- **Export generation failures**: Provide alternative export formats

### Rate Limiting
- **API rate limits**: Return 429 Too Many Requests with retry-after header
- **Notification throttling**: Batch multiple notifications to prevent spam

## Testing Strategy

### Unit Testing Approach

Unit tests will focus on:
- **Specific examples**: Test concrete scenarios like "user with 120 minutes screen time and 60-minute threshold gets reminder"
- **Edge cases**: Empty data sets, boundary values, minimum/maximum thresholds
- **Error conditions**: Invalid inputs, missing required fields, constraint violations
- **Integration points**: Service boundaries, API contracts, data transformations

Unit tests should be concise and focused. Avoid writing excessive unit tests for scenarios that property-based tests will cover through randomization.

### Property-Based Testing Approach

Property-based testing will be implemented using **fast-check** (for TypeScript/JavaScript) to verify universal properties across all inputs.

**Configuration:**
- Minimum 100 iterations per property test
- Each test must reference its design document property using the tag format:
  ```typescript
  // Feature: lifesync-platform, Property 1: Screen time threshold triggers walking reminders
  ```

**Property Test Coverage:**
- Each correctness property (Properties 1-39) must have exactly one corresponding property-based test
- Tests will generate random valid inputs (user IDs, amounts, dates, configurations)
- Tests will verify invariants, round-trip properties, and business rules

**Example Property Test Structure:**
```typescript
import fc from 'fast-check';

// Feature: lifesync-platform, Property 10: Investment allocation invariants
test('investment allocation amounts sum to input and percentages sum to 100%', () => {
  fc.assert(
    fc.property(
      fc.float({ min: 100, max: 1000000 }), // investment amount
      (amount) => {
        const allocation = calculateInvestmentAllocation(amount);
        
        // Sum of amounts equals input
        const totalAmount = allocation.allocations.reduce((sum, a) => sum + a.amount, 0);
        expect(totalAmount).toBeCloseTo(amount, 2);
        
        // Sum of percentages equals 100%
        const totalPercentage = allocation.allocations.reduce((sum, a) => sum + a.percentage, 0);
        expect(totalPercentage).toBeCloseTo(100, 2);
        
        // All amounts non-negative
        allocation.allocations.forEach(a => {
          expect(a.amount).toBeGreaterThanOrEqual(0);
        });
      }
    ),
    { numRuns: 100 }
  );
});
```

### Integration Testing

Integration tests will verify:
- **Cross-service communication**: Health tracker triggering notifications
- **Data flow**: User input → AI analysis → recommendations → UI display
- **Authentication flow**: Login → token generation → authenticated requests
- **Dashboard aggregation**: Data from all three domains displayed correctly

### End-to-End Testing

E2E tests will cover critical user journeys:
- User registration → profile setup → dashboard access
- Setting health goals → receiving reminders → logging progress
- Entering financial data → receiving AI analysis → viewing recommendations
- Creating tasks → receiving reminders → marking complete

### Testing Tools and Frameworks

- **Unit & Integration Tests**: Jest (TypeScript/JavaScript)
- **Property-Based Tests**: fast-check
- **E2E Tests**: Playwright or Cypress
- **API Tests**: Supertest
- **Test Coverage**: Aim for 80%+ code coverage, 100% property coverage
