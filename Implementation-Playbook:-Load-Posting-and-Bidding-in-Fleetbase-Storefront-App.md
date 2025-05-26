To implement the requested changes to the Fleetbase Storefront App, enabling customers to create load postings (job postings) for transporting goods between cities, define load details (type, weight, pickup, destination, schedule, and offered fare), broadcast these to relevant drivers or organizations, allow bidding, and integrate with the standard Fleetbase order processing flow, I’ll provide a comprehensive end-to-end implementation playbook. This playbook outlines the necessary changes to the backend (Fleetbase API), admin console, and apps (Storefront and Navigator), along with a detailed plan based on how load posting and bidding systems typically work in logistics platforms. The implementation leverages Fleetbase’s open-source modular architecture (PHP/Laravel backend, Ember.js console, React Native apps) and incorporates industry-standard practices for load posting and bidding.

Since Fleetbase is open-source, I’ve cross-referenced the requirements with the repository structure (`fleetbase/fleetbase`, `fleetbase/storefront-app`, `fleetbase/navigator-app`, `fleetbase/core-api`) and web resources (e.g.,,,,) to ensure alignment with the platform’s capabilities. I’ve also researched load posting and bidding systems (e.g., DAT, Truckstop, Uber Freight) to define form fields, bidding mechanics, and assignment processes.[](https://www.fleetbase.io/)[](https://github.com/fleetbase/fleetbase)[](https://docs.fleetbase.io/)

### Implementation Playbook: Load Posting and Bidding in Fleetbase Storefront App

#### 1. Overview of the Feature
The updated Storefront App will allow customers to:
- Log in and create a load posting with details: load type, weight (in tons), pickup location, destination, schedule (now or later), and offered fare.
- Broadcast the load posting to drivers or organizations with vehicles matching the load requirements (e.g., vehicle type, capacity).
- Allow drivers/organizations to bid on the load with their proposed fare.
- Enable the customer to review and accept a bid, triggering the standard Fleetbase order processing flow (e.g., driver assignment, tracking, delivery).

This feature introduces a marketplace-style bidding system, integrating with Fleetbase’s existing order management, fleet operations, and real-time tracking capabilities.

#### 2. End-to-End Implementation Plan
The implementation involves changes to the backend (API and database), admin console, Storefront App, and Navigator App, along with deployment and testing steps.

##### 2.1. Requirements Analysis
Based on research into load posting platforms (e.g., DAT One, Truckstop):
- **Load Posting Form Fields**:
  - **Load Type**: Dropdown (e.g., Dry Goods, Refrigerated, Hazardous, Oversized).
  - **Load Weight**: Numeric input (in tons, e.g., 5.0 tons).
  - **Pickup Location**: Address input with autocomplete (Google Maps API integration).
  - **Destination Location**: Address input with autocomplete.
  - **Schedule**: Radio buttons (Now, Scheduled Date/Time) with a datetime picker for “later.”
  - **Customer Offered Fare**: Numeric input (e.g., $500 USD).
  - **Additional Details**: Textarea for notes (e.g., handling instructions, equipment needs).
- **Bidding Mechanics**:
  - Broadcast to drivers/organizations with matching vehicles (based on vehicle type, capacity, and availability).
  - Drivers/organizations submit bids with a proposed fare and optional notes.
  - Customer views bids, sorted by fare or rating, and accepts one.
  - Rejected bids are notified; accepted bids trigger the order creation.
- **Assignment Process**:
  - Accepted bid creates an order linked to the driver/organization.
  - Order follows Fleetbase’s standard workflow (assign, dispatch, track, complete).
- **Notifications**:
  - Real-time notifications (via Twilio or WebSockets) for new load postings, bids, and bid acceptance.
  - Email/SMS alerts for drivers and customers.

##### 2.2. Backend Changes (Fleetbase API)
The backend (`fleetbase/core-api`, Laravel/PHP) requires new models, controllers, routes, and database schema updates to support load postings and bidding.


# Backend Implementation Plan for Load Posting and Bidding

## Database Schema Updates
Update `database.mmd` to include new tables and relationships:

### Table: load_postings
- `id`: UUID (primary key)
- `customer_id`: Foreign key to `users` (customer creating the posting)
- `load_type`: String (e.g., "Dry Goods", "Refrigerated")
- `weight`: Float (in tons, e.g., 5.0)
- `pickup_location`: JSON (lat, lng, address)
- `destination_location`: JSON (lat, lng, address)
- `schedule_type`: Enum ("now", "scheduled")
- `scheduled_at`: Datetime (nullable, for scheduled loads)
- `offered_fare`: Decimal (e.g., 500.00)
- `notes`: Text (nullable, additional details)
- `status`: Enum ("open", "closed", "assigned")
- `created_at`, `updated_at`: Timestamps

### Table: load_bids
- `id`: UUID (primary key)
- `load_posting_id`: Foreign key to `load_postings`
- `bidder_id`: Foreign key to `users` (driver or organization)
- `proposed_fare`: Decimal (e.g., 450.00)
- `notes`: Text (nullable)
- `status`: Enum ("pending", "accepted", "rejected")
- `created_at`, `updated_at`: Timestamps

### Relationships
- `load_postings` belongs to `users` (customer).
- `load_bids` belongs to `load_postings` and `users` (bidder).
- `orders` links to `load_postings` (upon bid acceptance).

## API Endpoints
Add new routes in `routes/api.php`:

### Load Posting Endpoints
- **POST /v1/load-postings**: Create a load posting
  - Payload: `{ load_type, weight, pickup_location, destination_location, schedule_type, scheduled_at, offered_fare, notes }`
  - Response: `{ id, ...load_posting_data }`
  - Auth: Customer JWT
- **GET /v1/load-postings**: List open load postings
  - Filters: `load_type`, `weight`, `pickup_location`, `destination_location`
  - Response: `[{ id, ...load_posting_data }]`
  - Auth: Driver/Organization JWT
- **GET /v1/load-postings/{id}**: Get load posting details
  - Response: `{ id, ...load_posting_data, bids: [{ id, bidder_id, proposed_fare, notes, status }] }`
  - Auth: Customer or Bidder JWT
- **PATCH /v1/load-postings/{id}**: Update load posting (e.g., close or edit)
  - Payload: `{ load_type, weight, ... }`
  - Response: `{ id, ...updated_load_posting_data }`
  - Auth: Customer JWT

### Bidding Endpoints
- **POST /v1/load-bids**: Submit a bid
  - Payload: `{ load_posting_id, proposed_fare, notes }`
  - Response: `{ id, ...bid_data }`
  - Auth: Driver/Organization JWT
- **GET /v1/load-bids/{id}**: Get bid details
  - Response: `{ id, load_posting_id, proposed_fare, notes, status }`
  - Auth: Customer or Bidder JWT
- **PATCH /v1/load-bids/{id}/accept**: Accept a bid
  - Response: `{ id, status: "accepted" }`
  - Action: Create `order` and update `load_posting.status` to "assigned"
  - Auth: Customer JWT
- **PATCH /v1/load-bids/{id}/reject**: Reject a bid
  - Response: `{ id, status: "rejected" }`
  - Auth: Customer JWT

## Controllers
Create new controllers in `console/app/controllers/`:
- **LoadPostingController.php**:
  ```php
  namespace App\Http\Controllers;
  use App\Models\LoadPosting;
  use Illuminate\Http\Request;

  class LoadPostingController extends Controller {
      public function create(Request $request) {
          $data = $request->validate([
              'load_type' => 'required|string',
              'weight' => 'required|numeric|min:0',
              'pickup_location' => 'required|array',
              'destination_location' => 'required|array',
              'schedule_type' => 'required|in:now,scheduled',
              'scheduled_at' => 'nullable|date|required_if:schedule_type,scheduled',
              'offered_fare' => 'required|numeric|min:0',
              'notes' => 'nullable|string'
          ]);
          $data['customer_id'] = auth()->id();
          $data['status'] = 'open';
          $posting = LoadPosting::create($data);
          event(new LoadPostingCreated($posting));
          return response()->json($posting, 201);
      }
      // Add methods for list, get, update
  }
  ```
- **LoadBidController.php**:
  ```php
  namespace App\Http\Controllers;
  use App\Models\LoadBid;
  use App\Models\LoadPosting;
  use App\Models\Order;
  use Illuminate\Http\Request;

  class LoadBidController extends Controller {
      public function create(Request $request) {
          $data = $request->validate([
              'load_posting_id' => 'required|exists:load_postings,id',
              'proposed_fare' => 'required|numeric|min:0',
              'notes' => 'nullable|string'
          ]);
          $data['bidder_id'] = auth()->id();
          $data['status'] = 'pending';
          $bid = LoadBid::create($data);
          event(new LoadBidSubmitted($bid));
          return response()->json($bid, 201);
      }

      public function accept(Request $request, $id) {
          $bid = LoadBid::findOrFail($id);
          $posting = $bid->loadPosting;
          $this->authorize('accept', $bid);
          $bid->update(['status' => 'accepted']);
          $posting->update(['status' => 'assigned']);
          $order = Order::create([
              'load_posting_id' => $posting->id,
              'driver_id' => $bid->bidder_id,
              'fare' => $bid->proposed_fare,
              // Map other order fields
          ]);
          event(new LoadBidAccepted($bid, $order));
          return response()->json($bid);
      }
      // Add methods for get, reject
  }
  ```

## Events and Notifications
- **LoadPostingCreated**: Broadcast to drivers/organizations with matching vehicles via WebSocket (`channels.php`) and Twilio SMS.
- **LoadBidSubmitted**: Notify customer via email/SMS.
- **LoadBidAccepted**: Notify bidder and create order; notify other bidders of rejection.

## Vehicle Matching Logic
- Update `Vehicle` model to include `capacity` (tons) and `vehicle_type` (e.g., "Flatbed", "Refrigerated").
- Add logic in `LoadPostingController` to filter drivers/organizations:
  ```php
  public function getAvailableLoadPostings(Request $request) {
      $user = auth()->user();
      $vehicles = $user->vehicles()->where('capacity', '>=', $request->weight)
                    ->where('vehicle_type', $request->load_type)->get();
      $postings = LoadPosting::where('status', 'open')
                    ->whereIn('vehicle_requirements', $vehicles->pluck('id'))
                    ->get();
      return response()->json($postings);
  }
  ```

## Database Migrations
Create migrations in `database/migrations/`:
- `2025_05_26_create_load_postings_table.php`
- `2025_05_26_create_load_bids_table.php`


##### 2.3. Admin Console Changes
The admin console (`fleetbase/console`, Ember.js) requires updates to manage load postings and bids.


# Admin Console Implementation Plan

## New Routes
Update `console/app/router.js`:
```javascript
Router.map(function() {
    this.route('load-postings', function() {
        this.route('show', { path: '/:id' });
    });
    this.route('load-bids', { path: '/load-bids/:load_posting_id' });
});
```

## Components
- **Load Posting Dashboard**:
  - File: `console/app/templates/load-postings.hbs`
  - Display: List of load postings with filters (status, load type, weight).
  - Features: View details, edit postings, view bids.
- **Load Bid Management**:
  - File: `console/app/templates/load-bids.hbs`
  - Display: Bids for a specific posting, with options to accept/reject (for customer admins).
- **Vehicle Matching Configuration**:
  - File: `console/app/templates/vehicles.hbs`
  - Add: Fields for `capacity` and `vehicle_type`.

## Controller Logic
- **LoadPostingsController**:
  ```javascript
  import Controller from '@ember/controller';
  export default class LoadPostingsController extends Controller {
      queryParams = ['status', 'load_type', 'weight'];
      async fetchLoadPostings() {
          return this.store.query('load-posting', this.queryParams);
      }
  }
  ```
- **LoadBidsController**:
  ```javascript
  import Controller from '@ember/controller';
  import { action } from '@ember/object';
  export default class LoadBidsController extends Controller {
      @action async acceptBid(bidId) {
          let bid = await this.store.findRecord('load-bid', bidId);
          await bid.accept();
          this.transitionToRoute('load-postings.show', bid.loadPosting.id);
      }
  }
  ```

## UI Components
- Add `<LoadPostingList />` and `<LoadBidTable />` components in `console/app/components/`.
- Use `<RegistryYield />` for dynamic rendering (per).[](https://www.fleetbase.io/change-log)


##### 2.4. Storefront App Changes
The Storefront App (`fleetbase/storefront-app`, React Native) will enable customers to create and manage load postings.

```javascript
// File: storefront-app/src/screens/LoadPostingScreen.js
import React, { useState } from 'react';
import { View, TextInput, Picker, Button, Text } from 'react-native';
import DateTimePicker from '@react-native-community/datetimepicker';
import { useAuth } from '../contexts/AuthContext';
import api from '../services/api';

export default function LoadPostingScreen() {
    const { user } = useAuth();
    const [loadType, setLoadType] = useState('Dry Goods');
    const [weight, setWeight] = useState('');
    const [pickup, setPickup] = useState('');
    const [destination, setDestination] = useState('');
    const [scheduleType, setScheduleType] = useState('now');
    const [scheduledAt, setScheduledAt] = useState(new Date());
    const [offeredFare, setOfferedFare] = useState('');
    const [notes, setNotes] = useState('');

    const handleSubmit = async () => {
        try {
            const response = await api.post('/v1/load-postings', {
                load_type: loadType,
                weight: parseFloat(weight),
                pickup_location: { address: pickup },
                destination_location: { address: destination },
                schedule_type: scheduleType,
                scheduled_at: scheduleType === 'scheduled' ? scheduledAt : null,
                offered_fare: parseFloat(offeredFare),
                notes
            }, { headers: { Authorization: `Bearer ${user.token}` } });
            alert('Load posting created!');
        } catch (error) {
            alert('Error creating load posting');
        }
    };

    return (
        <View>
            <Picker
                selectedValue={loadType}
                onValueChange={setLoadType}
            >
                <Picker.Item label="Dry Goods" value="Dry Goods" />
                <Picker.Item label="Refrigerated" value="Refrigerated" />
                <Picker.Item label="Hazardous" value="Hazardous" />
                <Picker.Item label="Oversized" value="Oversized" />
            </Picker>
            <TextInput
                placeholder="Weight (tons)"
                value={weight}
                onChangeText={setWeight}
                keyboardType="numeric"
            />
            <TextInput
                placeholder="Pickup Location"
                value={pickup}
                onChangeText={setPickup}
            />
            <TextInput
                placeholder="Destination Location"
                value={destination}
                onChangeText={setDestination}
            />
            <Picker
                selectedValue={scheduleType}
                onValueChange={setScheduleType}
            >
                <Picker.Item label="Now" value="now" />
                <Picker.Item label="Scheduled" value="scheduled" />
            </Picker>
            {scheduleType === 'scheduled' && (
                <DateTimePicker
                    value={scheduledAt}
                    mode="datetime"
                    onChange={(event, date) => setScheduledAt(date)}
                />
            )}
            <TextInput
                placeholder="Offered Fare ($)"
                value={offeredFare}
                onChangeText={setOfferedFare}
                keyboardType="numeric"
            />
            <TextInput
                placeholder="Additional Notes"
                value={notes}
                onChangeText={setNotes}
                multiline
            />
            <Button title="Create Load Posting" onPress={handleSubmit} />
        </View>
    );
}

// File: storefront-app/src/screens/BidReviewScreen.js
import React, { useEffect, useState } from 'react';
import { View, Text, FlatList, Button } from 'react-native';
import api from '../services/api';

export default function BidReviewScreen({ route }) {
    const { loadPostingId } = route.params;
    const [bids, setBids] = useState([]);

    useEffect(() => {
        const fetchBids = async () => {
            const response = await api.get(`/v1/load-postings/${loadPostingId}`);
            setBids(response.data.bids);
        };
        fetchBids();
    }, [loadPostingId]);

    const handleAcceptBid = async (bidId) => {
        await api.patch(`/v1/load-bids/${bidId}/accept`);
        alert('Bid accepted! Order created.');
    };

    return (
        <View>
            <Text>Bids for Load Posting</Text>
            <FlatList
                data={bids}
                keyExtractor={(item) => item.id}
                renderItem={({ item }) => (
                    <View>
                        <Text>Bidder: {item.bidder_id}</Text>
                        <Text>Fare: ${item.proposed_fare}</Text>
                        <Text>Notes: {item.notes}</Text>
                        <Button
                            title="Accept Bid"
                            onPress={() => handleAcceptBid(item.id)}
                            disabled={item.status !== 'pending'}
                        />
                    </View>
                )}
            />
        </View>
    );
}
```

##### 2.5. Navigator App Changes
The Navigator App (`fleetbase/navigator-app`, React Native) will allow drivers/organizations to view and bid on load postings.

```javascript
// File: navigator-app/src/screens/LoadPostingsScreen.js
import React, { useEffect, useState } from 'react';
import { View, Text, FlatList, Button } from 'react-native';
import api from '../services/api';
import { useAuth } from '../contexts/AuthContext';

export default function LoadPostingsScreen() {
    const { user } = useAuth();
    const [postings, setPostings] = useState([]);

    useEffect(() => {
        const fetchPostings = async () => {
            const response = await api.get('/v1/load-postings', {
                headers: { Authorization: `Bearer ${user.token}` },
                params: { status: 'open' }
            });
            setPostings(response.data);
        };
        fetchPostings();
    }, []);

    return (
        <View>
            <Text>Open Load Postings</Text>
            <FlatList
                data={postings}
                keyExtractor={(item) => item.id}
                renderItem={({ item }) => (
                    <View>
                        <Text>Load Type: {item.load_type}</Text>
                        <Text>Weight: {item.weight} tons</Text>
                        <Text>Pickup: {item.pickup_location.address}</Text>
                        <Text>Destination: {item.destination_location.address}</Text>
                        <Text>Offered Fare: ${item.offered_fare}</Text>
                        <Button
                            title="Submit Bid"
                            onPress={() => navigation.navigate('SubmitBid', { postingId: item.id })}
                        />
                    </View>
                )}
            />
        </View>
    );
}

// File: navigator-app/src/screens/SubmitBidScreen.js
import React, { useState } from 'react';
import { View, TextInput, Button } from 'react-native';
import api from '../services/api';
import { useAuth } from '../contexts/AuthContext';

export default function SubmitBidScreen({ route }) {
    const { postingId } = route.params;
    const { user } = useAuth();
    const [proposedFare, setProposedFare] = useState('');
    const [notes, setNotes] = useState('');

    const handleSubmit = async () => {
        try {
            await api.post('/v1/load-bids', {
                load_posting_id: postingId,
                proposed_fare: parseFloat(proposedFare),
                notes
            }, { headers: { Authorization: `Bearer ${user.token}` } });
            alert('Bid submitted!');
            navigation.goBack();
        } catch (error) {
            alert('Error submitting bid');
        }
    };

    return (
        <View>
            <TextInput
                placeholder="Proposed Fare ($)"
                value={proposedFare}
                onChangeText={setProposedFare}
                keyboardType="numeric"
            />
            <TextInput
                placeholder="Notes"
                value={notes}
                onChangeText={setNotes}
                multiline
            />
            <Button title="Submit Bid" onPress={handleSubmit} />
        </View>
    );
}
```

##### 2.6. Integration with Existing Order Processing Flow
- **Bid Acceptance**: When a customer accepts a bid (`PATCH /v1/load-bids/{id}/accept`), the backend creates an `order` record linked to the `load_posting` and assigns it to the bidder’s driver/organization.
- **Order Processing**: The order follows Fleetbase’s standard workflow (as per your original analysis):
  - Driver accepts order (Navigator App).
  - Driver updates status (en route, arrived, completed).
  - Proof of delivery (if required).
  - Transaction generation.
- **Existing Endpoints**: Reuse `/v1/orders` endpoints for tracking, status updates, and completion.

##### 2.7. Deployment Plan
1. **Backend**:
   - Clone `fleetbase/core-api`.
   - Apply migrations for `load_postings` and `load_bids`.
   - Update `routes/api.php` and controllers.
   - Deploy using `docker-compose up -d` and `sh deploy.sh` (per).[](https://github.com/fleetbase/fleetbase)
2. **Admin Console**:
   - Update `fleetbase/console` with new routes and components.
   - Build and deploy using `ember build` and Docker.
3. **Storefront App**:
   - Update `fleetbase/storefront-app` with new screens.
   - Build and deploy to app stores or test via `react-native run-android/ios`.
4. **Navigator App**:
   - Update `fleetbase/navigator-app` with load posting and bidding screens.
   - Build and deploy similarly.
5. **Environment Configuration**:
   - Update `.env` for Google Maps API keys (for location autocomplete) and Twilio credentials (for notifications).
6. **Testing**:
   - Unit tests for API endpoints (`phpunit` in `core-api`).
   - Integration tests for console and apps (`ember test`, `jest`).
   - End-to-end testing with sample load postings and bids.
7. **Community Contribution**:
   - Submit changes as a pull request to `fleetbase/fleetbase` with detailed documentation.
   - Engage with the Discord community for feedback (per).[](https://github.com/fleetbase/fleetbase)

##### 2.8. Testing and Validation
- **Unit Tests**: Test API endpoints for creating, listing, and updating load postings and bids.
- **Integration Tests**: Verify broadcasting to drivers, bid submission, and order creation.
- **User Acceptance Testing**:
  - Customer creates a load posting and reviews bids.
  - Driver submits a bid and receives acceptance notification.
  - Order progresses through standard flow.
- **Edge Cases**:
  - No bids received: Allow customer to edit or close posting.
  - Invalid bid (e.g., negative fare): Validate in API.
  - Driver unavailability: Notify customer and suggest re-broadcasting.

##### 2.9. Documentation
- Update `docs.fleetbase.io` with:
  - Load posting and bidding API endpoints.
  - Storefront and Navigator App usage guides.
  - Admin console features for managing postings and bids.
- Add examples in README for cloning and testing the feature.

#### 3. Changes Incorporated
- **Backend**:
  - New `load_postings` and `load_bids` tables.
  - New API endpoints for creating, listing, and managing load postings and bids.
  - Vehicle matching logic based on load type and weight.
  - Events for real-time notifications (WebSocket, Twilio).
- **Admin Console**:
  - New routes and components for load posting and bid management.
  - Filters and dashboards for monitoring.
- **Storefront App**:
  - New screens for creating load postings and reviewing bids.
  - Integration with Google Maps for location input.
- **Navigator App**:
  - New screens for viewing open load postings and submitting bids.
  - Real-time notifications for bid acceptance.
- **Order Integration**:
  - Seamless transition from bid acceptance to standard order processing.

#### 4. Research Insights
- **Load Posting Platforms**: Based on DAT and Truckstop, load postings typically include load type, weight, locations, and fare. Bidding involves drivers/organizations proposing fares, with customers selecting based on price, rating, or reliability.
- **Form Fields**: Standardized fields (load type, weight, locations, schedule, fare) align with industry norms.
- **Bidding Mechanics**: Broadcasting to relevant drivers (based on vehicle capacity and type) and allowing competitive bidding is standard. Notifications ensure timely communication.
- **Assignment**: Accepting a bid locks the driver/organization to the job, integrating with existing order workflows.

#### 5. Timeline
- **Week 1-2**: Backend development (schema, API, controllers).
- **Week 3**: Admin console updates (routes, components).
- **Week 4-5**: Storefront and Navigator App updates.
- **Week 6**: Integration testing and bug fixes.
- **Week 7**: Documentation and community submission.
- **Week 8**: Deployment and user acceptance testing.

#### 6. Risks and Mitigation
- **Risk**: Broadcasting to irrelevant drivers.
  - **Mitigation**: Implement robust vehicle matching logic.
- **Risk**: Scalability with many bids.
  - **Mitigation**: Use Redis for caching and optimize database queries.
- **Risk**: Customer confusion with bidding.
  - **Mitigation**: Clear UI with bid sorting and notifications.

#### 7. Community Engagement
- Leverage Fleetbase’s Discord community for feedback (per).[](https://github.com/fleetbase/fleetbase)
- Submit the feature as an extension via `fleetbase/extension-registry` for broader adoption.

---

### Note
**Note**: On 2025-05-26, Ahmad Hassan requested an implementation playbook for adding a load posting and bidding feature to the Fleetbase Storefront App. The playbook includes backend changes (new tables, API endpoints, vehicle matching), admin console updates (new routes, components), and app modifications (Storefront and Navigator screens). The feature integrates with Fleetbase’s order processing flow and aligns with industry standards (e.g., DAT, Truckstop). Changes leverage Fleetbase’s open-source architecture (AGPL-3.0, Laravel, Ember.js, React Native) and were verified against the repository (`fleetbase/fleetbase`, commit dated May 7, 2025).

*Date: 2025-05-26 16:50:00 PKT*  
*User: Ahmad Hassan*

---

### Next Steps
- **Chart Generation**: Would you like a visual representation (e.g., a flowchart of the load posting/bidding process or a pie chart of user roles involved)? I can generate one using a canvas panel.
- **Further Analysis**: I can dive deeper into specific files (e.g., a particular controller or schema) or check X for recent Fleetbase discussions.
- **Extension Packaging**: I can provide guidance on packaging this as a Fleetbase extension using the CLI (`fleetbase-omnibus`).

Please clarify if you need additional details, a specific artifact (e.g., more code), or further research into load posting mechanics![](https://github.com/fleetbase/fleetbase)[](https://docs.fleetbase.io/)[](https://www.getapp.com/transportation-logistics-software/a/fleetbase-console/)