# QuickBooks Desktop Sync: Products & Customers Implementation Plan

## Phase 1: Foundation Setup (Week 1)

### 1.1 Environment Setup
- [ ] Set up Windows 11 VM for local development
- [ ] Install QuickBooks Desktop Enterprise 2024
- [ ] Configure Web Connector for local development
- [ ] Set up test company file with sample data

### 1.2 Core Dependencies
- [ ] Fork and patch required gems:
  ```ruby
  gem 'qbwc', '~> 1.0'  # QuickBooks Web Connector
  gem 'qbxml', '~> 0.1' # XML builder/parser
  gem 'qbwc_requests'   # Request handlers
  ```
- [ ] Add feature flag to `config/features.yml`:
  ```yaml
  qbd_sync:
    enabled: true
    mode: desktop  # vs 'online'
  ```

### 1.3 Database Schema
```ruby
# db/migrate/YYYYMMDDHHMMSS_create_qbd_sync_tables.rb
class CreateQbdSyncTables < ActiveRecord::Migration[8.0]
  def change
    create_table :qbd_sync_jobs do |t|
      t.string :entity_type    # 'product' or 'customer'
      t.string :operation     # 'add', 'modify', 'query'
      t.jsonb :payload
      t.string :status        # 'pending', 'processing', 'completed', 'failed'
      t.text :error_message
      t.datetime :processed_at
      t.timestamps
    end

    create_table :qbd_sync_logs do |t|
      t.references :qbd_sync_job
      t.string :direction     # 'to_qbd' or 'from_qbd'
      t.text :request_xml
      t.text :response_xml
      t.timestamps
    end
  end
end
```

## Phase 2: Products Sync (Weeks 2-3)

### 2.1 Data Mapping
```ruby
# app/models/concerns/qbd_mappable.rb
module QbdMappable
  extend ActiveSupport::Concern

  def to_qbd_attributes
    {
      'Name' => name,
      'SalesDesc' => description,
      'SalesPrice' => price,
      'IncomeAccountRef' => { 'FullName' => income_account },
      'QuantityOnHand' => stock_quantity,
      'COGSAccountRef' => { 'FullName' => cogs_account }
    }
  end
end

# app/models/product.rb
class Product < ApplicationRecord
  include QbdMappable
  # ... existing code ...
end
```

### 2.2 XML Builder
```ruby
# app/services/qbd/xml_builder.rb
module Qbd
  class XmlBuilder
    def self.build_item_add(product)
      <<~XML
        <?xml version="1.0" encoding="utf-8"?>
        <?qbxml version="13.0"?>
        <QBXML>
          <QBXMLMsgsRq onError="stopOnError">
            <ItemInventoryAddRq requestID="#{SecureRandom.uuid}">
              <ItemInventoryAdd>
                #{product.to_qbd_attributes.map { |k,v| "<#{k}>#{v}</#{k}>" }.join("\n")}
              </ItemInventoryAdd>
            </ItemInventoryAddRq>
          </QBXMLMsgsRq>
        </QBXML>
      XML
    end
  end
end
```

### 2.3 Event Handlers
```ruby
# app/events/product_events.rb
class ProductCreated < ApplicationEvent
  def handle
    Qbd::SyncJob.create!(
      entity_type: 'product',
      operation: 'add',
      payload: record.to_qbd_attributes
    )
  end
end

class ProductUpdated < ApplicationEvent
  def handle
    Qbd::SyncJob.create!(
      entity_type: 'product',
      operation: 'modify',
      payload: record.to_qbd_attributes
    )
  end
end
```

## Phase 3: Customers (Dealers) Sync (Weeks 4-5)

### 3.1 Data Mapping
```ruby
# app/models/dealer.rb
class Dealer < ApplicationRecord
  include QbdMappable

  def to_qbd_attributes
    {
      'Name' => business_name,
      'CompanyName' => legal_name,
      'BillAddress' => {
        'Addr1' => billing_address.street,
        'City' => billing_address.city,
        'State' => billing_address.state,
        'PostalCode' => billing_address.zip,
        'Country' => billing_address.country
      },
      'Email' => primary_email,
      'Phone' => primary_phone,
      'TermsRef' => { 'FullName' => payment_terms },
      'SalesTaxCodeRef' => { 'FullName' => tax_code }
    }
  end
end
```

### 3.2 XML Builder
```ruby
# app/services/qbd/xml_builder.rb
module Qbd
  class XmlBuilder
    def self.build_customer_add(dealer)
      <<~XML
        <?xml version="1.0" encoding="utf-8"?>
        <?qbxml version="13.0"?>
        <QBXML>
          <QBXMLMsgsRq onError="stopOnError">
            <CustomerAddRq requestID="#{SecureRandom.uuid}">
              <CustomerAdd>
                #{dealer.to_qbd_attributes.map { |k,v| "<#{k}>#{v}</#{k}>" }.join("\n")}
              </CustomerAdd>
            </CustomerAddRq>
          </QBXMLMsgsRq>
        </QBXML>
      XML
    end
  end
end
```

### 3.3 Event Handlers
```ruby
# app/events/dealer_events.rb
class DealerCreated < ApplicationEvent
  def handle
    Qbd::SyncJob.create!(
      entity_type: 'customer',
      operation: 'add',
      payload: record.to_qbd_attributes
    )
  end
end

class DealerUpdated < ApplicationEvent
  def handle
    Qbd::SyncJob.create!(
      entity_type: 'customer',
      operation: 'modify',
      payload: record.to_qbd_attributes
    )
  end
end
```

## Phase 4: Sync Service & Queue (Week 6)

### 4.1 Queue Processor
```ruby
# app/services/qbd/queue_processor.rb
module Qbd
  class QueueProcessor
    def process_pending_jobs
      Qbd::SyncJob.pending.find_each do |job|
        process_job(job)
      end
    end

    private

    def process_job(job)
      job.processing!
      
      xml = case job.entity_type
            when 'product'
              XmlBuilder.build_item_add(job.payload)
            when 'customer'
              XmlBuilder.build_customer_add(job.payload)
            end

      response = Qbwc::Request.new(xml).send
      
      job.update!(
        status: 'completed',
        processed_at: Time.current
      )

      Qbd::SyncLog.create!(
        qbd_sync_job: job,
        direction: 'to_qbd',
        request_xml: xml,
        response_xml: response
      )
    rescue StandardError => e
      job.update!(
        status: 'failed',
        error_message: e.message
      )
    end
  end
end
```

### 4.2 Background Job
```ruby
# app/jobs/qbd_sync_job.rb
class QbdSyncJob < ApplicationJob
  queue_as :qbd_sync

  def perform
    Qbd::QueueProcessor.new.process_pending_jobs
  end
end
```

## Phase 5: Testing & Validation (Week 7)

### 5.1 Unit Tests
```ruby
# test/models/qbd_mappable_test.rb
require 'test_helper'

class QbdMappableTest < ActiveSupport::TestCase
  test "product maps to QBD attributes" do
    product = products(:one)
    attrs = product.to_qbd_attributes
    
    assert_equal product.name, attrs['Name']
    assert_equal product.price, attrs['SalesPrice']
  end

  test "dealer maps to QBD attributes" do
    dealer = dealers(:one)
    attrs = dealer.to_qbd_attributes
    
    assert_equal dealer.business_name, attrs['Name']
    assert_equal dealer.primary_email, attrs['Email']
  end
end
```

### 5.2 Integration Tests
```ruby
# test/integration/qbd_sync_test.rb
require 'test_helper'

class QbdSyncTest < ActionDispatch::IntegrationTest
  setup do
    @product = products(:one)
    @dealer = dealers(:one)
  end

  test "syncs new product to QBD" do
    assert_difference -> { Qbd::SyncJob.count } do
      ProductCreated.new(@product).handle
    end
    
    job = Qbd::SyncJob.last
    assert_equal 'product', job.entity_type
    assert_equal 'add', job.operation
  end

  test "syncs new dealer to QBD" do
    assert_difference -> { Qbd::SyncJob.count } do
      DealerCreated.new(@dealer).handle
    end
    
    job = Qbd::SyncJob.last
    assert_equal 'customer', job.entity_type
    assert_equal 'add', job.operation
  end
end
```

## Phase 6: Monitoring & Error Handling (Week 8)

### 6.1 Admin Interface
```ruby
# app/controllers/admin/qbd_sync_jobs_controller.rb
module Admin
  class QbdSyncJobsController < Admin::BaseController
    def index
      @jobs = Qbd::SyncJob.order(created_at: :desc).page(params[:page])
    end

    def retry
      @job = Qbd::SyncJob.find(params[:id])
      @job.update!(status: 'pending')
      QbdSyncJob.perform_later
      redirect_to admin_qbd_sync_jobs_path, notice: 'Job queued for retry'
    end
  end
end
```

### 6.2 Error Monitoring
```ruby
# config/initializers/error_tracking.rb
Rails.application.config.after_initialize do
  Qbd::SyncJob.subscribe_to_events do |event|
    if event.payload[:status] == 'failed'
      ErrorTracker.notify(
        error: event.payload[:error_message],
        context: {
          job_id: event.payload[:id],
          entity_type: event.payload[:entity_type]
        }
      )
    end
  end
end
```

## Next Steps

1. **Week 9-10**: Implement bi-directional sync (QBD → OneForce)
2. **Week 11-12**: Add support for bulk operations
3. **Week 13-14**: Implement conflict resolution
4. **Week 15-16**: Performance optimization and monitoring 