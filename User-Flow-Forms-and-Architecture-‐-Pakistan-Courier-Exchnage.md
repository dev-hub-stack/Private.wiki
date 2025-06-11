# User Flow Forms and Architecture - Pakistan Courier Exchnage

## Customer/Shipper Registration Form Structure

```
┌─ COMPANY INFORMATION ────────────────────────────┐
│ • Company Name *                                 │
│ • Business Registration Number *                 │
│ • Business License Upload *                      │
│ • Company Type (Ltd, Partnership, Sole Prop)    │
│ • Industry Type (Manufacturing, Retail, etc.)   │
└─────────────────────────────────────────────────┘

┌─ CONTACT DETAILS ────────────────────────────────┐
│ • Primary Contact Name *                         │
│ • Email Address * (with OTP verification)       │
│ • Phone Number * (with SMS verification)        │
│ • Office Address (GPS integrated)               │
│ • Billing Address                                │
└─────────────────────────────────────────────────┘

┌─ ACCOUNT SETUP ──────────────────────────────────┐
│ • Language Preference * (Urdu/English/Pashto)   │
│ • Currency Preference (PKR)                     │
│ • Notification Preferences                       │
│ • Service Areas of Interest                      │
└─────────────────────────────────────────────────┘

┌─ BANKING & COMPLIANCE ───────────────────────────┐
│ • Bank Account Details (for payment tracking)   │
│ • Tax Registration Number (NTN)                 │
│ • Sales Tax Number (if applicable)              │
│ • Terms & Conditions Agreement *                │
└─────────────────────────────────────────────────┘
```

## Load/Job Posting Form Structure

```
┌─ CARGO DETAILS ──────────────────────────────────┐
│ • Cargo Type * (General, Fragile, Hazardous)    │
│ • Description *                                  │
│ • Weight (Optional)                              │
│   └─ Unit Selector: [Kg] [Mun (40kg)] [Ton]    │
│ • Dimensions (L x W x H)                        │
│ • Special Handling Instructions                  │
└─────────────────────────────────────────────────┘

┌─ LOCATION & TIMING ──────────────────────────────┐
│ • Pickup Address * (GPS + Manual entry)         │
│ • Pickup Contact Person *                       │
│ • Pickup Date & Time Window *                   │
│ • Delivery Address * (GPS + Manual entry)       │
│ • Delivery Contact Person *                     │
│ • Delivery Date & Time Window *                 │
│ • Multiple stops (if applicable)                │
└─────────────────────────────────────────────────┘

┌─ VEHICLE & REQUIREMENTS ─────────────────────────┐
│ • Vehicle Type (Auto-suggested based on weight) │
│   └─ Options: [Small Van] [LWB] [HGV] [Truck]  │
│ • Manual Override Vehicle Selection             │
│ • Special Equipment Required                     │
│ • Driver Requirements (License type)            │
└─────────────────────────────────────────────────┘

┌─ PRICING & INSURANCE ────────────────────────────┐
│ • System Suggested Rate (Auto-calculated)       │
│ • Maximum Budget (Optional)                     │
│ • Insurance Required * [Yes] [No]               │
│ • Insurance Value (if yes)                      │
│ • Payment Terms (30/60/90 days)                │
└─────────────────────────────────────────────────┘

┌─ TERMS & PUBLICATION ────────────────────────────┐
│ • Terms & Conditions Agreement *                │
│ • Publish to Marketplace [Immediate] [Schedule] │
│ • Bid Duration (1-7 days)                      │
│ • Auto-accept lowest bid [Yes] [No]            │
└─────────────────────────────────────────────────┘
```

## Vendor Registration & Portal Flow

```
┌─ VENDOR TYPE SELECTION ──────────────────────────┐
│ • [Individual Driver/Owner] [Company/Fleet]     │
│ • Operating License Type                         │
│ • Service Areas Coverage                         │
└─────────────────────────────────────────────────┘

┌─ BUSINESS INFORMATION ───────────────────────────┐
│ • Company/Individual Name *                      │
│ • CNIC/Business Registration *                   │
│ • Transport License * (Upload + Verify)         │
│ • Operating Provinces *                          │
│ • Years in Business                              │
└─────────────────────────────────────────────────┘

┌─ FLEET REGISTRATION ─────────────────────────────┐
│ • Vehicle Registration Numbers *                 │
│ • Vehicle Types & Capacities                     │
│ • Fitness Certificates * (Annual validity)      │
│ • Insurance Documents *                          │
│ • Route Permits (Inter-province)                │
└─────────────────────────────────────────────────┘

┌─ VENDOR PORTAL FEATURES ─────────────────────────┐
│ • Dashboard: Available Jobs by Location          │
│ • Filter Jobs: [Route] [Weight] [Date] [Rate]   │
│ • Submit Bids with Rate & Timeline              │
│ • Fleet Management: Assign Drivers & Vehicles   │
│ • Earnings & Performance Analytics              │
│ • Communication with Customers                   │
└─────────────────────────────────────────────────┘
```

## Driver Onboarding Flow

```
┌─ PERSONAL INFORMATION ───────────────────────────┐
│ • Full Name * (As per CNIC)                     │
│ • CNIC Number * (with verification)             │
│ • Phone Number * (Primary contact)              │
│ • Email Address (Optional)                       │
│ • Emergency Contact *                            │
└─────────────────────────────────────────────────┘

┌─ LICENSE & CERTIFICATIONS ───────────────────────┐
│ • Driving License Number *                       │
│ • License Category * [Car/LTV/HTV/PSV]         │
│ • License Expiry Date *                         │
│ • Medical Fitness Certificate *                  │
│ • Professional Driving Certificate              │
└─────────────────────────────────────────────────┘

┌─ APP CONFIGURATION ──────────────────────────────┐
│ • Language Preference * [Urdu/English/Pashto]   │
│ • Voice Command Setup                            │
│ • Notification Preferences                       │
│ • GPS Tracking Consent *                        │
│ • Working Hours Preference                       │
└─────────────────────────────────────────────────┘
```

## Architectural Integration Points with Fleetbase

### Fleetbase Core Extensions Required

```
1. Multi-Tenant User Management
   ├─ Extended User Roles (Customer, Vendor, Driver, Admin)
   ├─ Tenant Isolation for Vendor Data
   └─ Custom Authentication Flow

2. Order Management Extensions  
   ├─ Bid Tracking Fields
   ├─ Marketplace Status Workflow
   └─ Multi-Vendor Assignment Logic

3. Fleet Management Enhancements
   ├─ Vendor-Specific Fleet Isolation
   ├─ Self-Service Fleet Registration
   └─ Compliance Document Tracking
```

### Custom Microservices Architecture

```
┌─ FRONTEND LAYER ─────────────────────────────────┐
│ Customer Portal │ Vendor Portal │ Driver App      │
│ (Fleetbase +    │ (Custom React)│ (Navigator +    │
│  Customization) │               │  Custom)        │
└─────────────────────────────────────────────────┘
                        │
┌─ API GATEWAY ────────────────────────────────────┐
│ Route Management & Authentication                │
│ /api/fleetbase/* → Fleetbase Core               │
│ /api/marketplace/* → Custom Services             │
└─────────────────────────────────────────────────┘
                        │
┌─ MICROSERVICES LAYER ────────────────────────────┐
│ ┌─Fleetbase Core─┐ ┌─Bidding Service─┐           │
│ │ • Orders       │ │ • Real-time Bids│           │
│ │ • Tracking     │ │ • Notifications │           │
│ │ • Routing      │ │ • Matching Logic│           │
│ └────────────────┘ └─────────────────┘           │
│                                                  │
│ ┌─Multi-lang────┐ ┌─Compliance────┐             │
│ │ • Translation │ │ • Certificate │             │
│ │ • Voice Cmds  │ │ • Customs API │             │
│ │ • RTL Support │ │ • Tracking    │             │
│ └───────────────┘ └───────────────┘             │
└─────────────────────────────────────────────────┘
                        │
┌─ DATA LAYER ─────────────────────────────────────┐
│ Fleetbase DB │ Custom DB │ External APIs        │
│ • Orders     │ • Bids    │ • Customs           │
│ • Tracking   │ • Vendors │ • Insurance         │
│ • Fleet      │ • Compliance│ • Maps            │
└─────────────────────────────────────────────────┘
```

## Implementation Strategy

### Phase 1: Fleetbase Foundation (Months 1-3)
- Deploy Fleetbase core system
- Implement basic vendor management
- Create simple bidding workflow
- Basic multi-language framework

### Phase 2: Marketplace Features (Months 4-6)  
- Real-time bidding system
- Vendor portal development
- Compliance service integration
- Insurance provider APIs

### Phase 3: Pakistani Localization (Months 7-9)
- Complete multi-language implementation
- Voice command integration
- Pakistan Customs API integration
- Local payment methods

### Phase 4: Optimization (Months 10-12)
- Performance tuning
- Analytics and reporting
- Mobile app enhancements
- Production deployment

This architecture maximizes Fleetbase utilization while building targeted solutions for Pakistani market requirements.