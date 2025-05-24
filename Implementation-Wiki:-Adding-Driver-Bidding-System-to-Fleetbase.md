# Comprehensive Implementation Wiki: Adding Driver Bidding System to Fleetbase

## Table of Contents

1. [Introduction](#introduction)
2. [Technology Stack Overview](#technology-stack-overview)
3. [Current Order Assignment System](#current-order-assignment-system)
4. [Proposed Bidding System Architecture](#proposed-bidding-system-architecture)
5. [Backend Implementation](#backend-implementation)
   - [Database Schema Changes](#database-schema-changes)
   - [API Endpoints](#api-endpoints)
   - [Business Logic Implementation](#business-logic-implementation)
6. [Console Frontend Implementation (Ember.js)](#console-frontend-implementation-emberjs)
7. [Storefront Implementation (React Native)](#storefront-implementation-react-native)
8. [Navigator App Implementation (React Native)](#navigator-app-implementation-react-native)
9. [WebSocket & Real-time Communication](#websocket--real-time-communication)
10. [Testing Strategy](#testing-strategy)
11. [Rollout Plan](#rollout-plan)
12. [Monitoring and Maintenance](#monitoring-and-maintenance)

## Introduction

This document provides a comprehensive implementation plan for adding a driver bidding system to the Fleetbase logistics platform. The feature will allow drivers to bid on orders, and customers to select preferred drivers based on price, ratings, and other factors.

## Technology Stack Overview

Fleetbase uses a multi-tier architecture with different technologies for each component:

1. **Backend**:
   - PHP Laravel framework
   - MySQL database
   - Redis for caching and real-time events

2. **Admin Console**:
   - Ember.js web application
   - Ember Data for state management
   - Tailwind CSS for styling

3. **Storefront App**:
   - React Native mobile application
   - TypeScript
   - Available on iOS and Android platforms

4. **Navigator App**:
   - React Native mobile application
   - TypeScript
   - Real-time location tracking and order management for drivers

5. **Real-time Communication**:
   - WebSockets for real-time notifications
   - Laravel Echo for broadcasting events

## Current Order Assignment System

### Existing Order Assignment Flow

Currently, Fleetbase supports two methods for order assignment:

1. **Manual Assignment**:
   - Admin/dispatcher assigns a driver through the Ember.js console
   - Order status updates to "assigned" in the database
   - WebSocket notification sent to driver's Navigator app
   - Driver accepts/rejects through the Navigator app

2. **Auto-dispatch**:
   - System finds nearest available driver based on proximity algorithm
   - Order status updates to "assigned" with driver_assigned_uuid field populated
   - WebSocket notification sent to driver's Navigator app
   - Driver accepts/rejects through the Navigator app

### Current Implementation Details

#### Backend (Laravel)

```php
// OrderController.php
public function assignDriver(Request $request, $id)
{
    $order = Order::findOrFail($id);
    $driver = Driver::findOrFail($request->input('driver_id'));
    
    // Assign driver to order
    $order->driver_assigned_uuid = $driver->uuid;
    $order->status = 'assigned';
    $order->dispatched = true;
    $order->dispatched_at = now();
    $order->save();
    
    // Notify driver
    event(new OrderAssigned($order, $driver));
    
    return response()->json(['status' => 'success', 'order' => $order]);
}
```

#### Ember.js Console

```javascript
// order-service.js
async assignDriverToOrder(orderId, driverId) {
  return this.fetch.put(`orders/${orderId}/assign`, {
    driver_id: driverId
  });
}
```

```handlebars
{{!-- order-assignment-panel.hbs --}}
<div class="driver-assignment-panel">
  {{#each this.availableDrivers as |driver|}}
    <div class="driver-item">
      <span>{{driver.name}}</span>
      <button {{on "click" (fn this.assignDriver driver.id)}}>Assign</button>
    </div>
  {{/each}}
</div>
```

#### Navigator App (React Native)

```typescript
// OrderScreen.tsx
const acceptOrder = async () => {
  try {
    setLoading(true);
    const response = await api.put(`/driver/orders/${order.id}/accept`);
    navigation.navigate('ActiveOrders');
  } catch (error) {
    Alert.alert('Error', 'Failed to accept order');
  } finally {
    setLoading(false);
  }
};
```

## Proposed Bidding System Architecture

We'll add a new bidding flow while preserving the existing assignment methods:

1. Order is created and optionally enters "bidding" state
2. Available drivers receive notifications about the order
3. Drivers submit bids through Navigator app
4. Customer views bids in Storefront app
5. Customer selects preferred driver
6. Selected driver receives confirmation
7. Order proceeds through normal fulfillment flow

## Backend Implementation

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

#### 1. Laravel Routes

```php
// routes/api.php
Route::middleware(['auth:api'])->group(function () {
    // Order bidding routes
    Route::put('orders/{id}/enable-bidding', 'OrderBiddingController@enableBidding');
    Route::get('orders/{order}/bids', 'OrderBiddingController@getBids');
    Route::put('orders/{order}/bids/{bid}/accept', 'OrderBiddingController@acceptBid');
    
    // Driver bidding routes
    Route::get('driver/bidding-orders', 'Driver\OrderBiddingController@getAvailableOrders');
    Route::post('driver/orders/{order}/bid', 'Driver\OrderBiddingController@submitBid');
    Route::delete('driver/orders/{order}/bid/{bid}', 'Driver\OrderBiddingController@withdrawBid');
    
    // Customer bidding routes
    Route::get('customer/orders/{order}/bids', 'Customer\OrderBiddingController@getBids');
    Route::put('customer/orders/{order}/bids/{bid}/select', 'Customer\OrderBiddingController@selectBid');
});
```

#### 2. Controller Implementation

```php
<?php

namespace App\Http\Controllers;

use App\Models\Order;
use App\Models\OrderBid;
use App\Services\OrderBiddingService;
use Illuminate\Http\Request;

class OrderBiddingController extends Controller
{
    protected $biddingService;
    
    public function __construct(OrderBiddingService $biddingService)
    {
        $this->biddingService = $biddingService;
    }
    
    /**
     * Enable bidding for an order
     */
    public function enableBidding(Request $request, $id)
    {
        $order = Order::findOrFail($id);
        
        $this->authorize('update', $order);
        
        $validated = $request->validate([
            'base_price' => 'nullable|numeric|min:0',
            'max_price' => 'nullable|numeric|min:0|gt:base_price',
            'bidding_time_minutes' => 'nullable|integer|min:5|max:1440',
        ]);
        
        $order = $this->biddingService->enableBidding($order, $validated);
        
        return response()->json([
            'status' => 'success',
            'message' => 'Bidding enabled for order',
            'order' => $order
        ]);
    }
    
    /**
     * Get all bids for an order
     */
    public function getBids(Request $request, Order $order)
    {
        $this->authorize('view', $order);
        
        $bids = OrderBid::with('driver')
            ->where('order_uuid', $order->uuid)
            ->orderBy('amount', 'asc')
            ->get();
            
        return response()->json([
            'status' => 'success',
            'bids' => $bids
        ]);
    }
    
    /**
     * Accept a bid for an order
     */
    public function acceptBid(Request $request, Order $order, OrderBid $bid)
    {
        $this->authorize('update', $order);
        
        $updatedOrder = $this->biddingService->acceptBid($order, $bid);
        
        return response()->json([
            'status' => 'success',
            'message' => 'Bid accepted',
            'order' => $updatedOrder
        ]);
    }
}
```

#### 3. Driver Controller

```php
<?php

namespace App\Http\Controllers\Driver;

use App\Http\Controllers\Controller;
use App\Models\Order;
use App\Models\OrderBid;
use App\Services\OrderBiddingService;
use Illuminate\Http\Request;

class OrderBiddingController extends Controller
{
    protected $biddingService;
    
    public function __construct(OrderBiddingService $biddingService)
    {
        $this->biddingService = $biddingService;
    }
    
    /**
     * Get orders available for bidding
     */
    public function getAvailableOrders(Request $request)
    {
        $driver = $request->user()->driver;
        
        if (!$driver) {
            return response()->json([
                'status' => 'error',
                'message' => 'No driver profile found'
            ], 404);
        }
        
        $validated = $request->validate([
            'latitude' => 'nullable|numeric',
            'longitude' => 'nullable|numeric',
            'radius' => 'nullable|numeric|min:1|max:100'
        ]);
        
        $latitude = $validated['latitude'] ?? $driver->latitude;
        $longitude = $validated['longitude'] ?? $driver->longitude;
        $radius = $validated['radius'] ?? 25; // default 25km radius
        
        $orders = $this->biddingService->getOrdersAvailableForBidding($driver, $latitude, $longitude, $radius);
        
        return response()->json([
            'status' => 'success',
            'orders' => $orders
        ]);
    }
    
    /**
     * Submit a bid for an order
     */
    public function submitBid(Request $request, Order $order)
    {
        $driver = $request->user()->driver;
        
        if (!$driver) {
            return response()->json([
                'status' => 'error',
                'message' => 'No driver profile found'
            ], 404);
        }
        
        $validated = $request->validate([
            'amount' => 'required|numeric|min:0',
            'note' => 'nullable|string|max:1000'
        ]);
        
        try {
            $bid = $this->biddingService->submitBid($order, $driver, $validated);
            
            return response()->json([
                'status' => 'success',
                'message' => 'Bid submitted successfully',
                'bid' => $bid
            ]);
        } catch (\Exception $e) {
            return response()->json([
                'status' => 'error',
                'message' => $e->getMessage()
            ], 400);
        }
    }
    
    /**
     * Withdraw a bid
     */
    public function withdrawBid(Request $request, Order $order, OrderBid $bid)
    {
        $driver = $request->user()->driver;
        
        if (!$driver || $bid->driver_uuid !== $driver->uuid) {
            return response()->json([
                'status' => 'error',
                'message' => 'Unauthorized to withdraw this bid'
            ], 403);
        }
        
        try {
            $this->biddingService->withdrawBid($bid);
            
            return response()->json([
                'status' => 'success',
                'message' => 'Bid withdrawn successfully'
            ]);
        } catch (\Exception $e) {
            return response()->json([
                'status' => 'error',
                'message' => $e->getMessage()
            ], 400);
        }
    }
}
```

### Business Logic Implementation

#### Order Bidding Service

```php
<?php

namespace App\Services;

use App\Models\Order;
use App\Models\OrderBid;
use App\Models\Driver;
use App\Events\OrderAvailableForBidding;
use App\Events\BidSubmitted;
use App\Events\BidAccepted;
use App\Events\BiddingClosed;
use App\Exceptions\BiddingException;
use App\Jobs\CloseBiddingJob;
use Illuminate\Support\Facades\DB;
use Carbon\Carbon;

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
        $order->bidding_start_time = Carbon::now();
        
        // Set bidding end time (default or specified)
        $minutes = $options['bidding_time_minutes'] ?? $order->order_config->default_bidding_time_minutes ?? 30;
        $order->bidding_end_time = Carbon::now()->addMinutes($minutes);
        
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
     * Get orders available for bidding
     * 
     * @param Driver $driver
     * @param float $latitude
     * @param float $longitude
     * @param float $radius
     * @return Collection
     */
    public function getOrdersAvailableForBidding(Driver $driver, $latitude, $longitude, $radius = 25)
    {
        // Find orders with active bidding within radius
        $orders = Order::where('bidding_enabled', true)
            ->where('status', 'bidding')
            ->where('bidding_end_time', '>', Carbon::now())
            ->whereNotExists(function ($query) use ($driver) {
                $query->select(DB::raw(1))
                    ->from('fleetbase_order_bids')
                    ->whereRaw('fleetbase_order_bids.order_uuid = fleetbase_orders.uuid')
                    ->where('fleetbase_order_bids.driver_uuid', $driver->uuid)
                    ->whereNull('fleetbase_order_bids.deleted_at');
            })
            ->with(['pickup_location', 'dropoff_location'])
            ->get();
            
        // Filter by distance if coordinates are provided
        if ($latitude && $longitude) {
            $orders = $orders->filter(function ($order) use ($latitude, $longitude, $radius) {
                $pickup = $order->pickup_location;
                
                if (!$pickup) {
                    return false;
                }
                
                $distance = $this->calculateDistance(
                    $latitude, 
                    $longitude, 
                    $pickup->latitude, 
                    $pickup->longitude
                );
                
                return $distance <= $radius;
            });
        }
        
        return $orders->values();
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
        if (Carbon::now()->gt($order->bidding_end_time)) {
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
        $bid->uuid = (string) \Illuminate\Support\Str::uuid();
        $bid->public_id = $this->generatePublicId();
        $bid->order_uuid = $order->uuid;
        $bid->driver_uuid = $driver->uuid;
        $bid->company_uuid = $order->company_uuid;
        $bid->amount = $amount;
        $bid->currency = $order->currency ?? 'USD';
        $bid->note = $data['note'] ?? null;
        $bid->expires_at = $order->bidding_end_time;
        $bid->status = 'pending';
        $bid->save();
        
        // Load driver relationship
        $bid->load('driver');
        
        // Notify customer about new bid
        event(new BidSubmitted($order, $bid));
        
        return $bid;
    }
    
    /**
     * Withdraw a bid
     * 
     * @param OrderBid $bid
     * @return bool
     */
    public function withdrawBid(OrderBid $bid)
    {
        if ($bid->status !== 'pending') {
            throw new BiddingException('Cannot withdraw bid with status: ' . $bid->status);
        }
        
        $bid->delete();
        
        return true;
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
            $order->dispatched_at = Carbon::now();
            $order->save();
            
            DB::commit();
            
            // Load the driver relationship
            $bid->load('driver');
            
            // Notify the winning driver
            event(new BidAccepted($order, $bid));
            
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
            
        // Broadcast event
        event(new BiddingClosed($order));
            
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
        $pickup = $order->pickup_location;
        
        if (!$pickup) {
            return;
        }
        
        $radius = $order->order_config->driver_search_radius ?? 10; // in km
        
        $nearbyDrivers = Driver::active()
            ->whereRaw("ST_Distance_Sphere(
                point(longitude, latitude),
                point(?, ?)
            ) <= ? * 1000", [
                $pickup->longitude,
                $pickup->latitude,
                $radius
            ])
            ->get();
            
        foreach ($nearbyDrivers as $driver) {
            event(new OrderAvailableForBidding($order, $driver));
        }
    }
    
    /**
     * Calculate distance between two points
     * 
     * @param float $lat1
     * @param float $lon1
     * @param float $lat2
     * @param float $lon2
     * @return float Distance in kilometers
     */
    protected function calculateDistance($lat1, $lon1, $lat2, $lon2)
    {
        $earthRadius = 6371; // Radius of the earth in km
        
        $dLat = deg2rad($lat2 - $lat1);
        $dLon = deg2rad($lon2 - $lon1);
        
        $a = sin($dLat/2) * sin($dLat/2) +
            cos(deg2rad($lat1)) * cos(deg2rad($lat2)) * 
            sin($dLon/2) * sin($dLon/2);
            
        $c = 2 * atan2(sqrt($a), sqrt(1-$a));
        $distance = $earthRadius * $c; // Distance in km
        
        return $distance;
    }
    
    /**
     * Generate a public ID for the bid
     * 
     * @return string
     */
    protected function generatePublicId()
    {
        return 'bid_' . strtolower(\Illuminate\Support\Str::random(8));
    }
}
```

## Console Frontend Implementation (Ember.js)

The Fleetbase console uses Ember.js for its frontend. Here are the key components needed:

### 1. Models

```javascript
// app/models/order-bid.js
import Model, { attr, belongsTo } from '@ember-data/model';

export default class OrderBidModel extends Model {
    @attr('string') uuid;
    @attr('string') public_id;
    @attr('number') amount;
    @attr('string') currency;
    @attr('string') note;
    @attr('string') status;
    @attr('date') expires_at;
    @attr('date') created_at;
    
    @belongsTo('order') order;
    @belongsTo('driver') driver;
}
```

### 2. Services

```javascript
// app/services/bidding.js
import Service from '@ember/service';
import { inject as service } from '@ember/service';
import { tracked } from '@glimmer/tracking';

export default class BiddingService extends Service {
    @service fetch;
    @service store;
    
    async enableBidding(orderId, options = {}) {
        return this.fetch.put(`orders/${orderId}/enable-bidding`, options);
    }
    
    async getBidsForOrder(orderId) {
        return this.fetch.get(`orders/${orderId}/bids`);
    }
    
    async acceptBid(orderId, bidId) {
        return this.fetch.put(`orders/${orderId}/bids/${bidId}/accept`);
    }
}
```

### 3. Components

```javascript
// app/components/order/bidding-panel.js
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { action } from '@ember/object';
import { inject as service } from '@ember/service';

export default class OrderBiddingPanelComponent extends Component {
    @service bidding;
    @service notifications;
    @service socket;
    
    @tracked bids = [];
    @tracked isLoading = false;
    @tracked isBiddingEnabled = false;
    
    constructor() {
        super(...arguments);
        
        if (this.args.order) {
            this.isBiddingEnabled = this.args.order.bidding_enabled;
            this.loadBids();
            
            // Listen for new bids
            this.socket.on(`order.${this.args.order.id}.new-bid`, () => this.loadBids());
        }
    }
    
    @action
    async loadBids() {
        if (!this.args.order) return;
        
        this.isLoading = true;
        
        try {
            const response = await this.bidding.getBidsForOrder(this.args.order.id);
            this.bids = response.bids;
        } catch (error) {
            this.notifications.error('Failed to load bids');
            console.error(error);
        } finally {
            this.isLoading = false;
        }
    }
    
    @action
    async enableBidding() {
        if (!this.args.order) return;
        
        this.isLoading = true;
        
        try {
            const response = await this.bidding.enableBidding(this.args.order.id, {
                base_price: this.args.basePrice,
                max_price: this.args.maxPrice,
                bidding_time_minutes: this.args.biddingTime || 30
            });
            
            this.notifications.success('Bidding enabled for this order');
            this.isBiddingEnabled = true;
            
            if (this.args.onBiddingEnabled) {
                this.args.onBiddingEnabled(response.order);
            }
        } catch (error) {
            this.notifications.error('Failed to enable bidding');
            console.error(error);
        } finally {
            this.isLoading = false;
        }
    }
    
    @action
    async acceptBid(bid) {
        if (!this.args.order) return;
        
        this.isLoading = true;
        
        try {
            const response = await this.bidding.acceptBid(this.args.order.id, bid.id);
            
            this.notifications.success('Bid accepted');
            
            if (this.args.onBidAccepted) {
                this.args.onBidAccepted(response.order);
            }
        } catch (error) {
            this.notifications.error('Failed to accept bid');
            console.error(error);
        } finally {
            this.isLoading = false;
        }
    }
}
```

### 4. Templates

```handlebars
{{!-- app/components/order/bidding-panel.hbs --}}
<div class="bidding-panel">
  {{#if this.isBiddingEnabled}}
    <div class="panel-header">
      <h3>Driver Bids</h3>
      <div class="bidding-timer">
        Ends: {{format-datetime @order.bidding_end_time}}
      </div>
    </div>
    
    {{#if this.isLoading}}
      <LoadingSpinner />
    {{else if this.bids.length}}
      <table class="bids-table">
        <thead>
          <tr>
            <th>Driver</th>
            <th>Rating</th>
            <th>Bid Amount</th>
            <th>Time</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          {{#each this.bids as |bid|}}
            <tr>
              <td>
                <div class="driver-info">
                  <img src="{{bid.driver.avatar_url}}" alt="{{bid.driver.name}}" class="driver-avatar">
                  <span>{{bid.driver.name}}</span>
                </div>
              </td>
              <td>
                <StarRating @rating={{bid.driver.rating}} />
              </td>
              <td>{{format-currency bid.amount bid.currency}}</td>
              <td>{{format-datetime bid.created_at}}</td>
              <td>
                <button 
                  class="accept-btn" 
                  {{on "click" (fn this.acceptBid bid)}} 
                  disabled={{this.isLoading}}
                >
                  Accept
                </button>
              </td>
            </tr>
          {{/each}}
        </tbody>
      </table>
    {{else}}
      <div class="empty-state">
        <p>No bids received yet.</p>
      </div>
    {{/if}}
  {{else}}
    <div class="enable-bidding">
      <h3>Enable Bidding</h3>
      <div class="bidding-options">
        <label>
          Base Price:
          <Input @type="number" @value={{@basePrice}} />
        </label>
        <label>
          Max Price:
          <Input @type="number" @value={{@maxPrice}} />
        </label>
        <label>
          Bidding Time (minutes):
          <Input @type="number" @value={{@biddingTime}} />
        </label>
      </div>
      <button 
        class="enable-btn" 
        {{on "click" this.enableBidding}} 
        disabled={{this.isLoading}}
      >
        Enable Driver Bidding
      </button>
    </div>
  {{/if}}
</div>
```

### 5. Order Creation/Edit Form

```handlebars
{{!-- app/components/forms/order-form.hbs (partial) --}}
<div class="bidding-section">
  <div class="form-group">
    <label>
      <Input @type="checkbox" @checked={{this.enableBidding}} />
      Enable driver bidding
    </label>
  </div>
  
  {{#if this.enableBidding}}
    <div class="bidding-options">
      <div class="form-group">
        <label>Base Price (minimum bid)</label>
        <Input @type="number" @value={{this.basePrice}} class="form-control" />
      </div>
      
      <div class="form-group">
        <label>Maximum Price</label>
        <Input @type="number" @value={{this.maxPrice}} class="form-control" />
      </div>
      
      <div class="form-group">
        <label>Bidding Duration</label>
        <select {{on "change" this.setBiddingTime}} class="form-control">
          <option value="15">15 minutes</option>
          <option value="30" selected>30 minutes</option>
          <option value="60">1 hour</option>
          <option value="120">2 hours</option>
        </select>
      </div>
    </div>
  {{/if}}
</div>
```

```javascript
// app/components/forms/order-form.js (partial)
@tracked enableBidding = false;
@tracked basePrice = null;
@tracked maxPrice = null;
@tracked biddingTime = 30;

@action
setBiddingTime(event) {
    this.biddingTime = parseInt(event.target.value, 10);
}

// In the submit handler:
async submitForm(event) {
    // ...existing code
    
    // Add bidding information if enabled
    if (this.enableBidding) {
        orderData.bidding_enabled = true;
        orderData.base_price = this.basePrice;
        orderData.max_price = this.maxPrice;
        orderData.bidding_time_minutes = this.biddingTime;
    }
    
    // ...rest of submit handler
}
```

## Storefront Implementation (React Native)

The Storefront app is built with React Native for customers to place orders and track them.

### 1. API Client

```typescript
// src/services/api.ts (Add these methods)
export const getOrderBids = async (orderId: string): Promise<any> => {
  try {
    const response = await axios.get(`/customer/orders/${orderId}/bids`, {
      headers: getAuthHeaders(),
    });
    return response.data;
  } catch (error) {
    throw handleApiError(error);
  }
};

export const selectBid = async (orderId: string, bidId: string): Promise<any> => {
  try {
    const response = await axios.put(`/customer/orders/${orderId}/bids/${bidId}/select`, {}, {
      headers: getAuthHeaders(),
    });
    return response.data;
  } catch (error) {
    throw handleApiError(error);
  }
};
```

### 2. Order Creation Screen Updates

```typescript
// src/screens/CreateOrderScreen.tsx (partial)
import React, { useState } from 'react';
import { View, Text, Switch, TextInput, StyleSheet } from 'react-native';
import { Picker } from '@react-native-picker/picker';
import { Button } from '../components/Button';

// ...existing imports and code

const CreateOrderScreen = ({ navigation }) => {
  // ...existing state variables
  const [enableBidding, setEnableBidding] = useState(false);
  const [basePrice, setBasePrice] = useState('');
  const [maxPrice, setMaxPrice] = useState('');
  const [biddingTime, setBiddingTime] = useState(30);
  
  const handleSubmit = async () => {
    try {
      setIsLoading(true);
      
      // Create the order data object
      const orderData = {
        // ...existing order fields
      };
      
      // Add bidding information if enabled
      if (enableBidding) {
        orderData.bidding_enabled = true;
        orderData.base_price = parseFloat(basePrice);
        orderData.max_price = parseFloat(maxPrice);
        orderData.bidding_time_minutes = biddingTime;
      }
      
      // Submit the order
      const response = await createOrder(orderData);
      
      // Navigate to the appropriate screen based on bidding status
      if (response.order.bidding_enabled) {
        navigation.navigate('BiddingOrderDetails', { order: response.order });
      } else {
        navigation.navigate('OrderSuccess', { orderId: response.order.id });
      }
    } catch (error) {
      Alert.alert('Error', error.message);
    } finally {
      setIsLoading(false);
    }
  };
  
  return (
    <ScrollView style={styles.container}>
      {/* Existing form fields */}
      
      <View style={styles.biddingSection}>
        <View style={styles.biddingToggle}>
          <Text style={styles.label}>Get price offers from drivers</Text>
          <Switch 
            value={enableBidding}
            onValueChange={setEnableBidding}
          />
        </View>
        
        {enableBidding && (
          <View style={styles.biddingOptions}>
            <View style={styles.formGroup}>
              <Text style={styles.label}>Base Price (minimum)</Text>
              <TextInput
                style={styles.input}
                value={basePrice}
                onChangeText={setBasePrice}
                keyboardType="numeric"
                placeholder="Enter minimum price"
              />
            </View>
            
            <View style={styles.formGroup}>
              <Text style={styles.label}>Maximum Price</Text>
              <TextInput
                style={styles.input}
                value={maxPrice}
                onChangeText={setMaxPrice}
                keyboardType="numeric"
                placeholder="Enter maximum price"
              />
            </View>
            
            <View style={styles.formGroup}>
              <Text style={styles.label}>Bidding Time</Text>
              <Picker
                selectedValue={biddingTime}
                onValueChange={(value) => setBiddingTime(value)}
              >
                <Picker.Item label="15 minutes" value={15} />
                <Picker.Item label="30 minutes" value={30} />
                <Picker.Item label="1 hour" value={60} />
                <Picker.Item label="2 hours" value={120} />
              </Picker>
            </View>
          </View>
        )}
      </View>
      
      <Button
        title="Create Order"
        onPress={handleSubmit}
        loading={isLoading}
      />
    </ScrollView>
  );
};

const styles = StyleSheet.create({
  // ... existing styles
  biddingSection: {
    marginVertical: 16,
    padding: 16,
    backgroundColor: '#f9f9f9',
    borderRadius: 8,
  },
  biddingToggle: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  biddingOptions: {
    marginTop: 16,
  },
  // ... other styles
});

export default CreateOrderScreen;
```

### 3. Bidding Order Details Screen

```typescript
// src/screens/BiddingOrderDetailsScreen.tsx
import React, { useState, useEffect } from 'react';
import { View, Text, FlatList, Image, StyleSheet, Alert, RefreshControl } from 'react-native';
import { getOrderBids, selectBid } from '../services/api';
import { Button } from '../components/Button';
import { formatCurrency, formatDistanceToNow } from '../utils/formatters';
import StarRating from '../components/StarRating';

const BiddingOrderDetailsScreen = ({ route, navigation }) => {
  const { order } = route.params;
  const [bids, setBids] = useState([]);
  const [isLoading, setIsLoading] = useState(false);
  const [refreshing, setRefreshing] = useState(false);
  
  useEffect(() => {
    loadBids();
    
    // Set up polling for new bids
    const interval = setInterval(loadBids, 15000); // Poll every 15 seconds
    
    return () => clearInterval(interval);
  }, []);
  
  const loadBids = async () => {
    try {
      const response = await getOrderBids(order.id);
      setBids(response.bids);
    } catch (error) {
      console.error('Failed to load bids', error);
    }
  };
  
  const onRefresh = async () => {
    setRefreshing(true);
    await loadBids();
    setRefreshing(false);
  };
  
  const handleSelectBid = async (bid) => {
    try {
      setIsLoading(true);
      
      await selectBid(order.id, bid.id);
      
      Alert.alert(
        'Bid Accepted',
        `You have selected ${bid.driver.name} as your driver.`,
        [
          { text: 'OK', onPress: () => navigation.navigate('OrderTracking', { orderId: order.id }) }
        ]
      );
    } catch (error) {
      Alert.alert('Error', error.message);
    } finally {
      setIsLoading(false);
    }
  };
  
  const renderBidItem = ({ item }) => (
    <View style={styles.bidItem}>
      <View style={styles.bidHeader}>
        <View style={styles.driverInfo}>
          <Image 
            source={{ uri: item.driver.avatar_url || 'https://via.placeholder.com/50' }} 
            style={styles.driverAvatar} 
          />
          <View>
            <Text style={styles.driverName}>{item.driver.name}</Text>
            <StarRating rating={item.driver.rating} size={16} />
          </View>
        </View>
        <View style={styles.bidAmount}>
          <Text style={styles.bidPrice}>{formatCurrency(item.amount, item.currency)}</Text>
          <Text style={styles.bidTime}>{formatDistanceToNow(item.created_at)}</Text>
        </View>
      </View>
      
      {item.note && (
        <View style={styles.bidNote}>
          <Text>{item.note}</Text>
        </View>
      )}
      
      <View style={styles.bidActions}>
        <Button 
          title="Select Driver" 
          onPress={() => handleSelectBid(item)}
          loading={isLoading}
          style={styles.selectButton}
        />
      </View>
    </View>
  );
  
  const renderEmptyState = () => (
    <View style={styles.emptyState}>
      <Text style={styles.emptyTitle}>Waiting for Driver Bids</Text>
      <Text style={styles.emptyText}>
        Drivers are being notified about your order.
        Bids should start coming in shortly.
      </Text>
    </View>
  );
  
  return (
    <View style={styles.container}>
      <View style={styles.header}>
        <Text style={styles.headerTitle}>Order #{order.public_id}</Text>
        <Text style={styles.headerSubtitle}>
          Bidding ends in: {formatDistanceToNow(order.bidding_end_time)}
        </Text>
      </View>
      
      <View style={styles.orderDetails}>
        <View style={styles.orderItem}>
          <Text style={styles.orderLabel}>Pickup:</Text>
          <Text style={styles.orderValue}>{order.pickup_location.address}</Text>
        </View>
        <View style={styles.orderItem}>
          <Text style={styles.orderLabel}>Dropoff:</Text>
          <Text style={styles.orderValue}>{order.dropoff_location.address}</Text>
        </View>
      </View>
      
      <View style={styles.bidsContainer}>
        <Text style={styles.sectionTitle}>Driver Bids</Text>
        <FlatList
          data={bids}
          renderItem={renderBidItem}
          keyExtractor={(item) => item.id}
          ListEmptyComponent={renderEmptyState}
          refreshControl={
            <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
          }
          contentContainerStyle={bids.length === 0 ? styles.emptyListContent : null}
        />
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
  header: {
    padding: 16,
    backgroundColor: '#f5f5f5',
  },
  headerTitle: {
    fontSize: 18,
    fontWeight: 'bold',
  },
  headerSubtitle: {
    fontSize: 14,
    color: '#666',
    marginTop: 4,
  },
  orderDetails: {
    padding: 16,
    borderBottomWidth: 1,
    borderBottomColor: '#eee',
  },
  orderItem: {
    marginBottom: 8,
  },
  orderLabel: {
    fontWeight: 'bold',
    fontSize: 14,
  },
  orderValue: {
    fontSize: 14,
    color: '#333',
  },
  bidsContainer: {
    flex: 1,
    padding: 16,
  },
  sectionTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 16,
  },
  bidItem: {
    marginBottom: 16,
    padding: 16,
    borderRadius: 8,
    backgroundColor: '#f9f9f9',
    borderWidth: 1,
    borderColor: '#eee',
  },
  bidHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  driverInfo: {
    flexDirection: 'row',
    alignItems: 'center',
  },
  driverAvatar: {
    width: 40,
    height: 40,
    borderRadius: 20,
    marginRight: 12,
  },
  driverName: {
    fontWeight: 'bold',
    fontSize: 16,
    marginBottom: 4,
  },
  bidAmount: {
    alignItems: 'flex-end',
  },
  bidPrice: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#4CAF50',
  },
  bidTime: {
    fontSize: 12,
    color: '#999',
    marginTop: 2,
  },
  bidNote: {
    marginTop: 12,
    padding: 12,
    backgroundColor: '#fff',
    borderRadius: 6,
    borderWidth: 1,
    borderColor: '#eee',
  },
  bidActions: {
    marginTop: 16,
    alignItems: 'flex-end',
  },
  selectButton: {
    width: 150,
  },
  emptyState: {
    alignItems: 'center',
    justifyContent: 'center',
    padding: 32,
  },
  emptyListContent: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
  emptyTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 8,
  },
  emptyText: {
    fontSize: 14,
    color: '#666',
    textAlign: 'center',
  },
});

export default BiddingOrderDetailsScreen;
```

## Navigator App Implementation (React Native)

The Navigator app is for drivers to view and bid on available orders.

### 1. API Client

```typescript
// src/services/api.ts (Add these methods)
export const getAvailableBiddingOrders = async (latitude?: number, longitude?: number, radius?: number): Promise<any> => {
  try {
    const params: any = {};
    if (latitude) params.latitude = latitude;
    if (longitude) params.longitude = longitude;
    if (radius) params.radius = radius;
    
    const response = await axios.get('/driver/bidding-orders', {
      params,
      headers: getAuthHeaders(),
    });
    return response.data;
  } catch (error) {
    throw handleApiError(error);
  }
};

export const submitBid = async (orderId: string, amount: number, note?: string): Promise<any> => {
  try {
    const response = await axios.post(`/driver/orders/${orderId}/bid`, {
      amount,
      note,
    }, {
      headers: getAuthHeaders(),
    });
    return response.data;
  } catch (error) {
    throw handleApiError(error);
  }
};

export const withdrawBid = async (orderId: string, bidId: string): Promise<any> => {
  try {
    const response = await axios.delete(`/driver/orders/${orderId}/bid/${bidId}`, {
      headers: getAuthHeaders(),
    });
    return response.data;
  } catch (error) {
    throw handleApiError(error);
  }
};
```

### 2. Available Bidding Orders Screen

```typescript
// src/screens/AvailableBiddingOrdersScreen.tsx
import React, { useState, useEffect } from 'react';
import { View, Text, FlatList, StyleSheet, Alert, RefreshControl } from 'react-native';
import { getAvailableBiddingOrders } from '../services/api';
import { useLocation } from '../hooks/useLocation';
import { Button } from '../components/Button';
import { formatCurrency, formatDistance, formatDistanceToNow } from '../utils/formatters';
import { Order } from '../types';

const AvailableBiddingOrdersScreen = ({ navigation }) => {
  const [orders, setOrders] = useState<Order[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [refreshing, setRefreshing] = useState(false);
  const { location } = useLocation();
  
  useEffect(() => {
    loadOrders();
    
    // Set up polling for new orders
    const interval = setInterval(loadOrders, 30000); // Poll every 30 seconds
    
    return () => clearInterval(interval);
  }, [location]);
  
  const loadOrders = async () => {
    if (!location) return;
    
    try {
      setIsLoading(true);
      const { orders: availableOrders } = await getAvailableBiddingOrders(
        location.latitude,
        location.longitude,
        25 // 25km radius
      );
      
      setOrders(availableOrders);
    } catch (error) {
      console.error('Failed to load orders', error);
    } finally {
      setIsLoading(false);
    }
  };
  
  const onRefresh = async () => {
    setRefreshing(true);
    await loadOrders();
    setRefreshing(false);
  };
  
  const handlePlaceBid = (order: Order) => {
    navigation.navigate('PlaceBid', { order });
  };
  
  const renderOrderItem = ({ item }) => {
    // Calculate distance between driver and pickup
    const distance = location ? 
      calculateDistance(
        location.latitude,
        location.longitude,
        item.pickup_location.latitude,
        item.pickup_location.longitude
      ) : null;
    
    return (
      <View style={styles.orderItem}>
        <View style={styles.orderHeader}>
          <Text style={styles.orderId}>Order #{item.public_id}</Text>
          <Text style={styles.orderTime}>
            Bidding ends: {formatDistanceToNow(item.bidding_end_time)}
          </Text>
        </View>
        
        <View style={styles.orderDetails}>
          <View style={styles.orderRow}>
            <Text style={styles.orderLabel}>Pickup:</Text>
            <View style={styles.orderLocationContainer}>
              <Text style={styles.orderLocation}>{item.pickup_location.address}</Text>
              {distance && <Text style={styles.orderDistance}>{formatDistance(distance)}</Text>}
            </View>
          </View>
          
          <View style={styles.orderRow}>
            <Text style={styles.orderLabel}>Dropoff:</Text>
            <Text style={styles.orderLocation}>{item.dropoff_location.address}</Text>
          </View>
          
          <View style={styles.orderRow}>
            <Text style={styles.orderLabel}>Price Range:</Text>
            <Text style={styles.orderPrice}>
              {item.base_price ? formatCurrency(item.base_price, item.currency) : 'No minimum'} 
              {item.max_price ? ` - ${formatCurrency(item.max_price, item.currency)}` : ''}
            </Text>
          </View>
        </View>
        
        <View style={styles.orderActions}>
          <Button
            title="Place Bid"
            onPress={() => handlePlaceBid(item)}
            style={styles.bidButton}
          />
        </View>
      </View>
    );
  };
  
  const renderEmptyState = () => (
    <View style={styles.emptyState}>
      <Text style={styles.emptyTitle}>No Orders Available</Text>
      <Text style={styles.emptyText}>
        There are currently no orders available for bidding in your area.
        Pull down to refresh or check back later.
      </Text>
    </View>
  );
  
  return (
    <View style={styles.container}>
      <FlatList
        data={orders}
        renderItem={renderOrderItem}
        keyExtractor={(item) => item.id}
        ListEmptyComponent={renderEmptyState}
        refreshControl={
          <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
        }
        contentContainerStyle={orders.length === 0 ? styles.emptyListContent : null}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
  orderItem: {
    marginHorizontal: 16,
    marginTop: 16,
    padding: 16,
    backgroundColor: '#f9f9f9',
    borderRadius: 8,
    borderWidth: 1,
    borderColor: '#eee',
  },
  orderHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginBottom: 12,
  },
  orderId: {
    fontSize: 16,
    fontWeight: 'bold',
  },
  orderTime: {
    fontSize: 12,
    color: '#666',
  },
  orderDetails: {
    marginBottom: 12,
  },
  orderRow: {
    flexDirection: 'row',
    marginBottom: 8,
  },
  orderLabel: {
    width: 70,
    fontWeight: 'bold',
    fontSize: 14,
  },
  orderLocationContainer: {
    flex: 1,
  },
  orderLocation: {
    fontSize: 14,
    flex: 1,
  },
  orderDistance: {
    fontSize: 12,
    color: '#666',
    marginTop: 2,
  },
  orderPrice: {
    fontSize: 14,
    fontWeight: 'bold',
    color: '#4CAF50',
  },
  orderActions: {
    alignItems: 'flex-end',
  },
  bidButton: {
    width: 120,
  },
  emptyState: {
    alignItems: 'center',
    justifyContent: 'center',
    padding: 32,
  },
  emptyListContent: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
  emptyTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 8,
  },
  emptyText: {
    fontSize: 14,
    color: '#666',
    textAlign: 'center',
  },
});

// Haversine formula to calculate distance between two coordinates
const calculateDistance = (lat1, lon1, lat2, lon2) => {
  const R = 6371; // Radius of the earth in km
  const dLat = deg2rad(lat2 - lat1);
  const dLon = deg2rad(lon2 - lon1);
  const a =
    Math.sin(dLat / 2) * Math.sin(dLat / 2) +
    Math.cos(deg2rad(lat1)) * Math.cos(deg2rad(lat2)) *
    Math.sin(dLon / 2) * Math.sin(dLon / 2);
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
  const d = R * c; // Distance in km
  return d;
};

const deg2rad = (deg) => {
  return deg * (Math.PI / 180);
};

export default AvailableBiddingOrdersScreen;
```

### 3. Place Bid Screen

```typescript
// src/screens/PlaceBidScreen.tsx
import React, { useState } from 'react';
import { View, Text, TextInput, StyleSheet, ScrollView, Alert } from 'react-native';
import { submitBid } from '../services/api';
import { Button } from '../components/Button';
import { formatCurrency } from '../utils/formatters';

const PlaceBidScreen = ({ route, navigation }) => {
  const { order } = route.params;
  const [amount, setAmount] = useState(order.base_price ? order.base_price.toString() : '');
  const [note, setNote] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  
  const handleSubmitBid = async () => {
    if (!amount || isNaN(parseFloat(amount))) {
      Alert.alert('Invalid Amount', 'Please enter a valid bid amount');
      return;
    }
    
    const bidAmount = parseFloat(amount);
    
    // Validate bid amount
    if (order.base_price && bidAmount < order.base_price) {
      Alert.alert('Invalid Bid', `Bid amount must be at least ${formatCurrency(order.base_price, order.currency)}`);
      return;
    }
    
    if (order.max_price && bidAmount > order.max_price) {
      Alert.alert('Invalid Bid', `Bid amount cannot exceed ${formatCurrency(order.max_price, order.currency)}`);
      return;
    }
    
    try {
      setIsLoading(true);
      
      await submitBid(order.id, bidAmount, note);
      
      Alert.alert(
        'Bid Submitted',
        'Your bid has been submitted successfully. You will be notified if the customer selects your bid.',
        [
          { text: 'OK', onPress: () => navigation.navigate('MyBids') }
        ]
      );
    } catch (error) {
      Alert.alert('Error', error.message);
    } finally {
      setIsLoading(false);
    }
  };
  
  return (
    <ScrollView style={styles.container}>
      <View style={styles.orderInfo}>
        <Text style={styles.orderTitle}>Order #{order.public_id}</Text>
        
        <View style={styles.orderDetails}>
          <View style={styles.detailRow}>
            <Text style={styles.detailLabel}>Pickup:</Text>
            <Text style={styles.detailValue}>{order.pickup_location.address}</Text>
          </View>
          
          <View style={styles.detailRow}>
            <Text style={styles.detailLabel}>Dropoff:</Text>
            <Text style={styles.detailValue}>{order.dropoff_location.address}</Text>
          </View>
          
          {order.base_price && (
            <View style={styles.detailRow}>
              <Text style={styles.detailLabel}>Min Bid:</Text>
              <Text style={styles.detailValue}>
                {formatCurrency(order.base_price, order.currency)}
              </Text>
            </View>
          )}
          
          {order.max_price && (
            <View style={styles.detailRow}>
              <Text style={styles.detailLabel}>Max Price:</Text>
              <Text style={styles.detailValue}>
                {formatCurrency(order.max_price, order.currency)}
              </Text>
            </View>
          )}
        </View>
      </View>
      
      <View style={styles.bidForm}>
        <Text style={styles.formTitle}>Your Bid</Text>
        
        <View style={styles.formGroup}>
          <Text style={styles.label}>Bid Amount</Text>
          <TextInput
            style={styles.input}
            value={amount}
            onChangeText={setAmount}
            keyboardType="numeric"
            placeholder="Enter your bid amount"
          />
        </View>
        
        <View style={styles.formGroup}>
          <Text style={styles.label}>Note to Customer (Optional)</Text>
          <TextInput
            style={[styles.input, styles.textArea]}
            value={note}
                       onChangeText={setNote}
            placeholder="Add a note to the customer about your service"
            multiline
            numberOfLines={4}
          />
        </View>
        
        <Button
          title="Submit Bid"
          onPress={handleSubmitBid}
          loading={isLoading}
          style={styles.submitButton}
        />
        
        <Button
          title="Cancel"
          onPress={() => navigation.goBack()}
          type="outline"
          style={styles.cancelButton}
        />
      </View>
    </ScrollView>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
  orderInfo: {
    padding: 16,
    backgroundColor: '#f9f9f9',
    borderBottomWidth: 1,
    borderBottomColor: '#eee',
  },
  orderTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 12,
  },
  orderDetails: {
    marginTop: 8,
  },
  detailRow: {
    flexDirection: 'row',
    marginBottom: 8,
  },
  detailLabel: {
    width: 70,
    fontSize: 14,
    fontWeight: 'bold',
  },
  detailValue: {
    flex: 1,
    fontSize: 14,
  },
  bidForm: {
    padding: 16,
  },
  formTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 16,
  },
  formGroup: {
    marginBottom: 16,
  },
  label: {
    fontSize: 14,
    fontWeight: 'bold',
    marginBottom: 8,
  },
  input: {
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    padding: 12,
    fontSize: 16,
  },
  textArea: {
    height: 100,
    textAlignVertical: 'top',
  },
  submitButton: {
    marginBottom: 12,
  },
  cancelButton: {
    marginBottom: 24,
  },
});

export default PlaceBidScreen;
```

### 4. My Bids Screen

```typescript
// src/screens/MyBidsScreen.tsx
import React, { useState, useEffect } from 'react';
import { View, Text, FlatList, StyleSheet, Alert, RefreshControl } from 'react-native';
import { getDriverBids, withdrawBid } from '../services/api';
import { Button } from '../components/Button';
import { formatCurrency, formatDistanceToNow } from '../utils/formatters';
import { Bid } from '../types';

const MyBidsScreen = ({ navigation }) => {
  const [bids, setBids] = useState<Bid[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [refreshing, setRefreshing] = useState(false);
  
  useEffect(() => {
    loadBids();
  }, []);
  
  const loadBids = async () => {
    try {
      setIsLoading(true);
      const response = await getDriverBids();
      setBids(response.bids);
    } catch (error) {
      console.error('Failed to load bids', error);
    } finally {
      setIsLoading(false);
    }
  };
  
  const onRefresh = async () => {
    setRefreshing(true);
    await loadBids();
    setRefreshing(false);
  };
  
  const handleWithdrawBid = async (bid: Bid) => {
    try {
      await withdrawBid(bid.order_uuid, bid.uuid);
      
      // Remove bid from list
      setBids(bids.filter(b => b.uuid !== bid.uuid));
      
      Alert.alert('Success', 'Bid withdrawn successfully');
    } catch (error) {
      Alert.alert('Error', error.message);
    }
  };
  
  const renderBidItem = ({ item }) => {
    const canWithdraw = item.status === 'pending';
    
    let statusBadge;
    switch(item.status) {
      case 'pending':
        statusBadge = <Text style={[styles.bidStatus, styles.statusPending]}>Pending</Text>;
        break;
      case 'accepted':
        statusBadge = <Text style={[styles.bidStatus, styles.statusAccepted]}>Accepted</Text>;
        break;
      case 'rejected':
        statusBadge = <Text style={[styles.bidStatus, styles.statusRejected]}>Rejected</Text>;
        break;
      case 'expired':
        statusBadge = <Text style={[styles.bidStatus, styles.statusExpired]}>Expired</Text>;
        break;
      default:
        statusBadge = <Text style={styles.bidStatus}>{item.status}</Text>;
    }
    
    return (
      <View style={styles.bidItem}>
        <View style={styles.bidHeader}>
          <Text style={styles.orderId}>Order #{item.order.public_id}</Text>
          {statusBadge}
        </View>
        
        <View style={styles.bidDetails}>
          <View style={styles.bidRow}>
            <Text style={styles.bidLabel}>Amount:</Text>
            <Text style={styles.bidAmount}>
              {formatCurrency(item.amount, item.currency)}
            </Text>
          </View>
          
          <View style={styles.bidRow}>
            <Text style={styles.bidLabel}>Submitted:</Text>
            <Text style={styles.bidValue}>
              {formatDistanceToNow(item.created_at)}
            </Text>
          </View>
          
          <View style={styles.bidRow}>
            <Text style={styles.bidLabel}>Pickup:</Text>
            <Text style={styles.bidValue}>
              {item.order.pickup_location.address}
            </Text>
          </View>
          
          <View style={styles.bidRow}>
            <Text style={styles.bidLabel}>Dropoff:</Text>
            <Text style={styles.bidValue}>
              {item.order.dropoff_location.address}
            </Text>
          </View>
        </View>
        
        {canWithdraw && (
          <View style={styles.bidActions}>
            <Button
              title="Withdraw Bid"
              onPress={() => handleWithdrawBid(item)}
              type="outline"
              style={styles.withdrawButton}
            />
          </View>
        )}
      </View>
    );
  };
  
  const renderEmptyState = () => (
    <View style={styles.emptyState}>
      <Text style={styles.emptyTitle}>No Active Bids</Text>
      <Text style={styles.emptyText}>
        You don't have any active bids at the moment.
        Go to Available Orders to place new bids.
      </Text>
    </View>
  );
  
  return (
    <View style={styles.container}>
      <FlatList
        data={bids}
        renderItem={renderBidItem}
        keyExtractor={(item) => item.id}
        ListEmptyComponent={renderEmptyState}
        refreshControl={
          <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
        }
        contentContainerStyle={bids.length === 0 ? styles.emptyListContent : null}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
  bidItem: {
    marginHorizontal: 16,
    marginTop: 16,
    padding: 16,
    backgroundColor: '#f9f9f9',
    borderRadius: 8,
    borderWidth: 1,
    borderColor: '#eee',
  },
  bidHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginBottom: 12,
  },
  orderId: {
    fontSize: 16,
    fontWeight: 'bold',
  },
  bidStatus: {
    paddingHorizontal: 8,
    paddingVertical: 4,
    borderRadius: 4,
    fontSize: 12,
    fontWeight: 'bold',
  },
  statusPending: {
    backgroundColor: '#FFD700',
    color: '#000',
  },
  statusAccepted: {
    backgroundColor: '#4CAF50',
    color: '#fff',
  },
  statusRejected: {
    backgroundColor: '#F44336',
    color: '#fff',
  },
  statusExpired: {
    backgroundColor: '#9E9E9E',
    color: '#fff',
  },
  bidDetails: {
    marginBottom: 12,
  },
  bidRow: {
    flexDirection: 'row',
    marginBottom: 8,
  },
  bidLabel: {
    width: 80,
    fontWeight: 'bold',
    fontSize: 14,
  },
  bidValue: {
    fontSize: 14,
    flex: 1,
  },
  bidAmount: {
    fontSize: 16,
    fontWeight: 'bold',
    color: '#4CAF50',
  },
  bidActions: {
    alignItems: 'flex-end',
  },
  withdrawButton: {
    width: 150,
  },
  emptyState: {
    alignItems: 'center',
    justifyContent: 'center',
    padding: 32,
  },
  emptyListContent: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
  emptyTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 8,
  },
  emptyText: {
    fontSize: 14,
    color: '#666',
    textAlign: 'center',
  },
});

export default MyBidsScreen;
```

## WebSocket & Real-time Communication

### 1. Laravel Events

```php
<?php

namespace App\Events;

use App\Models\Order;
use App\Models\Driver;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class OrderAvailableForBidding implements ShouldBroadcast
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    public $order;
    public $driver;
    
    /**
     * Create a new event instance.
     *
     * @param Order $order
     * @param Driver $driver
     * @return void
     */
    public function __construct(Order $order, Driver $driver)
    {
        $this->order = $order;
        $this->driver = $driver;
    }
    
    /**
     * Get the channels the event should broadcast on.
     *
     * @return Channel|array
     */
    public function broadcastOn()
    {
        return new PrivateChannel('driver.' . $this->driver->uuid);
    }
    
    /**
     * Get the data to broadcast.
     *
     * @return array
     */
    public function broadcastWith()
    {
        return [
            'order' => $this->order->toArray(),
            'message' => 'New order available for bidding'
        ];
    }
}
```

```php
<?php

namespace App\Events;

use App\Models\Order;
use App\Models\OrderBid;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class BidSubmitted implements ShouldBroadcast
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    public $order;
    public $bid;
    
    /**
     * Create a new event instance.
     *
     * @param Order $order
     * @param OrderBid $bid
     * @return void
     */
    public function __construct(Order $order, OrderBid $bid)
    {
        $this->order = $order;
        $this->bid = $bid;
    }
    
    /**
     * Get the channels the event should broadcast on.
     *
     * @return Channel|array
     */
    public function broadcastOn()
    {
        return new PrivateChannel('order.' . $this->order->uuid);
    }
    
    /**
     * Get the data to broadcast.
     *
     * @return array
     */
    public function broadcastWith()
    {
        return [
            'bid' => $this->bid->toArray(),
            'driver' => $this->bid->driver->toArray()
        ];
    }
}
```

### 2. React Native WebSocket Integration

```typescript
// src/services/websocket.ts
import { useEffect, useState } from 'react';
import Echo from 'laravel-echo';
import Pusher from 'pusher-js/react-native';
import { getAuthToken } from './auth';
import { store } from '../store';
import { addBiddingOrder, updateBid } from '../store/actions';

let echo: Echo | null = null;

export const initializeWebSocket = async () => {
  const token = await getAuthToken();
  
  if (!token) return null;
  
  window.Pusher = Pusher;
  
  echo = new Echo({
    broadcaster: 'pusher',
    key: 'your-pusher-key',
    cluster: 'ap1',
    authEndpoint: 'https://api.fleetbase.io/broadcasting/auth',
    auth: {
      headers: {
        Authorization: `Bearer ${token}`,
      },
    },
  });
  
  return echo;
};

export const useDriverChannel = (driverId: string) => {
  const [isConnected, setIsConnected] = useState(false);
  
  useEffect(() => {
    if (!echo || !driverId) return;
    
    const channel = echo.private(`driver.${driverId}`);
    
    channel.listen('OrderAvailableForBidding', (data) => {
      // Dispatch to Redux
      store.dispatch(addBiddingOrder(data.order));
      
      // Show notification to driver
      // You would use React Native's notification system here
    });
    
    channel.listen('BidAccepted', (data) => {
      // Update bid status and show notification
      store.dispatch(updateBid(data.bid));
      
      // Navigate to order details
      // You would use a navigation service here
    });
    
    // Set connected status
    setIsConnected(true);
    
    return () => {
      channel.stopListening('OrderAvailableForBidding');
      channel.stopListening('BidAccepted');
    };
  }, [driverId, echo]);
  
  return { isConnected };
};

export const useOrderChannel = (orderId: string, onNewBid?: (bid: any) => void) => {
  const [isConnected, setIsConnected] = useState(false);
  
  useEffect(() => {
    if (!echo || !orderId) return;
    
    const channel = echo.private(`order.${orderId}`);
    
    channel.listen('BidSubmitted', (data) => {
      // Call callback if provided
      if (onNewBid) {
        onNewBid(data.bid);
      }
    });
    
    // Set connected status
    setIsConnected(true);
    
    return () => {
      channel.stopListening('BidSubmitted');
    };
  }, [orderId, echo, onNewBid]);
  
  return { isConnected };
};
```

## Testing Strategy

### 1. Unit Testing

Create tests for the core bidding service functionality:

```php
// tests/Unit/OrderBiddingServiceTest.php
<?php

namespace Tests\Unit;

use App\Models\Order;
use App\Models\Driver;
use App\Models\OrderBid;
use App\Services\OrderBiddingService;
use App\Exceptions\BiddingException;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

class OrderBiddingServiceTest extends TestCase
{
    use RefreshDatabase;
    
    protected $biddingService;
    
    protected function setUp(): void
    {
        parent::setUp();
        $this->biddingService = app(OrderBiddingService::class);
    }
    
    public function testEnableBidding()
    {
        // Create test order
        $order = factory(Order::class)->create([
            'status' => 'pending'
        ]);
        
        // Enable bidding
        $updatedOrder = $this->biddingService->enableBidding($order, [
            'base_price' => 50,
            'max_price' => 100,
            'bidding_time_minutes' => 30
        ]);
        
        // Assert order was updated
        $this->assertTrue($updatedOrder->bidding_enabled);
        $this->assertEquals('bidding', $updatedOrder->status);
        $this->assertEquals(50, $updatedOrder->base_price);
        $this->assertEquals(100, $updatedOrder->max_price);
        $this->assertNotNull($updatedOrder->bidding_start_time);
        $this->assertNotNull($updatedOrder->bidding_end_time);
    }
    
    public function testSubmitBid()
    {
        // Create test order with bidding enabled
        $order = factory(Order::class)->create([
            'status' => 'bidding',
            'bidding_enabled' => true,
            'base_price' => 50,
            'max_price' => 100,
            'bidding_start_time' => now(),
            'bidding_end_time' => now()->addHour()
        ]);
        
        // Create test driver
        $driver = factory(Driver::class)->create();
        
        // Submit bid
        $bid = $this->biddingService->submitBid($order, $driver, [
            'amount' => 75,
            'note' => 'Test note'
        ]);
        
        // Assert bid was created
        $this->assertEquals($order->uuid, $bid->order_uuid);
        $this->assertEquals($driver->uuid, $bid->driver_uuid);
        $this->assertEquals(75, $bid->amount);
        $this->assertEquals('Test note', $bid->note);
        $this->assertEquals('pending', $bid->status);
    }
    
    public function testSubmitBidBelowMinimum()
    {
        // Create test order with bidding enabled
        $order = factory(Order::class)->create([
            'status' => 'bidding',
            'bidding_enabled' => true,
            'base_price' => 50,
            'max_price' => 100,
            'bidding_start_time' => now(),
            'bidding_end_time' => now()->addHour()
        ]);
        
        // Create test driver
        $driver = factory(Driver::class)->create();
        
        // Expect exception for bid below minimum
        $this->expectException(BiddingException::class);
        
        $this->biddingService->submitBid($order, $driver, [
            'amount' => 40,
            'note' => 'Test note'
        ]);
    }
    
    public function testAcceptBid()
    {
        // Create test order with bidding enabled
        $order = factory(Order::class)->create([
            'status' => 'bidding',
            'bidding_enabled' => true,
            'bidding_start_time' => now(),
            'bidding_end_time' => now()->addHour()
        ]);
        
        // Create test driver
        $driver = factory(Driver::class)->create();
        
        // Create test bid
        $bid = factory(OrderBid::class)->create([
            'order_uuid' => $order->uuid,
            'driver_uuid' => $driver->uuid,
            'status' => 'pending'
        ]);
        
        // Create another bid for the same order
        $otherBid = factory(OrderBid::class)->create([
            'order_uuid' => $order->uuid,
            'driver_uuid' => factory(Driver::class)->create()->uuid,
            'status' => 'pending'
        ]);
        
        // Accept the first bid
        $updatedOrder = $this->biddingService->acceptBid($order, $bid);
        
        // Refresh bid models from database
        $bid->refresh();
        $otherBid->refresh();
        
        // Assert order was updated
        $this->assertEquals('assigned', $updatedOrder->status);
        $this->assertEquals($bid->uuid, $updatedOrder->winning_bid_uuid);
        $this->assertEquals($driver->uuid, $updatedOrder->driver_assigned_uuid);
        
        // Assert bid statuses were updated
        $this->assertEquals('accepted', $bid->status);
        $this->assertEquals('rejected', $otherBid->status);
    }
}
```

### 2. API Testing

```php
// tests/Feature/DriverBiddingTest.php
<?php

namespace Tests\Feature;

use App\Models\User;
use App\Models\Driver;
use App\Models\Order;
use App\Models\OrderBid;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class DriverBiddingTest extends TestCase
{
    use RefreshDatabase;
    
    protected $user;
    protected $driver;
    
    protected function setUp(): void
    {
        parent::setUp();
        
        // Create user with driver
        $this->user = factory(User::class)->create();
        $this->driver = factory(Driver::class)->create([
            'user_uuid' => $this->user->uuid
        ]);
    }
    
    public function testGetAvailableOrdersForBidding()
    {
        // Create an order available for bidding
        $order = factory(Order::class)->create([
            'status' => 'bidding',
            'bidding_enabled' => true,
            'bidding_start_time' => now(),
            'bidding_end_time' => now()->addHour()
        ]);
        
        // Create an order not available for bidding
        factory(Order::class)->create([
            'status' => 'pending',
            'bidding_enabled' => false
        ]);
        
        // Make request as the driver
        $response = $this->actingAs($this->user, 'api')
            ->getJson('/api/driver/bidding-orders');
        
        // Assert only the available order is returned
        $response->assertStatus(200)
            ->assertJsonCount(1, 'orders')
            ->assertJsonPath('orders.0.id', $order->id);
    }
    
    public function testSubmitBid()
    {
        // Create an order available for bidding
        $order = factory(Order::class)->create([
            'status' => 'bidding',
            'bidding_enabled' => true,
            'base_price' => 50,
            'max_price' => 100,
            'bidding_start_time' => now(),
            'bidding_end_time' => now()->addHour()
        ]);
        
        // Make request to submit a bid
        $response = $this->actingAs($this->user, 'api')
            ->postJson('/api/driver/orders/' . $order->id . '/bid', [
                'amount' => 75,
                'note' => 'Test bid note'
            ]);
        
        // Assert bid was created
        $response->assertStatus(200)
            ->assertJsonPath('status', 'success')
            ->assertJsonPath('bid.amount', 75)
            ->assertJsonPath('bid.note', 'Test bid note');
        
        // Assert bid exists in database
        $this->assertDatabaseHas('fleetbase_order_bids', [
            'order_uuid' => $order->uuid,
            'driver_uuid' => $this->driver->uuid,
            'amount' => 75,
            'note' => 'Test bid note',
            'status' => 'pending'
        ]);
    }
}
```

## Rollout Plan

### 1. Development Phase

1. **Database Schema Changes**
   - Create new tables and modify existing ones
   - Update models to reflect new relationships

2. **Backend Implementation**
   - Implement OrderBiddingService
   - Create API endpoints
   - Set up real-time events and notifications

3. **Frontend Implementation**
   - Develop Console UI components
   - Implement Storefront app bidding screens
   - Implement Navigator app bidding screens

### 2. Testing Phase

1. **Unit Testing**
   - Test OrderBiddingService methods
   - Test validation logic
   - Test edge cases (expired bids, bid withdrawals, etc.)

2. **Integration Testing**
   - Test API endpoints
   - Test real-time WebSocket notifications
   - Test the complete bidding flow

3. **User Acceptance Testing**
   - Internal testing with sample orders
   - Testing with a limited set of real drivers and customers

### 3. Deployment Phase

1. **Database Migration Deployment**
   - Run migrations on staging
   - Validate database schema
   - Deploy to production

2. **Backend Deployment**
   - Deploy API changes to staging
   - Test API endpoints
   - Deploy to production

3. **Frontend Deployment**
   - Deploy Console updates
   - Submit Storefront app updates to app stores
   - Submit Navigator app updates to app stores

### 4. Post-Deployment

1. **Monitoring**
   - Monitor real-time events
   - Track bidding metrics
   - Monitor system performance

2. **User Education**
   - Create documentation for customers and drivers
   - Provide in-app tutorials
   - Create support resources

3. **Feedback Collection**
   - Collect feedback from customers and drivers
   - Identify areas for improvement
   - Plan follow-up releases

## Monitoring and Maintenance

### Key Metrics to Track

1. **Bidding Usage**
   - Percentage of orders using bidding
   - Average number of bids per order
   - Bid acceptance rate

2. **Financial Impact**
   - Average bid amount vs. standard pricing
   - Impact on driver earnings
   - Impact on company revenue

3. **User Satisfaction**
   - Customer feedback on bidding experience
   - Driver feedback on bidding opportunities
   - Rating differences between bidding and non-bidding orders

### Ongoing Maintenance

1. **Performance Optimization**
   - Optimize real-time notifications
   - Improve bid matching algorithms
   - Enhance location-based driver discovery

2. **Feature Enhancements**
   - Add bid recommendations for drivers
   - Implement automated bid suggestions
   - Create driver reliability scores for customers

3. **Security Monitoring**
   - Prevent bid manipulation
   - Detect unusual bidding patterns
   - Protect against fraud

---

This comprehensive implementation wiki provides a detailed guide for implementing a driver bidding system in Fleetbase. The approach preserves existing assignment methods while adding the new bidding functionality across all platform components (backend, admin console, Storefront app, and Navigator app). By following this implementation plan, you can successfully enhance Fleetbase with a flexible bid-based driver assignment system that benefits both customers and drivers.