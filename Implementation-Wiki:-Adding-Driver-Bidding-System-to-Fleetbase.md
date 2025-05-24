

# Implementation Wiki: Adding Driver Bidding System to Fleetbase

## Table of Contents

1. [Introduction](#introduction)
2. [Current Order Assignment System](#current-order-assignment-system)
3. [Proposed Bidding System Overview](#proposed-bidding-system-overview)
4. [Technical Implementation](#technical-implementation)
   - [Database Schema Changes](#database-schema-changes)
   - [API Endpoints](#api-endpoints)
   - [Business Logic Implementation](#business-logic-implementation)
   - [Frontend Implementation](#frontend-implementation)
5. [User Flows](#user-flows)
6. [Testing Strategy](#testing-strategy)
7. [Rollout Plan](#rollout-plan)
8. [Monitoring and Maintenance](#monitoring-and-maintenance)

## Introduction

This document outlines the detailed implementation plan for adding a bidding system to Fleetbase's order assignment workflow. This enhancement will allow drivers to bid on orders, and customers to select their preferred driver based on price, ratings, and other factors.

## Current Order Assignment System

### Existing Order Assignment Flow

Currently, Fleetbase supports two methods for order assignment:

1. **Manual Assignment**:
   - Dispatcher/admin manually selects a specific driver for an order through the console
   - The order state changes to "assigned" and a notification is sent to the selected driver
   - The driver can accept or reject the order
   - If rejected, the dispatcher must reassign the order

2. **Auto-dispatch**:
   - System automatically assigns orders to available drivers based on proximity and availability
   - Uses a proximity algorithm to find the nearest available driver
   - Considers driver status, current load, and location
   - Notification is sent to the selected driver
   - Driver can accept or reject the order
   - If rejected, the system automatically tries to find another driver

### Key Components in Current Implementation

1. **Database Structure**:
   - `fleetbase_orders` table contains `driver_assigned_uuid` field linking to a driver
   - Order status is tracked in the database and updated as orders progress
   - Driver availability status is maintained in the `fleetbase_drivers` table

2. **Code Flow**:
   - Order creation happens in the Order Controller
   - Assignment logic is handled by the OrderService class
   - Driver notifications use the WebSocket service for real-time updates
   - The Navigator app receives notifications and displays assigned orders to drivers

3. **API Endpoints**:
   - `POST /api/orders` - Creates new orders
   - `PUT /api/orders/{id}/assign` - Manually assigns a driver to an order
   - `PUT /api/orders/{id}/accept` - Driver accepts an assigned order
   - `PUT /api/orders/{id}/reject` - Driver rejects an assigned order

## Proposed Bidding System Overview

The new bidding system will add a third option for order assignment, where:

1. Order is created and enters a "bidding" state
2. Available drivers receive notifications about the order
3. Interested drivers submit bids with their proposed prices
4. Customer views submitted bids with driver details and ratings
5. Customer selects a preferred driver from the bids
6. Selected driver receives confirmation and proceeds with the order
7. Order status changes to "assigned"

## Technical Implementation

### Database Schema Changes

#### 1. New Table: `fleetbase_order_bids`

```sql
CREATE TABLE fleetbase_order_bids (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  uuid CHAR(36) UNIQUE KEY,
  public_id VARCHAR(255) UNIQUE KEY,
  company_uuid CHAR(36),
  order_uuid CHAR(36),
  driver_uuid CHAR(36),
  amount DECIMAL(10,2) NOT NULL,
  currency VARCHAR(3) DEFAULT 'USD',
  note TEXT,
  status ENUM('pending', 'accepted', 'rejected', 'expired') DEFAULT 'pending',
  expires_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deleted_at TIMESTAMP NULL,
  
  FOREIGN KEY (order_uuid) REFERENCES fleetbase_orders(uuid) ON DELETE CASCADE,
  FOREIGN KEY (driver_uuid) REFERENCES fleetbase_drivers(uuid) ON DELETE CASCADE,
  FOREIGN KEY (company_uuid) REFERENCES fleetbase_companies(uuid) ON DELETE CASCADE
);
```

#### 2. Updates to `fleetbase_orders` Table

```sql
ALTER TABLE fleetbase_orders
ADD COLUMN bidding_enabled BOOLEAN DEFAULT FALSE,
ADD COLUMN bidding_start_time TIMESTAMP NULL,
ADD COLUMN bidding_end_time TIMESTAMP NULL,
ADD COLUMN winning_bid_uuid CHAR(36) NULL,
ADD COLUMN base_price DECIMAL(10,2) NULL,
ADD COLUMN max_price DECIMAL(10,2) NULL,
ADD FOREIGN KEY (winning_bid_uuid) REFERENCES fleetbase_order_bids(uuid);
```

#### 3. Updates to `fleetbase_order_configs` Table

```sql
ALTER TABLE fleetbase_order_configs
ADD COLUMN enable_bidding BOOLEAN DEFAULT FALSE,
ADD COLUMN default_bidding_time_minutes INT DEFAULT 30,
ADD COLUMN minimum_bids_required INT DEFAULT 1,
ADD COLUMN allow_customer_select BOOLEAN DEFAULT TRUE;
```

### API Endpoints

#### New Endpoints

1. **Enable Bidding for an Order**
   ```
   PUT /api/orders/{id}/enable-bidding
   ```
   - Parameters: `bidding_end_time` (optional), `base_price`, `max_price`
   - Authorization: Company user with appropriate permissions

2. **List Available Orders for Bidding**
   ```
   GET /api/driver/bidding-orders
   ```
   - Parameters: `latitude`, `longitude`, `radius` (optional)
   - Authorization: Authenticated driver
   - Returns orders available for bidding within the specified radius

3. **Submit Bid**
   ```
   POST /api/driver/orders/{order_id}/bid
   ```
   - Parameters: `amount`, `note` (optional)
   - Authorization: Authenticated driver
   - Creates a new bid entry

4. **Withdraw Bid**
   ```
   DELETE /api/driver/orders/{order_id}/bid/{bid_id}
   ```
   - Authorization: Driver who submitted the bid
   - Only allowed if bid status is still "pending"

5. **List Bids for an Order**
   ```
   GET /api/orders/{order_id}/bids
   ```
   - Authorization: Order owner or company user
   - Returns all bids for the specified order

6. **Accept Bid**
   ```
   PUT /api/orders/{order_id}/bids/{bid_id}/accept
   ```
   - Authorization: Order owner or company user
   - Sets the bid as accepted and updates order status

#### Modified Endpoints

1. **Create Order**
   ```
   POST /api/orders
   ```
   - Add parameter: `bidding_enabled`, `base_price`, `max_price`, `bidding_time_minutes`

2. **Get Order Details**
   ```
   GET /api/orders/{id}
   ```
   - Include bidding information in the response
   - Include winning bid information if applicable

### Business Logic Implementation

#### 1. Order Service Modifications

Create a new `OrderBiddingService` class to handle bidding-related operations:

```php
<?php

namespace App\Services;

use App\Models\Order;
use App\Models\OrderBid;
use App\Models\Driver;
use App\Exceptions\BiddingException;

class OrderBiddingService
{
    /**
     * Enable bidding for an order
     * 
     * @param Order $order
     * @param array $options
     * @return Order
     */
    public function enableBidding(Order $order, array $options = [])
    {
        // Check if order is in a valid state for bidding
        if ($order->status !== 'created' && $order->status !== 'pending') {
            throw new BiddingException('Order is not in a valid state for bidding');
        }
        
        // Set bidding parameters
        $order->bidding_enabled = true;
        $order->bidding_start_time = now();
        
        // Set bidding end time (default or specified)
        $minutes = $options['bidding_time_minutes'] ?? $order->order_config->default_bidding_time_minutes ?? 30;
        $order->bidding_end_time = now()->addMinutes($minutes);
        
        // Set base and max prices if provided
        if (isset($options['base_price'])) {
            $order->base_price = $options['base_price'];
        }
        
        if (isset($options['max_price'])) {
            $order->max_price = $options['max_price'];
        }
        
        $order->status = 'bidding';
        $order->save();
        
        // Notify nearby drivers about the order
        $this->notifyDriversAboutBidding($order);
        
        // Schedule a job to close bidding at the end time
        CloseBiddingJob::dispatch($order)->delay($order->bidding_end_time);
        
        return $order;
    }
    
    /**
     * Submit a bid for an order
     * 
     * @param Order $order
     * @param Driver $driver
     * @param array $data
     * @return OrderBid
     */
    public function submitBid(Order $order, Driver $driver, array $data)
    {
        // Check if order is in bidding state
        if (!$order->bidding_enabled || $order->status !== 'bidding') {
            throw new BiddingException('Order is not available for bidding');
        }
        
        // Check if bidding time has expired
        if (now()->gt($order->bidding_end_time)) {
            throw new BiddingException('Bidding period has ended');
        }
        
        // Check if driver already has an active bid for this order
        $existingBid = OrderBid::where('order_uuid', $order->uuid)
            ->where('driver_uuid', $driver->uuid)
            ->where('status', 'pending')
            ->first();
            
        if ($existingBid) {
            throw new BiddingException('You already have an active bid for this order');
        }
        
        // Validate bid amount
        $amount = $data['amount'];
        if ($order->max_price && $amount > $order->max_price) {
            throw new BiddingException('Bid amount exceeds the maximum allowed');
        }
        
        if ($order->base_price && $amount < $order->base_price) {
            throw new BiddingException('Bid amount is below the minimum required');
        }
        
        // Create the bid
        $bid = new OrderBid();
        $bid->order_uuid = $order->uuid;
        $bid->driver_uuid = $driver->uuid;
        $bid->company_uuid = $order->company_uuid;
        $bid->amount = $amount;
        $bid->currency = $order->currency ?? 'USD';
        $bid->note = $data['note'] ?? null;
        $bid->expires_at = $order->bidding_end_time;
        $bid->status = 'pending';
        $bid->save();
        
        // Notify customer about new bid
        event(new NewBidSubmitted($order, $bid));
        
        return $bid;
    }
    
    /**
     * Accept a bid for an order
     * 
     * @param Order $order
     * @param OrderBid $bid
     * @return Order
     */
    public function acceptBid(Order $order, OrderBid $bid)
    {
        // Validate bid belongs to this order
        if ($bid->order_uuid !== $order->uuid) {
            throw new BiddingException('Bid does not belong to this order');
        }
        
        // Check if bid is still pending
        if ($bid->status !== 'pending') {
            throw new BiddingException('This bid is no longer available');
        }
        
        // Begin transaction
        DB::beginTransaction();
        
        try {
            // Update bid status
            $bid->status = 'accepted';
            $bid->save();
            
            // Update all other bids to rejected
            OrderBid::where('order_uuid', $order->uuid)
                ->where('uuid', '!=', $bid->uuid)
                ->update(['status' => 'rejected']);
            
            // Update order
            $order->winning_bid_uuid = $bid->uuid;
            $order->driver_assigned_uuid = $bid->driver_uuid;
            $order->status = 'assigned';
            $order->dispatched = true;
            $order->dispatched_at = now();
            $order->save();
            
            DB::commit();
            
            // Notify the winning driver
            event(new BidAccepted($order, $bid));
            
            // Notify other bidders
            event(new BidRejected($order, $bid));
            
            return $order;
        } catch (\Exception $e) {
            DB::rollBack();
            throw $e;
        }
    }
    
    /**
     * Close bidding for an order
     * 
     * @param Order $order
     * @return Order
     */
    public function closeBidding(Order $order)
    {
        // Check if bidding is still active
        if (!$order->bidding_enabled || $order->status !== 'bidding') {
            return $order;
        }
        
        // If auto-assignment is enabled and there are bids, select the lowest bid
        if (!$order->order_config->allow_customer_select) {
            $lowestBid = OrderBid::where('order_uuid', $order->uuid)
                ->where('status', 'pending')
                ->orderBy('amount', 'asc')
                ->first();
                
            if ($lowestBid) {
                return $this->acceptBid($order, $lowestBid);
            }
        }
        
        // If minimum bids not reached or no selection made, revert to normal dispatch
        $pendingBidsCount = OrderBid::where('order_uuid', $order->uuid)
            ->where('status', 'pending')
            ->count();
            
        if ($pendingBidsCount < ($order->order_config->minimum_bids_required ?? 1)) {
            // Reset bidding and go to normal dispatch
            $order->bidding_enabled = false;
            $order->status = 'pending';
            $order->save();
            
            // If auto-dispatch is enabled, dispatch the order
            if ($order->order_config->auto_dispatch) {
                app(OrderService::class)->autoDispatchOrder($order);
            }
        }
        
        // Mark expired bids
        OrderBid::where('order_uuid', $order->uuid)
            ->where('status', 'pending')
            ->update(['status' => 'expired']);
            
        return $order;
    }
    
    /**
     * Notify nearby drivers about a new order available for bidding
     * 
     * @param Order $order
     * @return void
     */
    protected function notifyDriversAboutBidding(Order $order)
    {
        // Implementation for notifying nearby drivers
        // This would use location-based querying to find drivers within a radius
        
        // Example implementation
        $pickup = $order->pickup_location;
        $radius = $order->order_config->driver_search_radius ?? 10; // in km
        
        $nearbyDrivers = Driver::active()
            ->withinRadius($pickup->latitude, $pickup->longitude, $radius)
            ->get();
            
        foreach ($nearbyDrivers as $driver) {
            event(new OrderAvailableForBidding($order, $driver));
        }
    }
}
```

#### 2. Scheduled Jobs and Events

Create the following jobs and events:

```php
// CloseBiddingJob.php
<?php

namespace App\Jobs;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;
use App\Models\Order;
use App\Services\OrderBiddingService;

class CloseBiddingJob implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    protected $order;
    
    public function __construct(Order $order)
    {
        $this->order = $order;
    }
    
    public function handle()
    {
        app(OrderBiddingService::class)->closeBidding($this->order);
    }
}
```

```php
// Events and Listeners
// OrderAvailableForBidding.php - Sent to drivers when an order is available
// NewBidSubmitted.php - Sent to customer when a new bid is placed
// BidAccepted.php - Sent to winning driver
// BidRejected.php - Sent to other bidders
```

### Frontend Implementation

#### 1. Dispatcher Console Changes

1. Add a new "Enable Bidding" button to the order creation form
2. Create a bidding configuration panel with settings for:
   - Base price
   - Max price
   - Bidding duration
3. Create a bid monitoring interface showing:
   - All current bids for an order
   - Driver information (rating, distance)
   - Bid amounts
   - Ability to manually accept a bid

#### 2. Navigator App (Driver App) Changes

1. Add a new "Orders Available for Bidding" section to the home screen
2. Create a bidding interface allowing drivers to:
   - View order details (pickup, dropoff, package info)
   - See the base price and maximum price (if set)
   - Submit a bid with optional notes
   - View their active bids and statuses
3. Add notifications for:
   - New orders available for bidding
   - Bid accepted
   - Bid rejected/expired

#### 3. Storefront App (Customer App) Changes

1. Add a "Driver Bidding" option during order creation
2. Create a bid review interface showing:
   - All bids received
   - Driver details (photo, name, rating)
   - Estimated arrival time
   - Bid amount
   - Any notes from the driver
3. Add a "Select Driver" button to accept a bid
4. Add notifications for:
   - New bids received
   - Bidding time expiring soon

## User Flows

### Customer Flow

1. Customer creates a new order
2. Customer enables bidding option (or it's enabled by default in config)
3. Customer sets maximum price they're willing to pay (optional)
4. Order enters "bidding" state for the configured time period
5. Customer receives notifications as bids come in
6. Customer reviews driver profiles, ratings, and bid amounts
7. Customer selects a driver from the available bids
8. Selected driver is notified and order proceeds as normal

### Driver Flow

1. Driver receives notification about an order available for bidding
2. Driver reviews order details (pickup, dropoff, items)
3. Driver decides to bid on the order
4. Driver enters bid amount and optional message to customer
5. Driver waits for customer selection or bidding period to end
6. If selected, driver receives notification and proceeds with the order
7. If not selected, driver receives notification that another driver was chosen

### Admin/Dispatcher Flow

1. Dispatcher creates an order or modifies existing order
2. Dispatcher enables bidding for the order
3. Dispatcher configures bidding parameters
4. Dispatcher monitors incoming bids
5. Dispatcher can manually select a winning bid if needed
6. Dispatcher can override the bidding process and assign a driver directly
7. Dispatcher can view bidding statistics and history

## Testing Strategy

### Unit Tests

1. Test bid submission validation logic
2. Test bid acceptance logic
3. Test bidding expiration handling
4. Test driver notification radius calculations

### Integration Tests

1. Test bidding flow from order creation to assignment
2. Test bidding timeout and fallback to auto-dispatch
3. Test WebSocket notifications for all parties

### End-to-End Tests

1. Test complete bidding flow from customer app to driver app
2. Test bidding UI in all applications
3. Test edge cases like expired bids, withdrawn bids

## Rollout Plan

### Phase 1: Development and Internal Testing

1. Implement database changes
2. Implement core bidding service
3. Create API endpoints
4. Update admin console UI
5. Conduct internal testing

### Phase 2: Limited Beta

1. Select a small group of customers and drivers for beta testing
2. Enable bidding feature for selected users only
3. Collect feedback and make necessary adjustments

### Phase 3: General Availability

1. Roll out to all users
2. Monitor system performance
3. Provide documentation and training materials

## Monitoring and Maintenance

### Key Metrics to Monitor

1. Bid completion rate (% of orders with bidding enabled that receive at least one bid)
2. Average bids per order
3. Average price difference between base price and winning bid
4. Customer satisfaction with selected drivers
5. Driver earnings with bidding vs. fixed-price orders

### Maintenance Considerations

1. Regular review of bidding algorithms and parameters
2. Periodic updates to bidding UI based on user feedback
3. Performance optimization for real-time bidding notifications
4. Fraud detection for unusual bidding patterns

---

This implementation wiki provides a comprehensive guide for adding a driver bidding system to Fleetbase. The approach preserves the existing order assignment methods while adding a new bidding option. By carefully integrating with the current architecture, this feature enhances the platform's capabilities without disrupting existing workflows.