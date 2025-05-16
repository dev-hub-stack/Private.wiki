# Dealer Portal Separation Strategy

## Table of Contents
1. [Overview](#overview)
2. [Current Implementation](#current-implementation)
3. [Proposed Architecture](#proposed-architecture)
4. [Implementation Strategy](#implementation-strategy)
5. [Database Structure](#database-structure)
6. [API Structure](#api-structure)
7. [Migration Strategy](#migration-strategy)
8. [Future Considerations](#future-considerations)
9. [Benefits](#benefits)
10. [Challenges and Solutions](#challenges-and-solutions)

## Overview

This document outlines the strategy for separating the dealer portal from the main application. The goal is to create a scalable, maintainable, and future-proof architecture that allows for independent development and deployment of dealer-specific features.

## Current Implementation

### Key Components
- Dealers are implemented as a type of `Account` with a separate `Dealer` model
- User state system for promoting prospects to dealers
- Dealer-specific price books and pricing
- QuickBooks integration for dealer sync
- Order management system with dealer integration

### Current Structure
```text
oneforce/
├── app/
│   ├── models/
│   │   ├── dealer.rb
│   │   ├── account.rb
│   │   └── price_book.rb
│   ├── controllers/
│   │   ├── dealers_controller.rb
│   │   └── price_books_controller.rb
│   └── views/
│       └── dealers/
├── config/
└── db/


## Proposed Architecture

### Directory Structure
oneforce/
├── admin-portal/          # Current admin application
├── dealer-portal/         # New dealer application
├── shared/                # Shared components
│   ├── models/            # Core business models
│   ├── services/          # Shared business logic
│   └── lib/               # Shared utilities
└── api/                   # API gateway




### Shared Components
```ruby
# shared/models/dealer.rb
module Shared
  class Dealer < ApplicationRecord
    # Core dealer attributes and relationships
    # Basic validations
    # Common business logic
  end
end

# shared/services/price_book_service.rb
module Shared
  class PriceBookService
    # Core price book logic
    # Common calculations
    # Shared business rules
  end
end
```

### Dealer Portal Specific
```ruby
# dealer-portal/app/models/dealer.rb
class Dealer < Shared::Dealer
  # Dealer-specific attributes
  # Dealer-specific validations
  # Dealer-specific business logic
  # Dealer-specific reporting
  # Dealer-specific integrations
end

# dealer-portal/app/services/dealer_reporting_service.rb
class DealerReportingService
  # Dealer-specific reporting logic
  # Dealer-specific analytics
  # Dealer-specific metrics
end
```

## Implementation Strategy

### 1. Shared Components
- Core business models
- Common services
- Shared utilities
- Base controllers
- Common middleware

### 2. Dealer Portal
- Dealer-specific models
- Dealer-specific controllers
- Dealer-specific views
- Dealer-specific services
- Dealer-specific background jobs
- Dealer-specific API endpoints

### 3. Admin Portal
- Admin-specific models
- Admin-specific controllers
- Admin-specific views
- Admin-specific services
- Admin-specific background jobs
- Admin-specific API endpoints

## Database Structure

### Shared Tables
```ruby
create_table "dealers" do |t|
  t.string "name"
  t.string "email"
  t.string "phone"
  t.string "status"
  t.timestamps
end

create_table "price_books" do |t|
  t.string "name"
  t.decimal "discount_percentage"
  t.date "valid_from"
  t.date "valid_to"
  t.timestamps
end
```

### Dealer Portal Specific Tables
```ruby
create_table "dealer_reports" do |t|
  t.references :dealer
  t.jsonb "report_data"
  t.string "report_type"
  t.timestamps
end

create_table "dealer_inventory" do |t|
  t.references :dealer
  t.references :product
  t.integer "quantity"
  t.decimal "reorder_point"
  t.timestamps
end
```

## API Structure

### Dealer API
```ruby
# api/app/controllers/dealer_api_controller.rb
class DealerApiController < ApplicationController
  # Dealer-specific API endpoints
  # Dealer-specific authentication
  # Dealer-specific rate limiting
end
```

### Admin API
```ruby
# api/app/controllers/admin_api_controller.rb
class AdminApiController < ApplicationController
  # Admin-specific API endpoints
  # Admin-specific authentication
  # Admin-specific rate limiting
end
```

## Migration Strategy

1. **Preparation Phase**
   - Create new dealer portal application
   - Set up shared components
   - Define API contracts
   - Plan database migrations

2. **Implementation Phase**
   - Move shared components
   - Implement dealer-specific features
   - Set up API endpoints
   - Configure authentication

3. **Testing Phase**
   - Unit tests
   - Integration tests
   - Performance tests
   - Security tests

4. **Deployment Phase**
   - Deploy shared components
   - Deploy dealer portal
   - Deploy API gateway
   - Monitor and optimize

## Future Considerations

### 1. Dealer-Specific Features
- Advanced reporting and analytics
- Inventory management
- Marketing tools
- Performance metrics
- Custom workflows
- Third-party integrations

### 2. Technical Considerations
- Caching strategies
- Background jobs
- Third-party integrations
- Monitoring and logging
- Backup strategies
- Security measures
- Performance optimizations

### 3. Business Considerations
- Scalability
- Maintenance
- Cost optimization
- Feature prioritization
- User experience
- Security compliance

## Benefits

1. **Technical Benefits**
   - Complete separation of concerns
   - Independent scaling
   - Easier feature addition
   - Better performance
   - Simplified testing
   - Clear security boundaries
   - Independent deployment

2. **Business Benefits**
   - Faster feature development
   - Better resource allocation
   - Improved maintainability
   - Enhanced security
   - Better user experience
   - Future-proof architecture

## Challenges and Solutions

### 1. Data Consistency
**Challenge**: Maintaining data consistency across portals
**Solution**: 
- Use shared models for core data
- Implement event-driven architecture
- Use database transactions
- Implement proper validation

### 2. Performance
**Challenge**: Ensuring optimal performance
**Solution**:
- Implement proper caching
- Use database indexing
- Optimize queries
- Use background jobs
- Implement rate limiting

### 3. Security
**Challenge**: Maintaining security across portals
**Solution**:
- Implement proper authentication
- Use role-based access control
- Implement API security
- Use proper encryption
- Regular security audits

### 4. Maintenance
**Challenge**: Maintaining multiple applications
**Solution**:
- Use shared components
- Implement proper documentation
- Use automated testing
- Implement CI/CD
- Regular code reviews

## Conclusion

The proposed architecture provides a solid foundation for separating the dealer portal while maintaining the benefits of shared components. This approach allows for independent development and deployment of dealer-specific features while ensuring data consistency and security across the system.

## Next Steps

1. Review and approve architecture
2. Create detailed implementation plan
3. Set up development environment
4. Begin implementation
5. Regular progress reviews
6. Testing and deployment
7. Monitoring and optimization