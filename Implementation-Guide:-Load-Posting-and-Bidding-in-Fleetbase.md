# Implementation Guide: Load Posting and Bidding in Fleetbase

## Overview
This guide provides a step-by-step implementation for the Load Posting and Bidding feature within the Fleetbase ecosystem, ensuring safe integration with the Storefront App (customers), Navigator App (drivers/organizations), and Admin Console (admins). The feature aligns with the Courier Exchange use case, supports OTP-based login, integrates with the current driver/organization onboarding flow, and adheres to the green and white theme (#4CAF50, #FFFFFF, Roboto font).

## Prerequisites
- **Fleetbase Setup**: Running `fleetbase/fleetbase` (commit May 7, 2025).
- **Tech Stack**:
  - Frontend: React Native (Storefront/Navigator Apps), Ember.js (Admin Console).
  - Backend: Laravel (core-api).
  - Database: MySQL.
  - Notifications: Twilio (SMS), WebSocket (real-time updates).
- **Dependencies**:
  - Google Maps API (for location autocomplete).
  - Twilio (for OTP and notifications).
- **Environment**:
  - Configure `.env` with Twilio SID, Google Maps API key, and WebSocket settings.

## Step 1: Database Schema Updates
### Load Postings Table
Add a table to store load postings.

**File**: `fleetbase/core-api/database/migrations/2025_05_26_create_load_postings_table.php`
```php
Schema::create('load_postings', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->string('load_type'); // e.g., Flatbed, Refrigerated
    $table->decimal('weight', 8, 2); // in tons
    $table->string('pickup_location');
    $table->string('destination_location');
    $table->string('schedule_type'); // Immediate, Scheduled
    $table->dateTime('scheduled_at')->nullable();
    $table->decimal('offered_fare', 8, 2);
    $table->text('notes')->nullable();
    $table->string('status')->default('open'); // open, closed, assigned
    $table->timestamps();
});
```

### Load Bids Table
Add a table to store bids on load postings.

**File**: `fleetbase/core-api/database/migrations/2025_05_26_create_load_bids_table.php`
```php
Schema::create('load_bids', function (Blueprint $table) {
    $table->id();
    $table->foreignId('load_posting_id')->constrained()->onDelete('cascade');
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->decimal('proposed_fare', 8, 2);
    $table->text('notes')->nullable();
    $table->string('status')->default('pending'); // pending, accepted, rejected
    $table->timestamps();
});
```

### Add Rating to Users Table
Add a `rating` column to the `users` table for driver reliability (used in bid review).

**File**: `fleetbase/core-api/database/migrations/2025_05_26_add_rating_to_users_table.php`
```php
Schema::table('users', function (Blueprint $table) {
    $table->decimal('rating', 3, 1)->nullable()->default(0.0); // e.g., 4.5
});
```

**Run Migrations**:
```bash
php artisan migrate
```

## Step 2: Backend Implementation (fleetbase/core-api)
### Models
**File**: `fleetbase/core-api/app/Models/LoadPosting.php`
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class LoadPosting extends Model
{
    protected $fillable = [
        'user_id', 'load_type', 'weight', 'pickup_location', 'destination_location',
        'schedule_type', 'scheduled_at', 'offered_fare', 'notes', 'status'
    ];

    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function bids()
    {
        return $this->hasMany(LoadBid::class);
    }
}
```

**File**: `fleetbase/core-api/app/Models/LoadBid.php`
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class LoadBid extends Model
{
    protected $fillable = ['load_posting_id', 'user_id', 'proposed_fare', 'notes', 'status'];

    public function loadPosting()
    {
        return $this->belongsTo(LoadPosting::class);
    }

    public function user()
    {
        return $this->belongsTo(User::class);
    }
}
```

### Controllers
**File**: `fleetbase/core-api/app/Http/Controllers/LoadPostingController.php`
```php
namespace App\Http\Controllers;

use App\Models\LoadPosting;
use App\Models\LoadBid;
use Illuminate\Http\Request;
use App\Notifications\BidSubmittedNotification;

class LoadPostingController extends Controller
{
    public function index(Request $request)
    {
        $query = LoadPosting::query()->with('bids');
        if ($request->has('status')) {
            $query->where('status', $request->status);
        }
        if ($request->has('load_type')) {
            $query->where('load_type', $request->load_type);
        }
        return response()->json($query->get());
    }

    public function store(Request $request)
    {
        $request->validate([
            'load_type' => 'required',
            'weight' => 'required|numeric|min:0',
            'pickup_location' => 'required',
            'destination_location' => 'required',
            'schedule_type' => 'required|in:Immediate,Scheduled',
            'scheduled_at' => 'nullable|date',
            'offered_fare' => 'required|numeric|min:0',
            'notes' => 'nullable'
        ]);

        $loadPosting = LoadPosting::create([
            'user_id' => auth()->id(),
            'load_type' => $request->load_type,
            'weight' => $request->weight,
            'pickup_location' => $request->pickup_location,
            'destination_location' => $request->destination_location,
            'schedule_type' => $request->schedule_type,
            'scheduled_at' => $request->scheduled_at,
            'offered_fare' => $request->offered_fare,
            'notes' => $request->notes,
            'status' => 'open'
        ]);

        return response()->json($loadPosting, 201);
    }

    public function show($id)
    {
        $loadPosting = LoadPosting::with(['bids.user'])->findOrFail($id);
        return response()->json($loadPosting);
    }

    public function update(Request $request, $id)
    {
        $loadPosting = LoadPosting::findOrFail($id);
        $this->authorize('update', $loadPosting);

        $loadPosting->update($request->only(['status']));
        return response()->json($loadPosting);
    }
}
```

**File**: `fleetbase/core-api/app/Http/Controllers/LoadBidController.php`
```php
namespace App\Http\Controllers;

use App\Models\LoadBid;
use App\Models\LoadPosting;
use App\Notifications\BidAcceptedNotification;
use Illuminate\Http\Request;

class LoadBidController extends Controller
{
    public function store(Request $request)
    {
        $request->validate([
            'load_posting_id' => 'required|exists:load_postings,id',
            'proposed_fare' => 'required|numeric|min:0',
            'notes' => 'nullable'
        ]);

        $loadPosting = LoadPosting::findOrFail($request->load_posting_id);
        if ($loadPosting->status !== 'open') {
            return response()->json(['error' => 'Load posting is not open for bids'], 400);
        }

        $bid = LoadBid::create([
            'load_posting_id' => $request->load_posting_id,
            'user_id' => auth()->id(),
            'proposed_fare' => $request->proposed_fare,
            'notes' => $request->notes,
            'status' => 'pending'
        ]);

        // Notify customer
        $loadPosting->user->notify(new BidSubmittedNotification($bid));

        // Broadcast to WebSocket channel
        broadcast(new \App\Events\BidSubmitted($bid));

        return response()->json($bid, 201);
    }

    public function accept($id)
    {
        $bid = LoadBid::findOrFail($id);
        $loadPosting = $bid->loadPosting;
        $this->authorize('update', $loadPosting);

        $bid->update(['status' => 'accepted']);
        $loadPosting->update(['status' => 'assigned']);

        // Update other bids to rejected
        LoadBid::where('load_posting_id', $loadPosting->id)
            ->where('id', '!=', $id)
            ->update(['status' => 'rejected']);

        // Notify bidder
        $bid->user->notify(new BidAcceptedNotification($bid));

        return response()->json($bid);
    }

    public function reject($id)
    {
        $bid = LoadBid::findOrFail($id);
        $this->authorize('update', $bid->loadPosting);

        $bid->update(['status' => 'rejected']);
        return response()->json($bid);
    }
}
```

### Notifications
**File**: `fleetbase/core-api/app/Notifications/BidSubmittedNotification.php`
```php
namespace App\Notifications;

use Illuminate\Notifications\Notification;
use NotificationChannels\Twilio\TwilioSmsMessage;

class BidSubmittedNotification extends Notification
{
    public $bid;

    public function __construct($bid)
    {
        $this->bid = $bid;
    }

    public function via($notifiable)
    {
        return ['twilio'];
    }

    public function toTwilio($notifiable)
    {
        return (new TwilioSmsMessage())
            ->content("A new bid has been submitted for your load posting #{$this->bid->load_posting_id}. Proposed fare: {$this->bid->proposed_fare}");
    }
}
```

**File**: `fleetbase/core-api/app/Notifications/BidAcceptedNotification.php`
```php
namespace App\Notifications;

use Illuminate\Notifications\Notification;
use NotificationChannels\Twilio\TwilioSmsMessage;

class BidAcceptedNotification extends Notification
{
    public $bid;

    public function __construct($bid)
    {
        $this->bid = $bid;
    }

    public function via($notifiable)
    {
        return ['twilio'];
    }

    public function toTwilio($notifiable)
    {
        return (new TwilioSmsMessage())
            ->content("Your bid for load posting #{$this->bid->load_posting_id} has been accepted! Fare: {$this->bid->proposed_fare}");
    }
}
```

### Events and Broadcasting
**File**: `fleetbase/core-api/app/Events/BidSubmitted.php`
```php
namespace App\Events;

use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use App\Models\LoadBid;

class BidSubmitted implements ShouldBroadcast
{
    use InteractsWithSockets;

    public $bid;

    public function __construct(LoadBid $bid)
    {
        $this->bid = $bid;
    }

    public function broadcastOn()
    {
        return new Channel('load-posting.' . $this->bid->load_posting_id);
    }
}
```

### Routes
**File**: `fleetbase/core-api/routes/api.php`
```php
Route::middleware('auth:sanctum')->group(function () {
    Route::get('/load-postings', [LoadPostingController::class, 'index']);
    Route::post('/load-postings', [LoadPostingController::class, 'store']);
    Route::get('/load-postings/{id}', [LoadPostingController::class, 'show']);
    Route::patch('/load-postings/{id}', [LoadPostingController::class, 'update']);
    Route::post('/load-bids', [LoadBidController::class, 'store']);
    Route::patch('/load-bids/{id}/accept', [LoadBidController::class, 'accept']);
    Route::patch('/load-bids/{id}/reject', [LoadBidController::class, 'reject']);
});
```

## Step 3: Frontend Implementation
### Storefront App (Customer Experience)
#### Login Screen (OTP-Based)
**File**: `fleetbase/storefront-app/src/screens/LoginScreen.js`
```javascript
import React, { useState } from 'react';
import { View, Text, TextInput, StyleSheet, Button, TouchableOpacity } from 'react-native';
import api from '../services/api';

export default function LoginScreen({ navigation }) {
    const [phone, setPhone] = useState('');
    const [otp, setOtp] = useState('');
    const [showOtp, setShowOtp] = useState(false);

    const handleSendOtp = async () => {
        try {
            await api.post('/v1/auth/send-otp', { phone });
            setShowOtp(true);
        } catch (error) {
            alert('Error sending OTP: ' + error.message);
        }
    };

    const handleVerifyOtp = async () => {
        try {
            const response = await api.post('/v1/auth/verify-otp', { phone, otp });
            // Set JWT in AuthContext (implementation depends on your context)
            navigation.navigate('Home');
        } catch (error) {
            alert('Invalid OTP: ' + error.message);
        }
    };

    return (
        <View style={styles.container}>
            <Text style={styles.header}>Pakistan Courier Exchange</Text>
            {!showOtp ? (
                <>
                    <TextInput
                        style={styles.input}
                        placeholder="+92 123 4567890"
                        value={phone}
                        onChangeText={setPhone}
                        keyboardType="phone-pad"
                        accessibilityLabel="Enter phone number"
                    />
                    <Button
                        title="Send OTP"
                        color="#4CAF50"
                        onPress={handleSendOtp}
                        accessibilityLabel="Send OTP"
                    />
                </>
            ) : (
                <>
                    <TextInput
                        style={styles.input}
                        placeholder="123456"
                        value={otp}
                        onChangeText={setOtp}
                        keyboardType="numeric"
                        maxLength={6}
                        accessibilityLabel="Enter OTP"
                    />
                    <Text style={styles.info}>Enter the 6-digit code sent to {phone}</Text>
                    <TouchableOpacity onPress={handleSendOtp} disabled={true}>
                        <Text style={styles.link}>Resend OTP</Text>
                    </TouchableOpacity>
                    <Button
                        title="Verify"
                        color="#4CAF50"
                        onPress={handleVerifyOtp}
                        accessibilityLabel="Verify OTP"
                    />
                </>
            )}
            <TouchableOpacity onPress={() => navigation.navigate('Register')}>
                <Text style={styles.link}>New user? Register</Text>
            </TouchableOpacity>
        </View>
    );
}

const styles = StyleSheet.create({
    container: { flex: 1, backgroundColor: '#FFFFFF', padding: 16, justifyContent: 'center' },
    header: { fontFamily: 'Roboto', fontSize: 24, fontWeight: 'bold', color: '#4CAF50', textAlign: 'center', marginBottom: 16 },
    input: { borderWidth: 1, borderColor: '#4CAF50', borderRadius: 8, padding: 8, marginBottom: 16, fontFamily: 'Roboto', fontSize: 16, color: '#757575' },
    info: { fontFamily: 'Roboto', fontSize: 14, color: '#757575', textAlign: 'center', marginBottom: 16 },
    link: { fontFamily: 'Roboto', fontSize: 14, color: '#4CAF50', textAlign: 'center', marginTop: 8 },
});
```

#### Create Load Posting Screen
**File**: `fleetbase/storefront-app/src/screens/LoadPostingScreen.js`
```javascript
import React, { useState } from 'react';
import { View, Text, TextInput, StyleSheet, Button, Picker } from 'react-native';
import api from '../services/api';

export default function LoadPostingScreen({ navigation }) {
    const [form, setForm] = useState({
        load_type: 'Flatbed',
        weight: '',
        pickup_location: '',
        destination_location: '',
        schedule_type: 'Immediate',
        scheduled_at: '',
        offered_fare: '',
        notes: ''
    });

    const handleSubmit = async () => {
        try {
            const response = await api.post('/load-postings', form);
            navigation.navigate('LoadPostingConfirmation', { loadPosting: response.data });
        } catch (error) {
            alert('Error creating load posting: ' + error.message);
        }
    };

    return (
        <View style={styles.container}>
            <Text style={styles.header}>Create Load Posting</Text>
            <Picker
                selectedValue={form.load_type}
                style={styles.input}
                onValueChange={(value) => setForm({ ...form, load_type: value })}
            >
                <Picker.Item label="Flatbed" value="Flatbed" />
                <Picker.Item label="Refrigerated" value="Refrigerated" />
                <Picker.Item label="Dry Van" value="Dry Van" />
            </Picker>
            <TextInput
                style={styles.input}
                placeholder="Weight (tons)"
                value={form.weight}
                onChangeText={(value) => setForm({ ...form, weight: value })}
                keyboardType="numeric"
            />
            <TextInput
                style={styles.input}
                placeholder="Pickup Location"
                value={form.pickup_location}
                onChangeText={(value) => setForm({ ...form, pickup_location: value })}
            />
            <TextInput
                style={styles.input}
                placeholder="Destination Location"
                value={form.destination_location}
                onChangeText={(value) => setForm({ ...form, destination_location: value })}
            />
            <Picker
                selectedValue={form.schedule_type}
                style={styles.input}
                onValueChange={(value) => setForm({ ...form, schedule_type: value })}
            >
                <Picker.Item label="Immediate" value="Immediate" />
                <Picker.Item label="Scheduled" value="Scheduled" />
            </Picker>
            {form.schedule_type === 'Scheduled' && (
                <TextInput
                    style={styles.input}
                    placeholder="Scheduled Date (YYYY-MM-DD HH:MM)"
                    value={form.scheduled_at}
                    onChangeText={(value) => setForm({ ...form, scheduled_at: value })}
                />
            )}
            <TextInput
                style={styles.input}
                placeholder="Offered Fare (PKR)"
                value={form.offered_fare}
                onChangeText={(value) => setForm({ ...form, offered_fare: value })}
                keyboardType="numeric"
            />
            <TextInput
                style={styles.input}
                placeholder="Notes"
                value={form.notes}
                onChangeText={(value) => setForm({ ...form, notes: value })}
                multiline
            />
            <Button
                title="Submit"
                color="#4CAF50"
                onPress={handleSubmit}
                accessibilityLabel="Submit load posting"
            />
        </View>
    );
}

const styles = StyleSheet.create({
    container: { flex: 1, backgroundColor: '#FFFFFF', padding: 16 },
    header: { fontFamily: 'Roboto', fontSize: 24, fontWeight: 'bold', color: '#4CAF50', marginBottom: 16 },
    input: { borderWidth: 1, borderColor: '#4CAF50', borderRadius: 8, padding: 8, marginBottom: 16, fontFamily: 'Roboto', fontSize: 16, color: '#757575' },
});
```

#### Load Posting Confirmation Screen
**File**: `fleetbase/storefront-app/src/screens/LoadPostingConfirmationScreen.js`
```javascript
import React from 'react';
import { View, Text, StyleSheet, Button } from 'react-native';

export default function LoadPostingConfirmationScreen({ route, navigation }) {
    const { loadPosting } = route.params;

    return (
        <View style={styles.container}>
            <Text style={styles.header}>Load Posting Created</Text>
            <Text style={styles.icon}>✅</Text>
            <View style={styles.card}>
                <Text style={styles.detail}>Load Type: {loadPosting.load_type}</Text>
                <Text style={styles.detail}>Weight: {loadPosting.weight} tons</Text>
                <Text style={styles.detail}>Route: {loadPosting.pickup_location} → {loadPosting.destination_location}</Text>
                <Text style={styles.detail}>Fare: {loadPosting.offered_fare} PKR</Text>
            </View>
            <Button
                title="View Bids"
                color="#4CAF50"
                onPress={() => navigation.navigate('BidReview', { loadPostingId: loadPosting.id })}
                disabled={true}
                accessibilityLabel="View bids (disabled until bids received)"
            />
            <Button
                title="Edit Posting"
                color="#388E3C"
                onPress={() => navigation.navigate('LoadPostingScreen', { loadPosting })}
                accessibilityLabel="Edit load posting"
            />
        </View>
    );
}

const styles = StyleSheet.create({
    container: { flex: 1, backgroundColor: '#FFFFFF', padding: 16, alignItems: 'center' },
    header: { fontFamily: 'Roboto', fontSize: 24, fontWeight: 'bold', color: '#4CAF50', marginBottom: 16 },
    icon: { fontSize: 48, color: '#4CAF50', marginBottom: 16 },
    card: { borderWidth: 1, borderColor: '#4CAF50', borderRadius: 8, padding: 16, marginBottom: 16, width: '100%' },
    detail: { fontFamily: 'Roboto', fontSize: 16, color: '#757575', marginBottom: 8 },
});
```

#### Bid Review Screen
**File**: `fleetbase/storefront-app/src/screens/BidReviewScreen.js`
```javascript
import React, { useState, useEffect } from 'react';
import { View, Text, StyleSheet, FlatList, Button } from 'react-native';
import api from '../services/api';
import Echo from 'laravel-echo';

export default function BidReviewScreen({ route }) {
    const { loadPostingId } = route.params;
    const [loadPosting, setLoadPosting] = useState(null);

    useEffect(() => {
        const fetchLoadPosting = async () => {
            const response = await api.get(`/load-postings/${loadPostingId}`);
            setLoadPosting(response.data);
        };
        fetchLoadPosting();

        // Setup WebSocket for real-time bid updates
        const echo = new Echo({
            broadcaster: 'pusher',
            key: 'your-pusher-key',
            cluster: 'mt1',
            wsHost: window.location.hostname,
            wsPort: 6001,
            disableStats: true,
        });

        echo.channel(`load-posting.${loadPostingId}`)
            .listen('BidSubmitted', (e) => {
                fetchLoadPosting();
            });

        return () => echo.disconnect();
    }, [loadPostingId]);

    const handleAcceptBid = async (bidId) => {
        try {
            await api.patch(`/load-bids/${bidId}/accept`);
            const response = await api.get(`/load-postings/${loadPostingId}`);
            setLoadPosting(response.data);
        } catch (error) {
            alert('Error accepting bid: ' + error.message);
        }
    };

    const handleRejectBid = async (bidId) => {
        try {
            await api.patch(`/load-bids/${bidId}/reject`);
            const response = await api.get(`/load-postings/${loadPostingId}`);
            setLoadPosting(response.data);
        } catch (error) {
            alert('Error rejecting bid: ' + error.message);
        }
    };

    if (!loadPosting) return <Text>Loading...</Text>;

    return (
        <View style={styles.container}>
            <Text style={styles.header}>Bids for Load Posting #{loadPosting.id}</Text>
            <View style={styles.card}>
                <Text style={styles.detail}>Load Type: {loadPosting.load_type}</Text>
                <Text style={styles.detail}>Weight: {loadPosting.weight} tons</Text>
                <Text style={styles.detail}>Route: {loadPosting.pickup_location} → {loadPosting.destination_location}</Text>
                <Text style={styles.detail}>Offered Fare: {loadPosting.offered_fare} PKR</Text>
            </View>
            <FlatList
                data={loadPosting.bids}
                keyExtractor={(item) => item.id.toString()}
                renderItem={({ item }) => (
                    <View style={styles.bidCard}>
                        <Text style={styles.bidDetail}>Bidder: {item.user.name}</Text>
                        <Text style={styles.bidDetail}>Rating: {item.user.rating || 'N/A'}</Text>
                        <Text style={styles.bidDetail}>Proposed Fare: {item.proposed_fare} PKR</Text>
                        <Text style={styles.bidDetail}>Notes: {item.notes || 'None'}</Text>
                        <Text style={styles.bidDetail}>Status: {item.status}</Text>
                        {item.status === 'pending' && (
                            <View style={styles.buttonRow}>
                                <Button
                                    title="Accept"
                                    color="#4CAF50"
                                    onPress={() => handleAcceptBid(item.id)}
                                    accessibilityLabel="Accept bid"
                                />
                                <Button
                                    title="Reject"
                                    color="#D32F2F"
                                    onPress={() => handleRejectBid(item.id)}
                                    accessibilityLabel="Reject bid"
                                />
                            </View>
                        )}
                    </View>
                )}
            />
        </View>
    );
}

const styles = StyleSheet.create({
    container: { flex: 1, backgroundColor: '#FFFFFF', padding: 16 },
    header: { fontFamily: 'Roboto', fontSize: 24, fontWeight: 'bold', color: '#4CAF50', marginBottom: 16 },
    card: { borderWidth: 1, borderColor: '#4CAF50', borderRadius: 8, padding: 16, marginBottom: 16 },
    detail: { fontFamily: 'Roboto', fontSize: 16, color: '#757575', marginBottom: 8 },
    bidCard: { borderWidth: 1, borderColor: '#4CAF50', borderRadius: 8, padding: 16, marginBottom: 16 },
    bidDetail: { fontFamily: 'Roboto', fontSize: 14, color: '#757575', marginBottom: 4 },
    buttonRow: { flexDirection: 'row', justifyContent: 'space-between', marginTop: 8 },
});
```

### Navigator App (Driver/Organization Experience)
#### Open Load Postings Screen
**File**: `fleetbase/navigator-app/src/screens/LoadPostingsScreen.js`
```javascript
import React, { useState, useEffect } from 'react';
import { View, Text, StyleSheet, FlatList, Button, Picker } from 'react-native';
import api from '../services/api';

export default function LoadPostingsScreen({ navigation }) {
    const [postings, setPostings] = useState([]);
    const [filters, setFilters] = useState({ status: 'open', load_type: '' });

    useEffect(() => {
        const fetchPostings = async () => {
            const response = await api.get('/load-postings', { params: filters });
            setPostings(response.data);
        };
        fetchPostings();
    }, [filters]);

    return (
        <View style={styles.container}>
            <Text style={styles.header}>Open Load Postings</Text>
            <Picker
                selectedValue={filters.load_type}
                style={styles.input}
                onValueChange={(value) => setFilters({ ...filters, load_type: value })}
            >
                <Picker.Item label="All Types" value="" />
                <Picker.Item label="Flatbed" value="Flatbed" />
                <Picker.Item label="Refrigerated" value="Refrigerated" />
                <Picker.Item label="Dry Van" value="Dry Van" />
            </Picker>
            <FlatList
                data={postings}
                keyExtractor={(item) => item.id.toString()}
                renderItem={({ item }) => (
                    <View style={styles.card}>
                        <Text style={styles.detail}>Load Type: {item.load_type}</Text>
                        <Text style={styles.detail}>Weight: {item.weight} tons</Text>
                        <Text style={styles.detail}>Route: {item.pickup_location} → {item.destination_location}</Text>
                        <Text style={styles.detail}>Offered Fare: {item.offered_fare} PKR</Text>
                        <Button
                            title="View Details"
                            color="#4CAF50"
                            onPress={() => navigation.navigate('LoadPostingDetails', { loadPosting: item })}
                            accessibilityLabel="View load posting details"
                        />
                    </View>
                )}
            />
        </View>
    );
}

const styles = StyleSheet.create({
    container: { flex: 1, backgroundColor: '#FFFFFF', padding: 16 },
    header: { fontFamily: 'Roboto', fontSize: 24, fontWeight: 'bold', color: '#4CAF50', marginBottom: 16 },
    input: { borderWidth: 1, borderColor: '#4CAF50', borderRadius: 8, padding: 8, marginBottom: 16 },
    card: { borderWidth: 1, borderColor: '#4CAF50', borderRadius: 8, padding: 16, marginBottom: 16 },
    detail: { fontFamily: 'Roboto', fontSize: 16, color: '#757575', marginBottom: 8 },
});
```

#### Load Posting Details Screen
**File**: `fleetbase/navigator-app/src/screens/LoadPostingDetailsScreen.js`
```javascript
import React, { useState } from 'react';
import { View, Text, TextInput, StyleSheet, Button } from 'react-native';
import api from '../services/api';

export default function LoadPostingDetailsScreen({ route, navigation }) {
    const { loadPosting } = route.params;
    const [bid, setBid] = useState({ proposed_fare: '', notes: '' });

    const handleSubmitBid = async () => {
        try {
            const response = await api.post('/load-bids', {
                load_posting_id: loadPosting.id,
                proposed_fare: bid.proposed_fare,
                notes: bid.notes
            });
            navigation.navigate('BidConfirmation', { bid: response.data });
        } catch (error) {
            alert('Error submitting bid: ' + error.message);
        }
    };

    return (
        <View style={styles.container}>
            <Text style={styles.header}>Load Posting #{loadPosting.id}</Text>
            <View style={styles.card}>
                <Text style={styles.detail}>Load Type: {loadPosting.load_type}</Text>
                <Text style={styles.detail}>Weight: {loadPosting.weight} tons</Text>
                <Text style={styles.detail}>Route: {loadPosting.pickup_location} → {loadPosting.destination_location}</Text>
                <Text style={styles.detail}>Offered Fare: {loadPosting.offered_fare} PKR</Text>
                <Text style={styles.detail}>Notes: {loadPosting.notes || 'None'}</Text>
            </View>
            <Text style={styles.subHeader}>Submit Your Bid</Text>
            <TextInput
                style={styles.input}
                placeholder="Proposed Fare (PKR)"
                value={bid.proposed_fare}
                onChangeText={(value) => setBid({ ...bid, proposed_fare: value })}
                keyboardType="numeric"
            />
            <TextInput
                style={styles.input}
                placeholder="Notes"
                value={bid.notes}
                onChangeText={(value) => setBid({ ...bid, notes: value })}
                multiline
            />
            <Button
                title="Submit Bid"
                color="#4CAF50"
                onPress={handleSubmitBid}
                accessibilityLabel="Submit bid"
            />
        </View>
    );
}

const styles = StyleSheet.create({
    container: { flex: 1, backgroundColor: '#FFFFFF', padding: 16 },
    header: { fontFamily: 'Roboto', fontSize: 24, fontWeight: 'bold', color: '#4CAF50', marginBottom: 16 },
    card: { borderWidth: 1, borderColor: '#4CAF50', borderRadius: 8, padding: 16, marginBottom: 16 },
    detail: { fontFamily: 'Roboto', fontSize: 16, color: '#757575', marginBottom: 8 },
    subHeader: { fontFamily: 'Roboto', fontSize: 20, fontWeight: 'bold', color: '#4CAF50', marginBottom: 8 },
    input: { borderWidth: 1, borderColor: '#4CAF50', borderRadius: 8, padding: 8, marginBottom: 16, fontFamily: 'Roboto', fontSize: 16, color: '#757575' },
});
```

#### Bid Confirmation Screen
**File**: `fleetbase/navigator-app/src/screens/BidConfirmationScreen.js`
```javascript
import React from 'react';
import { View, Text, StyleSheet, Button } from 'react-native';

export default function BidConfirmationScreen({ route, navigation }) {
    const { bid } = route.params;

    return (
        <View style={styles.container}>
            <Text style={styles.header}>Bid Submitted</Text>
            <Text style={styles.icon}>✅</Text>
            <View style={styles.card}>
                <Text style={styles.detail}>Load Posting: #{bid.load_posting_id}</Text>
                <Text style={styles.detail}>Proposed Fare: {bid.proposed_fare} PKR</Text>
                <Text style={styles.detail}>Notes: {bid.notes || 'None'}</Text>
            </View>
            <Button
                title="Back to Postings"
                color="#4CAF50"
                onPress={() => navigation.navigate('LoadPostings')}
                accessibilityLabel="Back to load postings"
            />
        </View>
    );
}

const styles = StyleSheet.create({
    container: { flex: 1, backgroundColor: '#FFFFFF', padding: 16, alignItems: 'center' },
    header: { fontFamily: 'Roboto', fontSize: 24, fontWeight: 'bold', color: '#4CAF50', marginBottom: 16 },
    icon: { fontSize: 48, color: '#4CAF50', marginBottom: 16 },
    card: { borderWidth: 1, borderColor: '#4CAF50', borderRadius: 8, padding: 16, marginBottom: 16, width: '100%' },
    detail: { fontFamily: 'Roboto', fontSize: 16, color: '#757575', marginBottom: 8 },
});
```

### Admin Console
#### Load Postings Dashboard
**File**: `fleetbase/console/app/templates/load-postings.hbs`
```handlebars
<div class="container" style="background-color: #FFFFFF; padding: 16px;">
    <h1 style="font-family: Roboto; font-size: 24px; font-weight: bold; color: #4CAF50; margin-bottom: 16px;">Load Postings Dashboard</h1>
    <table style="width: 100%; border-collapse: collapse;">
        <thead>
            <tr style="background-color: #E8F5E9;">
                <th style="padding: 8px; font-family: Roboto; font-size: 16px; color: #4CAF50;">ID</th>
                <th style="padding: 8px; font-family: Roboto; font-size: 16px; color: #4CAF50;">Customer</th>
                <th style="padding: 8px; font-family: Roboto; font-size: 16px; color: #4CAF50;">Load Type</th>
                <th style="padding: 8px; font-family: Roboto; font-size: 16px; color: #4CAF50;">Status</th>
                <th style="padding: 8px; font-family: Roboto; font-size: 16px; color: #4CAF50;">Bids</th>
                <th style="padding: 8px; font-family: Roboto; font-size: 16px; color: #4CAF50;">Actions</th>
            </tr>
        </thead>
        <tbody>
            {{#each model as |posting|}}
                <tr style="border-bottom: 1px solid #4CAF50;">
                    <td style="padding: 8px; font-family: Roboto; font-size: 14px; color: #757575;">{{posting.id}}</td>
                    <td style="padding: 8px; font-family: Roboto; font-size: 14px; color: #757575;">{{posting.user.name}}</td>
                    <td style="padding: 8px; font-family: Roboto; font-size: 14px; color: #757575;">{{posting.load_type}}</td>
                    <td style="padding: 8px; font-family: Roboto; font-size: 14px; color: #757575;">{{posting.status}}</td>
                    <td style="padding: 8px; font-family: Roboto; font-size: 14px; color: #757575;">{{posting.bids.length}}</td>
                    <td style="padding: 8px;">
                        <button style="background-color: #4CAF50; color: #FFFFFF; padding: 8px; border-radius: 8px;" {{action "viewDetails" posting.id}}>View Details</button>
                    </td>
                </tr>
            {{/each}}
        </tbody>
    </table>
</div>
```

#### Load Posting Details
**File**: `fleetbase/console/app/templates/load-posting-details.hbs`
```handlebars
<div class="container" style="background-color: #FFFFFF; padding: 16px;">
    <h1 style="font-family: Roboto; font-size: 24px; font-weight: bold; color: #4CAF50; margin-bottom: 16px;">Load Posting #{{model.id}}</h1>
    <div style="border: 1px solid #4CAF50; border-radius: 8px; padding: 16px; margin-bottom: 16px;">
        <p style="font-family: Roboto; font-size: 16px; color: #757575;">Load Type: {{model.load_type}}</p>
        <p style="font-family: Roboto; font-size: 16px; color: #757575;">Weight: {{model.weight}} tons</p>
        <p style="font-family: Roboto; font-size: 16px; color: #757575;">Route: {{model.pickup_location}} → {{model.destination_location}}</p>
        <p style="font-family: Roboto; font-size: 16px; color: #757575;">Offered Fare: {{model.offered_fare}} PKR</p>
        <p style="font-family: Roboto; font-size: 16px; color: #757575;">Status: {{model.status}}</p>
    </div>
    <h2 style="font-family: Roboto; font-size: 20px; font-weight: bold; color: #4CAF50; margin-bottom: 8px;">Bids</h2>
    <table style="width: 100%; border-collapse: collapse;">
        <thead>
            <tr style="background-color: #E8F5E9;">
                <th style="padding: 8px; font-family: Roboto; font-size: 16px; color: #4CAF50;">Bidder</th>
                <th style="padding: 8px; font-family: Roboto; font-size: 16px; color: #4CAF50;">Rating</th>
                <th style="padding: 8px; font-family: Roboto; font-size: 16px; color: #4CAF50;">Proposed Fare</th>
                <th style="padding: 8px; font-family: Roboto; font-size: 16px; color: #4CAF50;">Status</th>
                <th style="padding: 8px; font-family: Roboto; font-size: 16px; color: #4CAF50;">Actions</th>
            </tr>
        </thead>
        <tbody>
            {{#each model.bids as |bid|}}
                <tr style="border-bottom: 1px solid #4CAF50;">
                    <td style="padding: 8px; font-family: Roboto; font-size: 14px; color: #757575;">{{bid.user.name}}</td>
                    <td style="padding: 8px; font-family: Roboto; font-size: 14px; color: #757575;">{{bid.user.rating}}</td>
                    <td style="padding: 8px; font-family: Roboto; font-size: 14px; color: #757575;">{{bid.proposed_fare}} PKR</td>
                    <td style="padding: 8px; font-family: Roboto; font-size: 14px; color: #757575;">{{bid.status}}</td>
                    <td style="padding: 8px;">
                        {{#if (eq bid.status "pending")}}
                            <button style="background-color: #4CAF50; color: #FFFFFF; padding: 8px; border-radius: 8px; margin-right: 8px;" {{action "acceptBid" bid.id}}>Accept</button>
                            <button style="background-color: #D32F2F; color: #FFFFFF; padding: 8px; border-radius: 8px;" {{action "rejectBid" bid.id}}>Reject</button>
                        {{/if}}
                    </td>
                </tr>
            {{/each}}
        </tbody>
    </table>
</div>
```

## Step 4: Onboarding Integration
Ensure users are onboarded before accessing the feature.

### Onboarding Welcome Screen
**File**: `fleetbase/storefront-app/src/screens/OnboardingWelcomeScreen.js`
```javascript
import React from 'react';
import { View, Text, StyleSheet, Button, TouchableOpacity } from 'react-native';

export default function OnboardingWelcomeScreen({ navigation }) {
    return (
        <View style={styles.container}>
            <Text style={styles.header}>Welcome to Pakistan Courier Exchange</Text>
            <Text style={styles.icon}>🚚</Text>
            <Text style={styles.body}>Get started as a Driver or Organization. Verify your details to join our network.</Text>
            <Button
                title="Join as Driver"
                color="#4CAF50"
                onPress={() => navigation.navigate('DriverRegistration')}
                accessibilityLabel="Join as Driver"
            />
            <Button
                title="Join as Organization"
                color="#4CAF50"
                onPress={() => navigation.navigate('OrganizationRegistration')}
                accessibilityLabel="Join as Organization"
            />
            <TouchableOpacity onPress={() => navigation.navigate('Login')}>
                <Text style={styles.link}>Already have an account? Login</Text>
            </TouchableOpacity>
        </View>
    );
}

const styles = StyleSheet.create({
    container: { flex: 1, backgroundColor: '#FFFFFF', padding: 16, justifyContent: 'center', alignItems: 'center' },
    header: { fontFamily: 'Roboto', fontSize: 24, fontWeight: 'bold', color: '#4CAF50', textAlign: 'center', marginBottom: 16 },
    icon: { fontSize: 48, color: '#4CAF50', marginBottom: 16 },
    body: { fontFamily: 'Roboto', fontSize: 16, color: '#757575', textAlign: 'center', marginBottom: 16 },
    link: { fontFamily: 'Roboto', fontSize: 14, color: '#4CAF50', textAlign: 'center', marginTop: 8 },
});
```

### Navigation Setup
**File**: `fleetbase/storefront-app/src/navigation/AppNavigator.js`
```javascript
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';
import OnboardingWelcomeScreen from '../screens/OnboardingWelcomeScreen';
import LoginScreen from '../screens/LoginScreen';
import LoadPostingScreen from '../screens/LoadPostingScreen';
import LoadPostingConfirmationScreen from '../screens/LoadPostingConfirmationScreen';
import BidReviewScreen from '../screens/BidReviewScreen';

const Stack = createStackNavigator();

export default function AppNavigator() {
    return (
        <NavigationContainer>
            <Stack.Navigator initialRouteName="OnboardingWelcome">
                <Stack.Screen name="OnboardingWelcome" component={OnboardingWelcomeScreen} />
                <Stack.Screen name="Login" component={LoginScreen} />
                <Stack.Screen name="LoadPosting" component={LoadPostingScreen} />
                <Stack.Screen name="LoadPostingConfirmation" component={LoadPostingConfirmationScreen} />
                <Stack.Screen name="BidReview" component={BidReviewScreen} />
            </Stack.Navigator>
        </NavigationContainer>
    );
}
```

**File**: `fleetbase/navigator-app/src/navigation/AppNavigator.js`
```javascript
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';
import OnboardingWelcomeScreen from '../screens/OnboardingWelcomeScreen';
import LoginScreen from '../screens/LoginScreen';
import LoadPostingsScreen from '../screens/LoadPostingsScreen';
import LoadPostingDetailsScreen from '../screens/LoadPostingDetailsScreen';
import BidConfirmationScreen from '../screens/BidConfirmationScreen';

const Stack = createStackNavigator();

export default function AppNavigator() {
    return (
        <NavigationContainer>
            <Stack.Navigator initialRouteName="OnboardingWelcome">
                <Stack.Screen name="OnboardingWelcome" component={OnboardingWelcomeScreen} />
                <Stack.Screen name="Login" component={LoginScreen} />
                <Stack.Screen name="LoadPostings" component={LoadPostingsScreen} />
                <Stack.Screen name="LoadPostingDetails" component={LoadPostingDetailsScreen} />
                <Stack.Screen name="BidConfirmation" component={BidConfirmationScreen} />
            </Stack.Navigator>
        </NavigationContainer>
    );
}
```

## Step 5: Testing
### Unit Tests (Backend)
**File**: `fleetbase/core-api/tests/Feature/LoadPostingTest.php`
```php
namespace Tests\Feature;

use Tests\TestCase;
use App\Models\User;
use App\Models\LoadPosting;

class LoadPostingTest extends TestCase
{
    public function testCreateLoadPosting()
    {
        $user = User::factory()->create();
        $response = $this->actingAs($user, 'sanctum')->postJson('/api/v1/load-postings', [
            'load_type' => 'Flatbed',
            'weight' => 10,
            'pickup_location' => 'Karachi',
            'destination_location' => 'Lahore',
            'schedule_type' => 'Immediate',
            'offered_fare' => 5000,
            'notes' => 'Fragile goods'
        ]);

        $response->assertStatus(201);
        $this->assertDatabaseHas('load_postings', [
            'load_type' => 'Flatbed',
            'weight' => 10,
            'pickup_location' => 'Karachi',
            'destination_location' => 'Lahore',
        ]);
    }

    public function testSubmitBid()
    {
        $user = User::factory()->create();
        $loadPosting = LoadPosting::factory()->create(['user_id' => $user->id]);
        $bidder = User::factory()->create();

        $response = $this->actingAs($bidder, 'sanctum')->postJson('/api/v1/load-bids', [
            'load_posting_id' => $loadPosting->id,
            'proposed_fare' => 4500,
            'notes' => 'Available immediately'
        ]);

        $response->assertStatus(201);
        $this->assertDatabaseHas('load_bids', [
            'load_posting_id' => $loadPosting->id,
            'proposed_fare' => 4500,
        ]);
    }
}
```

### Integration Tests
Test the end-to-end flow:
1. Create a load posting.
2. Submit a bid.
3. Accept the bid.
4. Verify load posting status updates to `assigned`.

### UI Tests (Frontend)
**File**: `fleetbase/storefront-app/src/screens/__tests__/LoadPostingScreen.test.js`
```javascript
import React from 'react';
import { render, fireEvent } from '@testing-library/react-native';
import LoadPostingScreen from '../LoadPostingScreen';

test('submits load posting', async () => {
    const navigation = { navigate: jest.fn() };
    const { getByPlaceholderText, getByText } = render(<LoadPostingScreen navigation={navigation} />);

    fireEvent.changeText(getByPlaceholderText('Weight (tons)'), '10');
    fireEvent.changeText(getByPlaceholderText('Pickup Location'), 'Karachi');
    fireEvent.changeText(getByPlaceholderText('Destination Location'), 'Lahore');
    fireEvent.changeText(getByPlaceholderText('Offered Fare (PKR)'), '5000');

    fireEvent.press(getByText('Submit'));

    // Mock API response and assert navigation
});
```

## Step 6: Deployment
1. **Backend**:
   - Deploy `fleetbase/core-api` updates to your server.
   - Run migrations: `php artisan migrate`.
   - Start WebSocket server: `php artisan websockets:serve`.

2. **Frontend**:
   - Build Storefront App: `cd fleetbase/storefront-app && npm run build`.
   - Build Navigator App: `cd fleetbase/navigator-app && npm run build`.
   - Deploy to iOS/Android stores.
   - Deploy Admin Console updates: `cd fleetbase/console && ember build`.

3. **Environment**:
   - Ensure `.env` is updated with Twilio and Google Maps API keys.
   - Configure WebSocket channels in `channels.php`.

## Step 7: Open-Source Contribution
- **Extension**: Package as a Fleetbase extension in `fleetbase/extension-registry`.
- **Documentation**:
  - Update `README.md` with setup instructions.
  - Add API documentation in `fleetbase/core-api/docs`.

## Security and Scalability
- **Security**:
  - Use Laravel Sanctum for authentication.
  - Validate all inputs (`$request->validate`).
  - Rate-limit OTP requests in `AuthController.php`.
- **Scalability**:
  - Index `load_postings` and `load_bids` tables on `user_id`, `status`.
  - Use Redis for WebSocket broadcasting.
  - Paginate API responses (`$query->paginate(20)`).

## Notes
- **Date**: 2025-05-26 18:23:00 PKT
- **User**: Ahmad Hassan
- **Request**: Comprehensive end-to-end implementation for Load Posting and Bidding in Fleetbase, integrating OTP-based login and onboarding.
- **Repo**: Based on `fleetbase/fleetbase` (commit May 7, 2025).