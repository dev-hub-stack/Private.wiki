# Comprehensive Analysis of Fleetbase Platform

Based on my research of the Fleetbase platform as of May 2025, here's a detailed breakdown of its functions, modules, features, architecture, and user personas:

## 1. Core Overview

Fleetbase is an open-source modular logistics and supply chain operating system (LSOS) designed to streamline management, planning, optimization, and operational control across various sectors of the supply chain industry. It provides a comprehensive framework for building customized logistics solutions.

## 2. Architecture

Fleetbase employs a modular architecture that separates different components of the system:

- **API Backend**: Built on PHP using the Laravel framework
- **Frontend Console**: Built with Ember.js
- **Database Layer**: Uses MySQL and Redis for data storage and caching
- **Service Architecture**: Follows a microservices-oriented approach with modular extensions

The architecture is designed to be:
- Scalable: Handles increasing data volume and user demand
- Extensible: Allows for adding new features without impacting existing structure
- Maintainable: Clear separation of concerns
- Secure: Implements data encryption and industry-standard security practices

## 3. Core Features

Fleetbase offers a rich set of features:

- **Extensible Framework**: Build installable extensions through modular architecture
- **Developer-Friendly APIs**: RESTful API, socket, and webhooks for external system integration
- **Native Apps**: Collection of open-source apps designed for operations and customer interactions
- **Collaboration Tools**: Dedicated chat and comments system within the organization
- **Security**: Data encryption and IAM (Identity and Access Management) system
- **Telematics**: Integration with hardware devices and sensors for operational visibility
- **Internationalization**: Translation capabilities for global operations
- **Dynamic Rules Engine**: Configurable rules, flows, and logic for automation
- **Custom Dashboards**: Create customized dashboards and widgets for operational visibility
- **Open Source Deployment**: On-premise or cloud deployment options

## 4. Modules & Components

The platform includes several key components:

1. **Fleetbase Console**: The main web interface for managing all aspects of the system
2. **Fleetbase API**: The core backend infrastructure handling data and business logic
3. **Extensions**: Modular components that enhance functionality (managed via Fleetbase CLI)
4. **Native Apps**:
   - **Storefront App**: E-commerce/on-demand app for shops or marketplaces
   - **Navigator App**: Driver app for order management and real-time location tracking

## 5. Upcoming Extension Modules

Based on the roadmap:
1. **Pallet**: An extension for Warehouse Management System (WMS) and Inventory
2. **Ledger**: An extension for accounting and invoicing
3. **Binary Builds**: Single binary deployment option
4. **Desktop Versions**: Native applications for OSX and Windows
5. **Custom Maps Integration**: Features for integrating with various mapping and routing services

## 6. User Personas & Actors

The Fleetbase platform caters to multiple user personas:

1. **System Administrators**:
   - Manage overall system configuration
   - Handle IAM and security settings
   - Manage extensions and integrations

2. **Operations Managers**:
   - Monitor dashboards for operational insights
   - Oversee logistics processes and workflows
   - Generate reports and analytics

3. **Dispatchers**:
   - Assign and track orders
   - Manage driver schedules
   - Monitor real-time operations

4. **Drivers/Delivery Personnel**:
   - Use Navigator App for order management
   - Update order statuses in real-time
   - Navigate delivery routes

5. **Warehouse Staff**:
   - Manage inventory (with upcoming Pallet extension)
   - Process orders for dispatch
   - Track stock levels

6. **Merchants/Store Owners**:
   - Manage storefront applications
   - Process customer orders
   - Track delivery status

7. **Developers/Engineers**:
   - Extend platform functionality
   - Create custom integrations
   - Develop additional features

8. **Customers/End Users**:
   - Place orders through Storefront App
   - Track delivery status
   - Provide feedback on orders

## 7. Development & Implementation

Fleetbase can be implemented in various ways:

- **Self-hosted**: Using Docker or manual installation
- **Cloud-based**: Through Fleetbase's cloud services
- **Extended**: Using the CLI to install or create extensions
- **Customized**: By forking and modifying the open-source codebase

## 8. Technical Infrastructure

- **Backend**: PHP/Laravel
- **Frontend**: Ember.js with dedicated UI component library
- **Database**: MySQL for persistent storage
- **Caching**: Redis for performance optimization
- **Routing**: Open Source Routing Machine (OSRM) integration
- **Communications**: Twilio integration for messaging
- **Maps**: Google Maps integration for visualization
- **Containerization**: Docker support for easy deployment

---

This comprehensive overview provides insight into Fleetbase's modular structure, its extensive feature set, and the diverse user roles it supports within the logistics ecosystem. The platform continues to evolve with planned extensions for inventory management and accounting, further expanding its capabilities in the supply chain management domain.



# Fleetbase User Journeys and Workflows



## System Analysis
Based on analysis of the Fleetbase codebase, I've created comprehensive flow diagrams for key user journeys within the platform.

## 1. User Authentication & Onboarding Flow

```mermaid
flowchart TD
    A[New User] --> B{Installation Check}
    B -->|New Installation| C[Install Fleetbase]
    B -->|First User| D[Onboard First User]
    B -->|Existing Installation| E[Login Screen]
    
    C --> D
    D --> F[Enter User & Organization Details]
    F --> G{Email Verification?}
    G -->|Yes| H[Send Verification Email]
    G -->|Skip| J[Authenticate User]
    
    H --> I[User Verifies Email]
    I --> J
    J --> K[Enter Console Dashboard]
    
    E --> L[Enter Credentials]
    L --> M{Valid?}
    M -->|No| N{Unverified?}
    N -->|Yes| H
    N -->|No| O[Show Error]
    O --> L
    M -->|Yes| P{2FA Enabled?}
    P -->|Yes| Q[Enter 2FA Code]
    P -->|No| J
    Q --> R{Valid Code?}
    R -->|Yes| J
    R -->|No| S[Show 2FA Error]
    S --> Q
    
    T[Invited User] --> U[Access Invitation Link]
    U --> V[Accept Invitation]
    V --> W{Set Password?}
    W -->|Yes| X[Set New Password]
    W -->|No| J
    X --> J
```

## 2. Order Processing Workflow

```mermaid
flowchart TD
    A[Create Order] --> B[Configure Order Details]
    B --> C[Assign Payload]
    C --> D[Set Pickup & Dropoff Locations]
    D --> E{Routing Required?}
    
    E -->|Yes| F[Generate Route]
    E -->|No| G[Skip Route Generation]
    
    F --> H{Optimize Route?}
    H -->|Yes| I[Apply Route Optimization]
    H -->|No| J[Use Standard Route]
    
    I --> K[Order Created]
    J --> K
    G --> K
    
    K --> L[Assign Driver]
    L --> M{Auto-dispatch?}
    
    M -->|Yes| N[Auto-assign to Available Driver]
    M -->|No| O[Manual Driver Assignment]
    
    N --> P[Order Dispatched]
    O --> P
    
    P --> Q[Driver Accepts Order]
    Q --> R[Driver Starts Order]
    R --> S[Driver Updates Order Status]
    S --> T[Driver Completes Delivery]
    T --> U{POD Required?}
    
    U -->|Yes| V[Collect Proof of Delivery]
    U -->|No| W[Mark Order Complete]
    
    V --> W
    W --> X[Generate Transaction]
```

## 3. Storefront Customer Journey

```mermaid
flowchart TD
    A[Customer Opens Storefront App] --> B[Browse Products/Stores]
    B --> C[View Product Details]
    C --> D[Add to Cart]
    D --> E[Continue Shopping?]
    
    E -->|Yes| B
    E -->|No| F[View Cart]
    
    F --> G[Proceed to Checkout]
    G --> H[Select Delivery Address]
    H --> I[Select Payment Method]
    
    I --> J{Payment Gateway?}
    J -->|Credit Card| K[Process CC Payment]
    J -->|COD| L[Select Cash on Delivery]
    
    K --> M[Complete Payment]
    L --> M
    
    M --> N[Create Order in Fleetbase]
    N --> O[Customer Receives Order Confirmation]
    O --> P[Customer Tracks Order Status]
    
    P --> Q[Order Delivered]
    Q --> R[Customer Reviews Order]
```

## 4. Navigator Driver App Flow

```mermaid
flowchart TD
    A["Driver Logs into Navigator App"] --> B["View Assigned Orders"]
    B --> C{"New Orders?"}
    C -->|"Yes"| D["Receive Order Alert"]
    C -->|"No"| E["Wait for Orders"]
    D --> F["View Order Details"]
    F --> G["Accept/Reject Order"]
    G -->|"Accept"| H["Navigate to Pickup Location"]
    G -->|"Reject"| B
    H --> I["Update Status to En Route"]
    I --> J["Arrive at Pickup"]
    J --> K["Update Status to Arrived at Pickup"]
    K --> L["Collect Items"]
    L --> M["Update Status to Items Collected"]
    M --> N["Navigate to Dropoff Location"]
    N --> O["Update Status to En Route to Dropoff"]
    O --> P["Arrive at Dropoff"]
    P --> Q["Update Status to Arrived at Dropoff"]
    Q --> R["Deliver Items"]
    R --> S{"POD Required?"}
    S -->|"Yes"| T["Collect Signature/Photo"]
    S -->|"No"| U["Complete Delivery"]
    T --> U
    U --> V["Update Status to Completed"]
    V --> B

```

## 5. Administrator Extension Management Flow

```mermaid
flowchart TD
    A[Admin Logs into Console] --> B[Access Extensions Manager]
    B --> C[View Available Extensions]
    
    C --> D{Install New Extension?}
    D -->|Yes| E[Browse Extension Repository]
    D -->|No| F[Manage Installed Extensions]
    
    E --> G[Select Extension]
    G --> H[Review Extension Details]
    H --> I[Install Extension]
    
    I --> J{CLI Installation?}
    J -->|Yes| K[Use Fleetbase CLI Command]
    J -->|No| L[Web-based Installation]
    
    K --> M[Configure Extension]
    L --> M
    
    M --> N[Extension Installed]
    N --> O[Access Extension Features]
    
    F --> P[View Installed Extensions]
    P --> Q{Update Available?}
    
    Q -->|Yes| R[Update Extension]
    Q -->|No| S[Configure Extension Settings]
    
    R --> S
    S --> O
```

## 6. Fleet Management Flow

```mermaid
flowchart TD
    A[Fleet Manager Logs In] --> B[Access Fleet Management]
    B --> C[View Fleet List]
    
    C --> D{Manage Fleet?}
    D -->|Create New| E[Add New Fleet]
    D -->|Modify| F[Select Existing Fleet]
    
    E --> G[Set Fleet Details]
    G --> H[Define Service Areas/Zones]
    H --> I[Save Fleet]
    
    F --> J[View Fleet Details]
    J --> K{Action Type?}
    
    K -->|Assign Vehicles| L[Select Vehicles]
    K -->|Assign Drivers| M[Select Drivers]
    K -->|Modify Fleet| N[Update Fleet Details]
    
    L --> O[Associate Vehicles with Fleet]
    M --> P[Associate Drivers with Fleet]
    N --> Q[Apply Changes]
    
    O --> R[Fleet Updated]
    P --> R
    Q --> R
    I --> R
```

## 7. Vehicle Management Flow

```mermaid
flowchart TD
    A[Fleet/Vehicle Manager Logs In] --> B[Access Vehicle Management]
    B --> C[View Vehicle Inventory]
    
    C --> D{Action Type?}
    
    D -->|Add Vehicle| E[Create New Vehicle]
    D -->|Modify| F[Select Existing Vehicle]
    D -->|Monitor| G[View Vehicle Telemetry]
    
    E --> H[Enter Vehicle Details]
    H --> I[Assign to Fleet/Driver]
    I --> J[Set Vehicle Status]
    J --> K[Vehicle Created]
    
    F --> L[Update Vehicle Information]
    L --> M[Change Vehicle Status]
    M --> N[Reassign Vehicle]
    N --> O[Vehicle Updated]
    
    G --> P[View Real-time Location]
    G --> Q[View Vehicle Reports]
    G --> R[Check Maintenance Status]
    
    P --> S[Monitor Vehicle Activities]
    Q --> S
    R --> S
```

## 8. Vendor/Partner Integration Flow

```mermaid
flowchart TD
    A[Admin Logs In] --> B[Access Vendor Management]
    B --> C[View Integrated Vendors]
    
    C --> D{Action Type?}
    D -->|Add New| E[Set Up New Integration]
    D -->|Modify| F[Select Existing Vendor]
    
    E --> G[Enter Vendor Details]
    G --> H[Configure Integration Settings]
    H --> I{API Connection?}
    
    I -->|Yes| J[Set Up API Credentials]
    I -->|No| K[Manual Integration]
    
    J --> L[Test API Connection]
    L --> M{Connection Successful?}
    
    M -->|Yes| N[Activate Integration]
    M -->|No| O[Troubleshoot Connection]
    O --> J
    
    K --> N
    N --> P[Integration Complete]
    
    F --> Q[Modify Vendor Settings]
    Q --> R[Update Integration Parameters]
    R --> S[Apply Changes]
    S --> T[Integration Updated]
```

## 9. API & Webhook Management Flow

```mermaid
flowchart TD
    A[Developer Logs In] --> B[Access API Settings]
    B --> C[View API Credentials]
    
    C --> D{Action Type?}
    D -->|Create| E[Generate New API Key]
    D -->|Manage| F[Select Existing API Key]
    D -->|Webhooks| G[Configure Webhooks]
    
    E --> H[Set API Permissions]
    H --> I[Define Rate Limits]
    I --> J[Generate Credentials]
    J --> K[API Key Created]
    
    F --> L[View API Usage]
    L --> M[Modify Permissions]
    M --> N[Regenerate/Revoke Key]
    N --> O[Changes Applied]
    
    G --> P[Create New Webhook]
    P --> Q[Define Event Triggers]
    Q --> R[Set Endpoint URL]
    R --> S[Configure Payload Format]
    S --> T[Test Webhook]
    T --> U{Test Successful?}
    
    U -->|Yes| V[Activate Webhook]
    U -->|No| W[Troubleshoot]
    W --> R
    
    V --> X[Webhook Registered]
```

## 10. Reporting & Analytics Flow

```mermaid
flowchart TD
    A[Manager Logs In] --> B[Access Reports & Dashboard]
    B --> C{Report Type?}
    
    C -->|Operational| D[View Operational Metrics]
    C -->|Financial| E[View Financial Reports]
    C -->|Performance| F[View Performance Metrics]
    C -->|Custom| G[Build Custom Report]
    
    D --> H[Select Time Period]
    E --> H
    F --> H
    
    H --> I[Apply Filters]
    I --> J[Generate Report]
    
    G --> K[Select Report Parameters]
    K --> L[Choose Metrics]
    L --> M[Set Visualization Type]
    M --> N[Save Report Template]
    N --> J
    
    J --> O[View Report Results]
    O --> P{Export/Share?}
    
    P -->|Export| Q[Download Report]
    P -->|Share| R[Schedule Report Distribution]
    P -->|Dashboard| S[Add to Dashboard]
    
    Q --> T[Report Generated]
    R --> T
    S --> U[Dashboard Updated]
```

## 11. Issue Management & Support Flow

```mermaid
flowchart TD
    A[User Encounters Problem] --> B[Report Issue]
    B --> C[Create Support Ticket]
    
    C --> D[Issue Categorized]
    D --> E[Priority Assigned]
    E --> F[Admin Notified]
    
    F --> G[Admin Reviews Issue]
    G --> H{Issue Type?}
    
    H -->|Technical| I[Assign to Technical Team]
    H -->|Operational| J[Assign to Operations Team]
    H -->|Account Related| K[Assign to Account Manager]
    
    I --> L[Technical Investigation]
    J --> M[Operational Review]
    K --> N[Account Review]
    
    L --> O[Develop Solution]
    M --> O
    N --> O
    
    O --> P[Apply Fix/Resolution]
    P --> Q[Test Solution]
    Q --> R{Fixed?}
    
    R -->|Yes| S[Close Issue]
    R -->|No| T[Escalate Issue]
    T --> U[Reassign with Higher Priority]
    U --> G
    
    S --> V[User Notified of Resolution]
    V --> W[Issue Closed]
```

## 12. Inventory Management Flow (Pallet Extension)

```mermaid
flowchart TD
    A[Inventory Manager Logs In] --> B[Access Inventory Management]
    B --> C[View Inventory Dashboard]
    
    C --> D{Action Type?}
    D -->|Add Items| E[Create New Inventory Entry]
    D -->|Monitor| F[Track Inventory Levels]
    D -->|Adjust| G[Modify Existing Inventory]
    
    E --> H[Select Product Type]
    H --> I[Enter Product Details]
    I --> J[Set Initial Quantity]
    J --> K[Define Storage Location]
    K --> L[Upload Product Images]
    L --> M[Set Inventory Alerts]
    M --> N[Save New Inventory]
    
    F --> O[View Stock Levels]
    O --> P[Analyze Inventory Metrics]
    P --> Q[Generate Inventory Reports]
    Q --> R[Set Low Stock Alerts]
    
    G --> S[Select Inventory Item]
    S --> T[Update Quantity]
    T --> U{Reason for Change?}
    
    U -->|Sale| V[Process Sale Transaction]
    U -->|Restock| W[Record Restock]
    U -->|Damage| X[Record Loss]
    U -->|Transfer| Y[Process Location Transfer]
    
    V --> Z[Update Inventory Record]
    W --> Z
    X --> Z
    Y --> Z
```

## 13. Accounting & Invoicing Flow (Ledger Extension)

```mermaid
flowchart TD
    A[Finance User Logs In] --> B[Access Ledger Module]
    B --> C[View Financial Dashboard]
    
    C --> D{Task Type?}
    D -->|Invoicing| E[Manage Invoices]
    D -->|Expenses| F[Track Expenses]
    D -->|Reports| G[Generate Financial Reports]
    D -->|Settings| H[Configure Financial Settings]
    
    E --> I{Invoice Action?}
    I -->|Create| J[Create New Invoice]
    I -->|Send| K[Send Invoice to Customer]
    I -->|Track| L[Monitor Invoice Status]
    
    J --> M[Select Customer]
    M --> N[Add Line Items]
    N --> O[Apply Taxes/Discounts]
    O --> P[Set Payment Terms]
    P --> Q[Save Invoice]
    
    F --> R[Record New Expense]
    R --> S[Categorize Expense]
    S --> T[Attach Receipt]
    T --> U[Associate with Cost Center]
    U --> V[Save Expense Record]
    
    G --> W[Select Report Type]
    W --> X[Set Time Period]
    X --> Y[Generate Financial Statement]
    Y --> Z[Export/Share Report]
    
    K --> AA[Customer Receives Invoice]
    AA --> AB[Payment Process Initiated]
    AB --> AC[Payment Received]
    AC --> AD[Reconcile Payment]
    AD --> AE[Update Books]
```

## 14. Custom Maps & Routing Engine Integration Flow

```mermaid
flowchart TD
    A[Admin Logs In] --> B[Access Mapping Configuration]
    B --> C[View Current Map Provider]
    
    C --> D{Action?}
    D -->|Change Provider| E[Select New Map Provider]
    D -->|Configure| F[Adjust Map Settings]
    
    E --> G[Choose Provider]
    G -->|Google Maps| H[Configure Google Maps API]
    G -->|Mapbox| I[Configure Mapbox API]
    G -->|Custom| J[Set Up Custom Map Service]
    
    H --> K[Enter API Credentials]
    I --> K
    J --> K
    
    K --> L[Configure API Limits]
    L --> M[Test Map Connection]
    M --> N{Connection Successful?}
    
    N -->|Yes| O[Apply Map Provider]
    N -->|No| P[Troubleshoot Connection]
    P --> K
    
    F --> Q[Set Default Map View]
    Q --> R[Configure Routing Parameters]
    R --> S[Set Traffic Display Options]
    S --> T[Define Custom Map Styling]
    T --> U[Save Map Configuration]
    
    O --> V[Update System Maps]
    U --> V
    V --> W[Maps Updated Successfully]
```

## 15. User Permissions & Role Management Flow

```mermaid
flowchart TD
    A[Admin Logs In] --> B[Access User Management]
    B --> C[View Users & Permissions]
    
    C --> D{Action Type?}
    D -->|User Management| E[Manage Users]
    D -->|Role Management| F[Manage Roles]
    D -->|Permission Setup| G[Configure Permissions]
    
    E --> H{User Action?}
    H -->|Create| I[Add New User]
    H -->|Modify| J[Edit Existing User]
    H -->|Deactivate| K[Disable User Access]
    
    I --> L[Enter User Details]
    L --> M[Assign Roles]
    M --> N[Set Access Level]
    N --> O[Send Invitation]
    
    J --> P[Update User Information]
    P --> Q[Modify Role Assignments]
    Q --> R[Adjust Permissions]
    
    F --> S[View Existing Roles]
    S --> T{Role Action?}
    T -->|Create| U[Create New Role]
    T -->|Modify| V[Edit Role]
    
    U --> W[Define Role Name]
    W --> X[Select Base Permissions]
    X --> Y[Set Role Hierarchy]
    Y --> Z[Save Role]
    
    G --> AA[View Permission Matrix]
    AA --> AB[Configure Module Access]
    AB --> AC[Set Operation Permissions]
    AC --> AD[Define Data Access Limits]
    AD --> AE[Apply Permission Changes]
```

## Fleetbase B2B and B2C Support
Yes, Fleetbase supports both B2B (Business-to-Business) and B2C (Business-to-Consumer) logistics models through its modular architecture and flexible extensions.
### B2B Support
Fleetbase's B2B capabilities focus on:
**Enterprise-level Logistics Management**: The core platform handles complex logistics operations between businesses, including fleet management, vendor integrations, and order processing workflows.
**API & Webhook Management**: Robust API infrastructure allows businesses to integrate Fleetbase with their existing systems and create custom workflows.
**Role-based Access Control**: The platform's comprehensive user permissions and role management system supports organizational hierarchies typical in B2B relationships.
**Multi-entity Management**: The database schema shows relationships between companies, vendors, fleets, and drivers, enabling management of complex B2B logistics networks.
### B2C Support
For B2C logistics, Fleetbase offers:
**Storefront Application**: A dedicated customer-facing mobile app for end consumers to place orders directly, browse products, and track deliveries.
**Consumer-facing Features**: The codebase includes components for customer accounts, order tracking, payment processing, and reviews.
**Last-mile Delivery**: The Navigator app provides driver tracking functionality that can be exposed to end customers for real-time delivery updates.
## Onboarding Processes
### B2B Onboarding Process
The B2B onboarding flow typically involves:
**Organization Setup**:
Creating a company account with organizational details
Email verification of the admin account
Setting up roles and permissions for team members
**Configuration**:
Defining service areas/zones
Setting up vehicle and driver management
Configuring order processing workflows
**Integration**:
Generating API credentials
Setting up webhooks for integration with existing systems
Configuring vendor integrations if needed
**Team Onboarding**:
Inviting team members via email
Assigning appropriate roles and permissions
Training on platform usage
### B2C Onboarding Process
For B2C operations, the process typically involves:
**Business Setup**:
Creating a company account with business details
Setting up storefront configurations
Configuring payment gateways
**Product/Service Configuration**:
Creating service offerings or products
Setting pricing and availability
Configuring delivery options
**Customer-facing App Setup**:
Customizing the Storefront App with branding
Setting up customer registration flows
Configuring payment methods for customers
**Driver Network**:
Setting up the Navigator App for drivers
Configuring driver onboarding processes
Setting up real-time tracking for customers
## Technical Implementation
The Fleetbase system handles this dual-model approach through:
**Modular Architecture**: The core platform handles common functionality, while extensions like Storefront handle B2C-specific features.
**Flexible Data Model**: The database schema supports both direct customer relationships (B2C) and complex business relationships (B2B).
**API-first Design**: All functionality is accessible via APIs, allowing for custom integrations regardless of business model.
**Role-based Access**: The permissions system accommodates both simple B2C roles and complex B2B organizational structures.
Both onboarding processes use the same core platform but focus on different aspects of the system depending on the business model being implemented. The initial onboarding screens are the same, but the subsequent configuration steps and extension usage differ based on whether the organization is primarily focused on B2B or B2C logistics operations.
















Make a note of something











I derived all these flows from analyzing the Fleetbase codebase. The diagrams are based on:

1. Database schema relationships visible in `database.mmd` which shows how different entities connect (like users, orders, fleets, vehicles, etc.)

2. Controller logic in files like `console/app/controllers/` that shows how different actions are processed

3. Route definitions that indicate user navigation paths

4. README documentation that describes the platform's functionality and extensions

5. Component interactions visible in the JavaScript and template files

The flows represent my interpretation of how users would interact with the system based on the available code structure, database relationships, and UI components I found in the repository. I didn't have access to any formal documentation of these flows outside what was available in the codebase itself.

Some flows (like the extension-specific ones for Pallet and Ledger) were inferred from mentions in the roadmap and the database schema that showed relevant tables and relationships needed to support those features.

--- 
*Date: 2025-05-24 08:48:31*  
*User: Ahmad Hassan*