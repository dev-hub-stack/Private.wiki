# QuickBooks Desktop Integration Progress

## 1. Initial Setup and Configuration

### 1.1 Database Structure
- Created migration for sync tables (`qbd_sync_jobs` and `qbd_sync_logs`)
- Implemented models with proper associations and validations:
  - `Qbd::SyncJob` for tracking sync operations
  - `Qbd::SyncLog` for logging XML requests/responses

### 1.2 Feature Configuration
- Added feature flag in `config/features.yml`:
  ```yaml
  qbd_sync:
    enabled: true
    mode: desktop
    web_connector:
      polling_interval: 15
      timeout: 120
      max_retries: 3
  ```

## 2. Model Implementation

### 2.1 SyncJob Model
```ruby
module Qbd
  class SyncJob < ApplicationRecord
    has_many :sync_logs, class_name: 'Qbd::SyncLog', dependent: :destroy
    
    validates :entity_type, presence: true, inclusion: { in: %w[product customer] }
    validates :operation, presence: true, inclusion: { in: %w[add modify query] }
    validates :status, presence: true, inclusion: { in: %w[pending processing completed failed] }
    
    # Scopes and status methods implemented
  end
end
```

### 2.2 SyncLog Model
```ruby
module Qbd
  class SyncLog < ApplicationRecord
    belongs_to :sync_job, class_name: 'Qbd::SyncJob'
    
    validates :direction, presence: true, inclusion: { in: %w[to_qbd from_qbd] }
    validates :request_xml, presence: true
  end
end
```

## 3. QBD Mappable Concern

### 3.1 Implementation
- Created `QbdMappable` concern for models that need QBD sync
- Implemented automatic sync job creation on model changes
- Added entity type detection based on model class

### 3.2 Product Integration
- Added QbdMappable to Product model
- Implemented `to_qbd_attributes` method for QBD field mapping:
  ```ruby
  def to_qbd_attributes
    {
      'Name' => product_name,
      'SalesDesc' => description,
      'SalesPrice' => price,
      'IncomeAccountRef' => { 'FullName' => income_account_ref },
      'QuantityOnHand' => quantity,
      'COGSAccountRef' => { 'FullName' => expense_account_ref }
    }
  end
  ```

## 4. Web Connector Integration

### 4.1 SOAP Controller Setup
- Added `wash_out` gem for SOAP support
- Created `QbdController` with required Web Connector endpoints:
  - `serverVersion`
  - `clientVersion`
  - `authenticate`
  - `sendRequestXML`
  - `receiveResponseXML`
  - `connectionError`
  - `closeConnection`

### 4.2 QWC File Generation
- Created Rake task for generating .QWC file
- Implemented XML template with proper configuration
- Added UUID generation for unique identifiers

### 4.3 Routes Configuration
```ruby
# config/routes.rb
wash_out :qbd
```

## 5. XML Builder Service

### 5.1 Implementation
- Created `Qbd::XmlBuilder` service for generating QBD XML
- Implemented methods for different entity types:
  - `build_item_add(product)`
  - `build_customer_add(dealer)`

## 6. Documentation

### 6.1 README Updates
- Added QBD integration section
- Included setup instructions
- Documented next steps

## Next Steps

1. **Web Connector Testing**
   - Install Web Connector on Windows machine
   - Test handshake with Rails application
   - Verify SOAP communication

2. **Product Sync Implementation**
   - Test XML generation for products
   - Implement sync job processing
   - Add error handling and retries

3. **Admin Interface**
   - Add sync job monitoring
   - Implement manual sync triggers
   - Add sync status reporting

4. **Error Handling**
   - Implement proper error logging
   - Add retry mechanisms
   - Create error notification system

## Technical Notes

- Using `wash_out` gem for SOAP support
- XML generation follows QBD 13.0 specification
- Sync jobs use background processing
- Feature flags for easy toggling of functionality

## Setup Instructions

### Prerequisites
1. QuickBooks Desktop installed on Windows machine
2. Intuit Web Connector installed
3. Rails application running and accessible

### Configuration Steps
1. Generate QWC file:
   ```bash
   rails qbd:generate_qwc
   ```

2. Start Rails server:
   ```bash
   rails server
   ```

3. Configure Web Connector:
   - Open Web Connector
   - Add the generated .QWC file
   - Set credentials (if required)
   - Click "Update Selected"

### Testing the Integration
1. Create a new product in Rails app
2. Check `qbd_sync_jobs` table for new job
3. Verify XML generation
4. Monitor Web Connector for sync

## Troubleshooting

### Common Issues
1. **Web Connector Connection Failed**
   - Check Rails server is running
   - Verify endpoint URL in .QWC file
   - Check network connectivity

2. **SOAP Errors**
   - Verify SOAP controller implementation
   - Check XML format
   - Review Web Connector logs

3. **Sync Job Failures**
   - Check job status in database
   - Review sync logs
   - Verify product data format

## API Reference

### QBD Controller Endpoints
- `serverVersion`: Returns API version
- `clientVersion`: Handles client version check
- `authenticate`: Handles authentication
- `sendRequestXML`: Sends XML to QBD
- `receiveResponseXML`: Receives QBD response
- `connectionError`: Handles connection errors
- `closeConnection`: Closes QBD connection

### XML Builder Methods
- `build_item_add(product)`: Generates XML for product sync
- `build_customer_add(dealer)`: Generates XML for dealer sync

## Security Considerations

1. **Authentication**
   - Implement proper authentication in Web Connector
   - Use secure credentials
   - Regular credential rotation

2. **Data Protection**
   - Encrypt sensitive data
   - Secure XML transmission
   - Regular security audits

3. **Access Control**
   - Role-based access to sync features
   - Audit logging
   - Regular access reviews

## Architecture Diagrams

### 1. High-Level Integration Flow
```mermaid
graph TD
    A[Rails App] -->|SOAP| B[Web Connector]
    B -->|XML| C[QuickBooks Desktop]
    C -->|Response| B
    B -->|Response| A
    
    subgraph "Rails App"
        D[Product/Dealer Models] -->|Changes| E[Sync Jobs]
        E -->|XML| F[SOAP Controller]
    end
    
    subgraph "Web Connector"
        G[QWC File] -->|Config| B
    end
```

### 2. Dealer to Customer Sync Flow
```mermaid
graph TD
    A[User with Dealer Role] -->|Created/Updated| B[QbdMappable Concern]
    B -->|Triggers| C[Sync Job Creation]
    C -->|Processes| D[XML Builder]
    D -->|Generates| E[Customer XML]
    E -->|Queued| F[Web Connector]
    F -->|Syncs| G[QuickBooks Desktop]
    
    subgraph "User Model"
        H[state: 'dealer'] -->|Maps to| I[QBD Customer]
    end
```

### 3. Data Mapping Flow
```mermaid
graph LR
    A[User Model] -->|Maps| B[QBD Customer]
    
    subgraph "User Fields"
        C[first_name] -->|Maps to| D[FirstName]
        E[last_name] -->|Maps to| F[LastName]
        G[email] -->|Maps to| H[Email]
        I[phone] -->|Maps to| J[Phone]
        K[address] -->|Maps to| L[Address]
    end
```

## Dealer to Customer Sync Implementation

### 1. User Model Integration
```ruby
class User < ApplicationRecord
  include QbdMappable
  
  # Existing code...
  
  def to_qbd_attributes
    {
      'FirstName' => first_name,
      'LastName' => last_name,
      'CompanyName' => company_name,
      'Email' => email,
      'Phone' => phone,
      'BillAddress' => {
        'Addr1' => billing_address&.line1,
        'Addr2' => billing_address&.line2,
        'City' => billing_address&.city,
        'State' => billing_address&.state,
        'PostalCode' => billing_address&.zip,
        'Country' => billing_address&.country
      },
      'ShipAddress' => {
        'Addr1' => shipping_address&.line1,
        'Addr2' => shipping_address&.line2,
        'City' => shipping_address&.city,
        'State' => shipping_address&.state,
        'PostalCode' => shipping_address&.zip,
        'Country' => shipping_address&.country
      }
    }
  end
end
```

### 2. Sync Process Flow

1. **User Creation/Update**
   - When a user with `state: 'dealer'` is created or updated
   - The `QbdMappable` concern triggers a sync job

2. **Sync Job Creation**
   ```ruby
   Qbd::SyncJob.create!(
     entity_type: 'customer',
     operation: new_record? ? 'add' : 'modify',
     payload: to_qbd_attributes,
     status: 'pending'
   )
   ```

3. **XML Generation**
   - The XML builder creates a QBD customer XML
   - Maps user fields to QBD customer fields
   - Includes billing and shipping addresses

4. **Web Connector Processing**
   - Web Connector picks up the sync job
   - Sends XML to QuickBooks Desktop
   - Receives and processes the response

### 3. Field Mapping

| User Field | QBD Customer Field | Notes |
|------------|-------------------|--------|
| first_name | FirstName | Required |
| last_name | LastName | Required |
| company_name | CompanyName | Optional |
| email | Email | Required |
| phone | Phone | Optional |
| billing_address | BillAddress | Structured address |
| shipping_address | ShipAddress | Structured address |

### 4. Error Handling

1. **Validation Errors**
   - Check required fields before sync
   - Log validation errors in sync logs

2. **Sync Failures**
   - Retry mechanism for failed syncs
   - Error notification system
   - Manual retry option in admin interface

### 5. Testing Strategy

1. **Unit Tests**
   - Test field mapping
   - Test XML generation
   - Test sync job creation

2. **Integration Tests**
   - Test Web Connector communication
   - Test end-to-end sync process
   - Test error handling

3. **Manual Testing**
   - Create test dealer accounts
   - Verify sync in QuickBooks Desktop
   - Check address formatting
   - Verify updates sync correctly 

## Sync Logging and Monitoring

### 1. Sync Log Structure
```ruby
module Qbd
  class SyncLog < ApplicationRecord
    belongs_to :sync_job, class_name: 'Qbd::SyncJob'
    
    # Log Types
    enum log_type: {
      request: 'request',
      response: 'response',
      error: 'error',
      info: 'info'
    }
    
    # Log Levels
    enum severity: {
      debug: 'debug',
      info: 'info',
      warning: 'warning',
      error: 'error',
      fatal: 'fatal'
    }
    
    validates :direction, presence: true, inclusion: { in: %w[to_qbd from_qbd] }
    validates :request_xml, presence: true
    validates :log_type, presence: true
    validates :severity, presence: true
  end
end
```

### 2. Failure Tracking
```ruby
module Qbd
  class SyncJob < ApplicationRecord
    # ... existing code ...
    
    def log_failure(error)
      update!(
        status: 'failed',
        error_message: error.message,
        error_details: {
          backtrace: error.backtrace,
          error_type: error.class.name,
          occurred_at: Time.current
        }.to_json
      )
      
      sync_logs.create!(
        direction: 'to_qbd',
        log_type: 'error',
        severity: 'error',
        request_xml: payload.to_json,
        response_xml: error.message,
        metadata: {
          error_type: error.class.name,
          backtrace: error.backtrace
        }
      )
    end
  end
end
```

### 3. Manual Sync Trigger UI

#### 3.1 Controller
```ruby
# app/controllers/qbd/sync_jobs_controller.rb
module Qbd
  class SyncJobsController < ApplicationController
    before_action :set_sync_job, only: [:show, :retry]
    
    def index
      @sync_jobs = SyncJob.includes(:sync_logs)
                         .order(created_at: :desc)
                         .page(params[:page])
    end
    
    def show
      @sync_logs = @sync_job.sync_logs.order(created_at: :desc)
    end
    
    def retry
      if @sync_job.failed?
        @sync_job.update!(status: 'pending')
        redirect_to qbd_sync_jobs_path, notice: 'Sync job queued for retry'
      else
        redirect_to qbd_sync_jobs_path, alert: 'Only failed jobs can be retried'
      end
    end
    
    def manual_sync
      entity = case params[:entity_type]
               when 'product'
                 Product.find(params[:entity_id])
               when 'customer'
                 User.find(params[:entity_id])
               end
               
      if entity
        job = SyncJob.create!(
          entity_type: params[:entity_type],
          operation: 'add',
          payload: entity.to_qbd_attributes,
          status: 'pending',
          triggered_by: current_user.id
        )
        
        redirect_to qbd_sync_jobs_path, notice: 'Manual sync job created'
      else
        redirect_to qbd_sync_jobs_path, alert: 'Entity not found'
      end
    end
    
    private
    
    def set_sync_job
      @sync_job = SyncJob.find(params[:id])
    end
  end
end
```

#### 3.2 Views
```slim
/ app/views/qbd/sync_jobs/index.html.slim
.card
  .card-header
    h5 Sync Jobs
    .float-end
      = link_to 'Manual Sync', new_qbd_sync_job_path, class: 'btn btn-primary'
  
  .card-body
    table.table
      thead
        tr
          th Entity Type
          th Operation
          th Status
          th Created At
          th Error
          th Actions
      tbody
        - @sync_jobs.each do |job|
          tr
            td = job.entity_type
            td = job.operation
            td
              span class="badge bg-#{job.status_color}"
                = job.status
            td = job.created_at
            td = job.error_message
            td
              = link_to 'View', qbd_sync_job_path(job), class: 'btn btn-sm btn-info'
              - if job.failed?
                = link_to 'Retry', retry_qbd_sync_job_path(job), 
                  method: :post, 
                  class: 'btn btn-sm btn-warning',
                  data: { confirm: 'Are you sure you want to retry this job?' }
```

### 4. Sync Job Monitoring

#### 4.1 Job Status Tracking
```ruby
module Qbd
  class SyncJob < ApplicationRecord
    # ... existing code ...
    
    def status_color
      case status
      when 'pending' then 'warning'
      when 'processing' then 'info'
      when 'completed' then 'success'
      when 'failed' then 'danger'
      end
    end
    
    def processing_time
      return nil unless processed_at
      processed_at - created_at
    end
    
    def retry_count
      sync_logs.where(log_type: 'error').count
    end
  end
end
```

#### 4.2 Log Analysis
```ruby
module Qbd
  class SyncLog < ApplicationRecord
    # ... existing code ...
    
    def self.error_summary
      where(log_type: 'error')
        .group(:severity)
        .count
    end
    
    def self.recent_errors(limit: 10)
      where(log_type: 'error')
        .order(created_at: :desc)
        .limit(limit)
    end
  end
end
```

### 5. Manual Sync Triggers

#### 5.1 Product/User Views
```slim
/ app/views/products/show.html.slim
.card
  .card-header
    h5 QuickBooks Sync Status
  .card-body
    - if @product.qbd_sync_jobs.any?
      .mb-3
        strong Last Sync:
        = @product.qbd_sync_jobs.last.created_at
      .mb-3
        strong Status:
        span class="badge bg-#{@product.qbd_sync_jobs.last.status_color}"
          = @product.qbd_sync_jobs.last.status
    = link_to 'Sync Now', 
      manual_sync_qbd_sync_jobs_path(entity_type: 'product', entity_id: @product.id),
      method: :post,
      class: 'btn btn-primary',
      data: { confirm: 'Are you sure you want to sync this product now?' }
```

### 6. Error Notification System

```ruby
# app/models/qbd/sync_job.rb
module Qbd
  class SyncJob < ApplicationRecord
    # ... existing code ...
    
    after_update :notify_on_failure, if: :saved_change_to_status?
    
    private
    
    def notify_on_failure
      return unless failed?
      
      # Send email notification
      QbdMailer.sync_failed(self).deliver_later
      
      # Log to monitoring service
      Rails.logger.error("QBD Sync Failed: #{error_message}")
      
      # Create system notification
      SystemNotification.create!(
        title: 'QBD Sync Failed',
        message: "Sync job #{id} failed: #{error_message}",
        level: 'error',
        source: 'qbd_sync'
      )
    end
  end
end 